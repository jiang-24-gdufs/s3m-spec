# S3M 渲染原理：从相机决策到模型原材料

<!-- markdownlint-disable MD013 MD025 MD032 -->

[toc]

> 本文以 `S3M_SDK/S3M_JS/CBD.html` 为主线，聚焦 S3M 体系中最核心的两个专有环节——**相机驱动的 LOD 调度**和 **S3MB 二进制数据解析**。后续的 GPU 资源创建与 DrawCommand 提交属于通用 WebGL/Cesium 渲染管线，本文仅做概要串联。

## 1. 架构鸟瞰：四条生产线与本文范围

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        S3M 渲染管线总览                                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  ① 相机位置决定需要哪些细节          ← S3M 专有：LOD 调度策略             │
│     → Scheduler + PageLOD 细化判定                                     │
│                                                                        │
│  ② S3M 文件提供模型原材料            ← S3M 专有：S3MB 二进制格式解析      │
│     → S3ModelParser + S3MContentParser                                 │
│                                                                        │
│  ③ 解析器把原材料拆成 GPU 可用数据    ← 通用渲染：Buffer/Shader 创建     │
│     → transformResource + jobScheduler                                 │
│                                                                        │
│  ④ DrawCommand 让 Cesium 执行绘制    ← 通用渲染：命令提交               │
│     → createCommand + frameState.commandList                           │
│                                                                        │
│  ★ 本文核心展开 ①②；③④ 仅概要介绍                                      │
└────────────────────────────────────────────────────────────────────────┘
```

为什么 ①② 是理解 S3M 的关键？因为它们回答了两个不可替代的问题：

- **①** 面对 TB 级大场景数据，浏览器不可能一次全部加载。S3M 的调度策略决定了"此刻只加载什么"——这是所有后续效率和画面质量的前提。
- **②** `.s3mb` 是一种自定义二进制格式，非 glTF/OBJ 等通用格式。不理解它的字节布局，就无法排查"为什么数据解析失败/几何丢失/纹理错误"。

## 2. 核心对象关系图

在深入流程前，先建立对象层次的心理模型：

```text
S3MTilesLayer（数据集级 primitive）
 ├── _rootTiles: S3MTile[]           ← 配置文件声明的根节点
 ├── S3MLayerScheduler               ← 每帧调度引擎
 ├── _requestTiles[]                 ← 本帧需要下载的 tile
 ├── _processTiles[]                 ← 本帧需要创建 GPU 资源的 tile
 └── _renderQueue[]                  ← 本帧需要提交绘制的 RenderEntity

S3MTile（一个 .s3mb 文件的运行时状态）
 ├── contentResource                 ← 文件 URL
 ├── boundingVolume                  ← 空间包围体（用于可见性和距离计算）
 ├── contentState                    ← UNLOADED → LOADING → 已解析待 GPU → READY
 └── pageLods: S3MPageLod[]          ← 该文件内的 LOD 分支

S3MPageLod（LOD 决策的最小粒度）
 ├── rangeMode / rangeData           ← 细化阈值与计算方式
 ├── boundingVolume                  ← 该分支的空间范围
 ├── renderEntities[]                ← 当前层可绘制的几何实体
 ├── childTile                       ← 更精细 S3MTile（惰性创建）
 └── canRefine                       ← 本帧 LOD 公式的布尔结果
```

**关键区分：**
- `S3MTilesLayer` 不是单个模型，是整个数据集的调度控制器。
- `S3MTile` 对应一个 `.s3mb` 文件，不等于一条 DrawCommand。
- `S3MPageLod` 才是"画当前层还是继续向下找更细层"的决策单元。

---

# 第一部分：相机位置决定需要哪些细节

> 对应生产线 ①——S3M 的 LOD 调度策略

## 3. 为什么需要 LOD 调度

CBD 数据集可能包含数百个 `.s3mb` 文件，每个文件可能有几 MB 到几十 MB。如果一次全部加载：

- 网络带宽耗尽，页面卡死
- GPU 显存溢出
- 远处建筑画得和近处一样细是浪费

S3M 的解决方案：**每帧根据相机状态，只选择当前需要的最小数据子集。** 这就是 Scheduler 和 PageLOD 机制的核心使命。

## 4. 配置阶段：建立调度起点

源码：[S3MTilesLayer.js:371](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTilesLayer.js#L371)

在任何调度发生之前，`loadConfig` 必须先回答三个问题：

```text
问题 1：数据在地球上的哪个位置？
  → config.position → modelMatrix（ENU 变换）

问题 2：从哪个文件开始加载？
  → config.tiles[].url → 第一个 S3MTile（根节点）

问题 3：数据是什么类型？
  → extensions["s3m:FileType"] → 决定后续使用哪种 RenderEntity
```

以 CBD 为例，`cbd.scp` 配置的核心字段：

```json
{
  "position": { "x": 116.458, "y": 39.912, "z": 0 },
  "extensions": { "s3m:FileType": "OSGBCacheFile" },
  "tiles": [{
    "url": "./Tile_-14624_42667_0000/Tile_-14624_42667_0000.s3mb",
    "boundingbox": { "min": {...}, "max": {...} }
  }]
}
```

`loadConfig` 的执行效果：

```js
// 建立空间定位
layer._position = Cesium.Cartesian3.fromDegrees(116.458, 39.912, 0);
layer.modelMatrix = Cesium.Transforms.eastNorthUpToFixedFrame(layer._position);

// 建立根节点
let tile = new S3MTile(layer, undefined, boundingVolume, fileName);
tile.isRootTile = true;
layer._rootTiles.push(tile);  // 调度的起点
```

`readyPromise` 在此 resolve——但**它只代表"知道从哪开始"，不代表模型已经画出来**。

### 配置阶段截图

![loadConfig 读取 CBD 配置并解析 fileType](../debug-images/load-config_1.png)

图中应配套说明：当前断点位于 `S3MTilesLayer.loadConfig` 的 `config` 回调，已经拿到 CBD 的 `s3m:FileType`、配置对象和位置字段，但还没有创建 GPU 资源。重点阅读 `config.extensions["s3m:FileType"]`、`config.tiles`/`rootTiles` 和 `layer.modelMatrix`，不要把配置对象存在误认为根 S3MB 已完成加载。

![loadConfig 创建 root S3MTile](../debug-images/load-config_2.png)

图中应配套说明：`new S3MTile(...)` 将配置中的文件名和包围体转成 root Tile，随后写入 `layer._rootTiles`。这一刻最应该记录 `tile.fileName`、`tile.contentResource.url`、`tile.isRootTile`、`tile.contentState` 和 `tile.boundingVolume`；下一次进入 `schedule` 时它才会根据这些字段决定是否请求。

<!-- 截图占位符：配置完成后的 layer 状态。建议文件名：load-config_3-layer-ready.png；断点：loadConfig readyPromise resolve 前后；画面应同时显示 layer.ready、fileType、modelMatrix、rootTiles.length 与首个 root 的 URL。配套文字：ready 只代表调度起点建立，不代表模型可绘制。 -->

> 截图占位符：配置完成后的 Layer 总览（`layer.ready`、`fileType`、`modelMatrix`、`_rootTiles.length`、首个 root URL）。

## 5. `S3MTilesLayer.update`：每帧总控与四阶段流水线

源码：[S3MTilesLayer.js:937](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTilesLayer.js#L937)。

`update(frameState)` 是 CBD 渲染链的帧级入口。它不直接解析 S3MB，也不直接调用 WebGL；它把同一帧的工作严格组织为**选择、请求、资源处理、命令提交**四步。把它理解为“生产线总控”最合适：前一步只产生下一步的工作清单，避免可见性遍历、网络、GPU 创建和绘制命令相互缠绕。

```text
update(frameState)
 ├── 0. 前置门槛：Layer/视口/pick/CRN 是否允许本帧进入主链
 ├── 1. scheduler.schedule(...)  ← 决策：填充三类帧级清单
 ├── 2. requestTiles(...)        ← 网络：按优先级尝试请求 S3MB
 ├── 3. processTiles(...)        ← GPU：推进已解析 Tile 的资源创建
 ├── 4. updateTiles(...)         ← 命令：向 frameState.commandList 提交绘制
 └── 5. 样式矩阵与 frameState 记录
```

### 5.1 进入四步之前：三个早退门槛与一个依赖门槛

```js
if (!this.ready || !isLayerVisible(this, frameState) ||
    (frameState.passes.pick && !this._selectEnabled)) {
  return;
}

if (!CRNTranscoder.wasmReady) {
  CRNTranscoder.init();
  return;
}
```

| 门槛 | 实际判断 | 为什么放在所有调度之前 | 调试含义 |
| --- | --- | --- | --- |
| 配置就绪 | `this.ready` | 根 Tile、base URL、`fileType`、`modelMatrix` 尚未建立时，遍历没有意义 | `readyPromise` resolve 只代表可开始调度，不代表已显示 |
| Layer 可见 | `isLayerVisible` 检查可见高度、子视口可见性与 `layer.visible` | 整个数据集不可见时不再请求/创建/提交，节省网络和 GPU | 先查 `camera.positionCartographic.height`、`_minVisibleAltitude`、`_maxVisibleAltitude`、`multiViewportIndex` |
| 拾取 pass | `frameState.passes.pick && !this._selectEnabled` | 当前是拾取而 Layer 禁止选择时，完全跳过该 Layer | 不要用 pick pass 的结果判断普通 color pass 是否会显示 |
| CRN 转码器 | `CRNTranscoder.wasmReady` | CRN 纹理在内容装配阶段可能需要 wasm 转码；先初始化可避免进入中途才发现依赖不可用 | 首帧只调用 `init()` 并返回是正常现象；观察 wasm 是否最终 ready |

`prePassesUpdate` 是这段主链的帧前搭档：仅在 `frameState.newFrame` 时 reset cache 分界，并清空 `_requestTiles`、`_processTiles`、`_renderQueue`。这三个数组是**本帧工作清单**，不是永久状态；Tile 的 `contentState`、`pageLods`、RenderEntity 和 cache node 才跨帧保存。若同一帧有多个 pass，不能因为数组没有再次清空就误判为上一帧的残留。

### 5.2 第一步：`schedule` 只做选择，绝不做重活

```js
this._schuduler.schedule(this, frameState);
```

注意源码属性拼写为 `_schuduler`；它保存的是一个 `S3MLayerScheduler` 实例。该调用遍历可见 root/child Tile 和已 READY Tile 内的 PageLOD，产生三个输出：

| Scheduler 输出 | 进入条件 | 下一步消费者 | 设计原因 |
| --- | --- | --- | --- |
| `_requestTiles` | Tile 可见、尚未加载、且需要当前分支的内容 | `requestTiles` | 将“需要数据”的判断和真实网络调用分离，才能先收集并排序请求 |
| `_processTiles` | Tile 内容已解析、但 RenderEntity 尚未全部 ready | `processTiles` | GPU 创建受 job budget 限制，不能假设解析结束即可绘制 |
| `_renderQueue` | 当前 PageLOD 被选中，且其所属 Tile 已 READY | `updateTiles` | 只把当前帧应显示的实体提交为 DrawCommand，避免全量遍历所有已加载内容 |

Scheduler 还会 `touchTile`，让当前帧访问过的 Tile 在 LRU cache 中变成近期使用。它不发 HTTP、不解压 S3MB、不创建 buffer；保持“决策无重活”的边界，能让每帧相机变化时仍快速得到一份一致的工作计划。

### 5.3 第二步：`requestTiles` 将选择结果交给网络调度器

```js
function requestTiles(layer) {
  layer._requestTiles.sort(sortRequestByPriority);
  for (const tile of layer._requestTiles) {
    tile.requestContent();
  }
}
```

这一步先按 `tile.priority` 升序排序，再依次调用 `requestContent()`。`requestContent` 自己创建带 `throttle`、`throttleByServer`、`serverKey` 与 priority function 的 Cesium `Request`；若 `fetchArrayBuffer()` 返回 `undefined`，表示 RequestScheduler 暂时没有接受该请求，Tile 保持可在后续帧重试的状态。

排序发生在真正创建 `Request` 之前，所以相机中心附近、屏幕重要性更高且更近的候选可以优先占用有限的网络槽位。请求完成后的 `contentReadyFunction` 是异步回调：它通常发生在这次 `update` 返回之后，因而**本帧刚发起下载的 Tile 不会在同一条同步调用栈里直接进入 GPU 创建或绘制。**

### 5.4 第三步：`processTiles` 分帧推进 GPU 资源

```js
function processTiles(layer, frameState) {
  for (const tile of layer._processTiles) {
    tile.transformResource(frameState, layer);
  }
}
```

这个阶段的输入不是刚下载的 ArrayBuffer，而是已经由 `S3ModelParser.parseBuffer` 和 `S3MContentParser.parse` 装配完、拥有 `pageLods` 与 RenderEntity 的 Tile。`tile.transformResource` 会让未 ready 的实体依次尝试建立 batch table、顶点/索引 buffer、shader、vertex array 和 DrawCommand；其中 buffer 与 shader job 必须由 `frameState.jobScheduler` 接受，因而常常跨多帧完成。

为什么不能在下载回调中立即创建所有 GPU 资源？因为大量 Tile 同时返回时会把 shader 编译和 buffer 上传集中到一个帧，造成明显卡顿甚至超出浏览器资源预算。把它放在 `processTiles`，让 Cesium 的 jobScheduler 分配预算，是“持续渐进加载”而不是“网络一回来就卡一帧”的关键。

### 5.5 第四步：`updateTiles` 提交已经选中的绘制命令

```js
function updateTiles(layer, frameState) {
  for (const renderEntity of layer._renderQueue) {
    renderEntity.update(frameState, layer);
  }
}
```

`updateTiles` 不再选择 LOD，也不再建 GPU 资源；它只让 Scheduler 已选中的 `RenderEntity` 将 `colorCommand` 和可选边线命令 push 到 `frameState.commandList`。Cesium 后续在相应 pass 中执行这些命令，GPU 才真正绘制像素。

这一步放在 `processTiles` 之后，并不意味着“本帧刚变 READY 的 child 一定马上接管”。因为 `_renderQueue` 已在第一步 `schedule` 中生成：一个 Tile 即使在第三步末尾刚变 READY，也通常要到**下一帧重新 schedule** 后才会被深入遍历并进入正确的 render queue。父 PageLOD 在 child 尚未 READY 时先被选中，正是为了覆盖这段异步和分帧延迟。

### 5.6 四步之后：样式变换与本帧引用

四步完成后，若 `this._style3D._dirty` 为 true，`updateMatModel(this)` 根据 layer 的经纬度、`height` 和 `style3D.bottomAltitude` 重算 `modelMatrix` 与 `invModelMatrix`，再清掉 dirty 标记；随后 `_frameState` 保存当前传入的 frameState 引用。它们不属于四步工作清单流，但解释了为什么修改底部高程或样式时会影响后续空间变换。

从这段 `update` 本身能确认的是“Layer 级矩阵被更新”；它没有在这里显式遍历所有既有 RenderEntity 重新生成其 `modelMatrix`。若动态修改高度/插入点后出现内容位置与预期不一致，应继续追踪样式 setter 和实体 uniform/modelMatrix 的使用点，而不要仅凭这一段假设所有已加载实体都已同步重建。

![S3MTilesLayer.update 四步总控入口](../debug-images/update.png)

图中断点位于 `this._schuduler.schedule(this, frameState)`。配套文字应按调用顺序读取下方四行：此处还没有看到本帧请求、GPU 处理和命令提交的结果；需要继续单步到 `requestTiles`、`processTiles`、`updateTiles`，并在每一步记录三个队列和 `frameState.commandList.length` 的变化。

<!-- 截图占位符：update 四步前后队列对照。建议文件名：update-pipeline-before-after.png；同一 frameNumber 分别截 schedule 后、requestTiles 后、processTiles 后、updateTiles 后；应显示 _requestTiles、_processTiles、_renderQueue 和 commandList.length。配套文字：四个函数分别改变了哪一类工作状态。 -->

> 截图占位符：`schedule → requestTiles → processTiles → updateTiles` 的同帧状态变化。

**本节小结：** 四步的顺序不可任意交换：Scheduler 先形成一致的选择结果，网络再按优先级接收请求，GPU 创建再按预算推进，最后只提交当前选择的实体。它用至少一帧的延迟换取相机快速响应、父层持续可见和可控的网络/GPU 峰值。

### 5.7 冷启动与热运行：同一套 `schedule`，不同的 Tile 状态

`S3MLayerScheduler.schedule` 没有单独的“冷启动模式”和“热运行模式”分支。两种场景调用的是同一段算法，区别来自 Tile 当前是否已创建、是否已缓存以及 `contentState` 是否已经推进到 READY。

| 对比项 | 冷启动（首次执行） | 热运行（已有内容的后续帧） |
| --- | --- | --- |
| Layer 前置状态 | `ready` 刚变为 true；CRN wasm 可能还需先初始化 | Layer 已经通过前置门槛，CRN 通常已 ready |
| root Tile | 已由 `loadConfig` 创建，但一般是 `UNLOADED` | root 或其 child 可能已处于 READY，且可能有 cache node |
| `schedule` 的主要工作 | 更新可见性，把可见 root 放进 `_requestTiles` | 遍历 READY Tile 的 PageLOD，决定继续画当前层还是下钻 child |
| `_requestTiles` | 通常出现首批 root S3MB 请求 | 可能为空；只有进入新区域或发生细化时才增加 |
| `_processTiles` | 首次解析完成后才会在后续帧出现 | 只包含刚解析完或尚未完成 GPU 创建的 Tile |
| `_renderQueue` | root 尚未 READY 时通常为空，页面可能还没有模型 | 通常包含当前可见 PageLOD 的 RenderEntity |
| 网络与 GPU | 受下载、二进制解析、WebP/CRN、jobScheduler 连续影响 | 主要是复用已准备资源；新 child 仍可能混入冷启动链路 |
| cache | `touch` 可能还没有对应 cache node；内容下载完成后才会 `add` | 访问到的 Tile 会被 touch，帧后回收只针对不活跃节点 |

冷启动的关键时序如下：

```text
第 0 帧：Layer ready，root UNLOADED
  → schedule 更新 root 可见性
  → root 加入 _requestTiles
  → requestTiles 尝试 fetchArrayBuffer
  → 本帧通常没有 root RenderEntity 可提交

网络回调：ArrayBuffer 返回
  → S3ModelParser.parseBuffer
  → S3MContentParser.parse
  → createChildren
  → root 进入“已解析、待 GPU”中间阶段

下一帧：root 已解析、待 GPU
  → schedule 将 root 放进 _processTiles
  → processTiles 分帧创建 buffer/shader/command
  → root 尚未 READY 时仍不会深入其 PageLOD

再下一帧或更晚：root READY
  → schedule 才把 root 压入 stack
  → PageLOD.canRefine 决定当前层或 child
  → updateTiles 将选中实体提交到 commandList
```

热运行时通常是另一条更短的路径：

```text
已有 READY Tile
  → updateVisibility / touch
  → PageLOD.update
  → canRefine=false：直接选择当前 PageLOD
  → canRefine=true 且 child READY：继续下钻
  → 无新请求、无新 GPU job 时，主要工作是更新 render queue 和 commandList
```

实际移动相机时往往是混合状态：画面中心附近的 Tile 处于热运行，刚进入视野的 child 处于冷启动。截图时应避免只截“全冷”或“全热”的理想状态；一张有价值的热运行图应同时显示已 READY 的父/兄弟 Tile，以及新进入 `_requestTiles` 或 `_processTiles` 的 child。

冷启动与热运行的截图判据：

| 截图类型 | 建议字段 | 配套文字应说明 |
| --- | --- | --- |
| 冷启动 `schedule` | `frameNumber`、root URL、`contentState`、`visible`、`_requestTiles.length`、`_processTiles.length`、`_renderQueue.length` | “调度已开始，但 root 还未解析/就绪；空白是数据链路尚未走完，不是 LOD 没有命中。” |
| 热运行 `schedule` | READY Tile URL、PageLOD `canRefine`、child 状态、三个队列长度、selected PageLOD 数 | “内容已复用；本帧主要做可见性和 LOD 选择，只有新 child 才进入请求/处理链。” |
| 冷热混合帧 | 父 Tile 的 READY 状态、新 child 的 `UNLOADED/LOADING`、父层是否入 render queue | “同一帧可以同时存在复用内容和新内容，父层承担 child 未 ready 期间的视觉连续性。” |

**本节小结：** 冷启动关注“第一份数据如何进入系统”，热运行关注“已有数据如何被重新选择”。不要用首帧空队列判断调度器失效，也不要用热运行的短路径推断首次加载没有解析和 GPU 创建阶段。

<!-- 截图占位符：冷启动与热运行并排对照。建议文件名：schedule-cold-vs-hot.png；左图 root UNLOADED→_requestTiles，右图 READY→PageLOD.canRefine→_renderQueue。配套文字：schedule 算法未改变，改变的是 Tile 的持久状态与缓存命中情况。 -->

> 截图占位符：冷启动和热运行的 `schedule` 并排对照（队列、Tile 状态、PageLOD 决策）。

## 6. Scheduler：LOD 调度的完整算法

源码：[S3MLayerScheduler.js:62](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerScheduler.js#L62)

这是 S3M 调度的核心。完整算法可以分为“根节点入口、READY Tile 的 PageLOD 深度优先遍历、选中内容汇总、请求优先级计算”四个连续阶段；其中前两个阶段决定树怎么走，后两个阶段把决策交给 Layer 的后续步骤。

### 6.0 调度器的两个内部容器与四个去重辅助函数

`S3MLayerScheduler` 自身只长期持有两个可复用数组：`_stack` 和 `_selectPageLods`。每次 `schedule` 开头都会清空它们，避免为每帧反复分配临时数组：

```text
_stack           ：等待遍历 PageLOD 的 READY S3MTile，后进先出，所以是深度优先 DFS
_selectPageLods  ：本帧最终选中的 PageLOD；末尾会展开为 layer._renderQueue
```

另外四个小函数并非“代码噪声”，而是用帧号保证同一 Tile 在同一帧最多进入一次对应流程：

| 函数 | 写入的 Tile 字段 | 防止什么重复工作 | 为什么必要 |
| --- | --- | --- | --- |
| `updateTile` | `updatedVisibilityFrame` | 同一 Tile 被多个路径访问时重复计算视锥、距离和 foveated factor | 可见性计算涉及包围体与相机，树越深越不应重复 |
| `loadTile` | `requestedFrame` | 同帧重复加入 `_requestTiles` | 同一 child 可能因多个调度分支被再次检查；网络请求必须去重 |
| `processTile` | `processFrame` | 同帧重复推进 GPU 创建 | Shader/buffer job 不能被同帧多次投递 |
| `touchTile` | `touchedFrame` | 同帧多次调整 LRU 链表 | 可见 Tile 会在 root、stack、child 多处被接触，cache 只需一次最近使用标记 |

这些字段不是 Tile 的永久内容状态；它们仅回答“这一帧是否已经做过某类工作”。`contentState` 才回答“这个 S3MB 的内容现在处于加载、已解析或 ready 的哪一阶段”。

### 6.1 阶段一：处理根节点

```text
对每个 rootTile：
 ├── updateVisibility：计算可见性和距离
 ├── visible === false → 跳过（整棵子树不参与本帧）
 ├── contentState === UNLOADED → 放入 _requestTiles（需要下载）
 ├── 已解析、待 GPU → 放入 _processTiles（源码以未定义的 `ContentState.LOADED` 比较）
 └── contentState === READY → 压入 DFS stack（进入 PageLOD 遍历）
```

对应源码的核心逻辑：

```js
// S3MLayerScheduler.js:68-92
for (let i = 0, j = layer._rootTiles.length; i < j; i++) {
    const rootTile = layer._rootTiles[i];
    updateTile(frameState, layer, rootTile);

    if (!rootTile.visible) continue;
    touchTile(layer, rootTile, frameState);

    if (rootTile.contentState === ContentState.UNLOADED) {
        loadTile(layer, rootTile, frameState);
        continue;
    }
    if (rootTile.contentState === ContentState.LOADED) {
        processTile(layer, rootTile, frameState);
        continue;
    }
    if (rootTile.contentState === ContentState.READY) {
        stack.push(rootTile);
    }
}
```

当前源码有一个需要如实记录的状态机细节：`ContentState.js` 定义了 `UNLOADED`、`LOADING`、`PARSING`、`READY`、`FAILED`，但这里和 `contentReadyFunction` 使用 `ContentState.LOADED`。该成员没有在枚举中定义，JavaScript 读到的是 `undefined`；两处比较/赋值因此可能“碰巧匹配”。本文中“已解析、待 GPU”描述的是这个实际中间阶段，不能把 `LOADED` 当作可靠的公开状态契约。

对 root 来说，可见性失败是最强的剪枝：Scheduler 不会把不可见 root 请求、处理或压入 stack，因此它下面尚未建立的子树也不会产生网络与 GPU 成本。这是空间索引真正节省资源的第一层，而不仅是“画之前不显示”。

### 6.2 阶段二：深度优先遍历 PageLOD

当一个 Tile 进入 READY 状态后，Scheduler 遍历它的所有 PageLOD，对每个分支做独立决策：

```text
while (stack 非空) {
    tile = stack.pop()
    对 tile 的每个 PageLOD：
     ├── 叶子节点 → 选中当前 PageLOD
     ├── canRefine === false → 选中当前 PageLOD（精度够了）
     ├── canRefine === true，child 未创建 → 创建 child，选中当前 PageLOD
     ├── child 不可见 → 跳过该 child 分支（当前代码也不选父 PageLOD）
     ├── child UNLOADED → 请求 child，选中当前 PageLOD
     ├── child 已解析、待 GPU → 处理 child，选中当前 PageLOD
     └── child READY → 压入 stack（递归进入 child 的 PageLOD）
}
```

对应源码关键段：

```js
// S3MLayerScheduler.js:94-148
while (stack.length) {
    const tile = stack.pop();
    touchTile(layer, tile, frameState);

    for (let i = 0, j = tile.pageLods.length; i < j; i++) {
        const pageLod = tile.pageLods[i];

        if (pageLod.isLeafTile) {
            selectPagelods.push(pageLod);
            continue;
        }

        pageLod.update(frameState, layer);  // ← 计算 canRefine

        if (!pageLod.canRefine) {
            selectPagelods.push(pageLod);
            continue;
        }

        let childTile = pageLod.childTile;
        if (childTile === undefined) {
            pageLod.createChildTile(layer, tile);
            childTile = pageLod.childTile;
            touchTile(layer, childTile, frameState);
            selectPagelods.push(pageLod);  // 父层继续显示
            continue;
        }

        // ... child 的各种状态分流
        if (childTile.contentState === ContentState.READY) {
            stack.push(childTile);  // 递归进入 child
            continue;
        }

        loadTile(layer, childTile, frameState);
        selectPagelods.push(pageLod);  // child 未就绪，父层兜底
    }
}
```

**关键洞察：** 对 child “未创建、UNLOADED、LOADING、已解析待 GPU”这几种正常准备状态，代码都会选中父 PageLOD，使细化不会因为网络或 GPU 延迟而立刻丢失父层。child READY 后，调度器转入 child 的 PageLOD。

但应区分“设计意图”和“当前代码边界”：若 `updateTile` 后发现 `childTile.visible === false`，代码直接 `continue`，没有将当前父 PageLOD 放进 `selectPageLods`。因此不能笼统宣称任何情况下父层都会兜底；遇到分支消失时，应截图比对父/子包围体、child 的 `visible` 与 `visibilityPlaneMask`。

### 6.3 最终输出：selectPageLods → _renderQueue

```js
// S3MLayerScheduler.js:145-148
for (let i = 0, j = selectPagelods.length; i < j; i++) {
    const pageLod = selectPagelods[i];
    layer._renderQueue = layer._renderQueue.concat(pageLod.renderEntities);
}
```

所有被选中的 PageLOD 的 `renderEntities` 汇聚为本帧的绘制队列。

这里采用 `layer._renderQueue = layer._renderQueue.concat(pageLod.renderEntities)`，即把 PageLOD 的实体扁平化为 Layer 级数组。原因是下一阶段只需要线性遍历实体并调用 `entity.update(frameState, layer)`，不再需要知道实体最初属于哪个 PageLOD；LOD 的选择已经在此之前完成。

### 6.4 为什么选择 PageLOD，而不是直接选择 Tile

S3M 的 `S3MTile` 对应一个 S3MB 文件，而一个文件可以包含多个 PageLOD 和多个 geode/RenderEntity。若 Scheduler 只按 Tile 粒度做“画或不画”，就无法表达同一文件中不同空间分支的细化状态。

```text
一个 READY Tile
  ├─ PageLOD A：近处，canRefine = true  → 创建/请求 A 的 child
  ├─ PageLOD B：远处，canRefine = false → 继续画 B 当前层
  └─ PageLOD C：叶子                  → 直接画 C 当前层
```

因此 `selectPageLods` 是关键中间产物：它允许一个 Tile 同时保留某些父层实体、细化另一些分支。这样既减少不必要的 child 请求，也避免因为一个局部区域靠近相机而强迫整个 S3MB 文件的所有内容一起切换。

### 6.5 一次 `schedule` 的精确时序与跨帧边界

| 时点 | Scheduler/Layer 中发生的事 | 这一时点不会发生的事 |
| --- | --- | --- |
| 帧开始 | `prePassesUpdate` 清空 Layer 三个工作清单 | 不销毁已解析 Tile，也不清掉其 PageLOD/GPU 资源 |
| `schedule` | 基于这一帧的相机、视锥和已有状态填充请求/处理/绘制清单 | 不发请求、不解压、不创建 GPU buffer |
| `requestTiles` | 排序并尝试发起 HTTP 请求 | 网络回调通常不会在同一同步步骤完成内容装配 |
| `processTiles` | 推进本帧开始前已经处于“已解析待 GPU”的 Tile | 不会让刚从网络回调解析出来的 Tile 立即被本次 scheduler 深入遍历 |
| `updateTiles` | 为 schedule 已选中的父/子实体提交 command | 不重新运行 LOD 判断 |
| 下一帧 | 再次 schedule，才会看到上帧下载/处理之后的新状态 | 不应假设状态改变自动回填上一帧的 render queue |

这个边界解释了两类看似“多等一帧”的现象：首次 `createChildTile` 后，child 通常下一帧才被放入 `_requestTiles`；实体在本帧 `transformResource` 末尾变 ready 后，通常下一帧才会被 Scheduler 作为 READY Tile 深入遍历。它们是通过帧级工作清单换来的确定性，而不是简单的漏调度。

### 6.6 请求优先级：收集范围、数值构成与当前实现观察

`updatePriority(layer, frameState)` 只遍历本帧 `_requestTiles`，并在所有 PageLOD 选择完成后执行。其目的不是影响“要不要细化”，而是在多个都需要加载的 Tile 之间决定谁先尝试占用网络槽位。`requestTiles` 使用 `a.priority - b.priority` 升序排序，因此数值更小的候选排在前面。

优先级由 `S3MTile.updatePriority` 把 foveated factor、pixel 和 distance 三个归一化分量压进不同十进制位；这是一种轻量的字典式排序近似：先偏向视线附近和屏幕上更重要的内容，再考虑距离。可见性与 PageLOD `canRefine` 决定候选集合，priority 只决定候选集合内的顺序。

当前实现有两项必须与算法解释分开看的事实：

1. `updateMinimumMaximumPriority` 会读取 `tile.pixel`，但当前 S3MTiles 模块没有为 `tile.pixel` 赋值；`S3MPageLod.update` 中的 pixel 是局部变量。该分量和相应 min/max 可能成为 `NaN`，从而使请求排序不可靠，但不会改变 Pixel LOD 的 `canRefine` 公式本身。
2. `_minimumPriority` / `_maximumPriority` 在 Layer 构造时初始化；当前调度模块中未见每帧重置。即使 pixel 问题修复，归一化范围也是跨已访问 Tile 累积，而不是严格的“本帧候选集合范围”。性能调优时应把它视为当前源码行为，而不是通用 S3M 规则。

### 6.7 Scheduler 的关键断点与一张有效的状态截图

| 位置 | 最少要截取的字段 | 这个断点最适合回答什么 |
| --- | --- | --- |
| `schedule` 开头 | `frameState.frameNumber`、root 数、三个 Layer 队列长度、`_stack.length`、`_selectPageLods.length` | 是否从一个干净的帧级选择过程开始 |
| `updateTile` 后 | `tile.visible`、`distanceToCamera`、`centerZDepth`、`visibilityPlaneMask`、`foveatedFactor` | 为什么该 Tile 被剪枝或保留 |
| `pageLod.update` 后 | `rangeMode`、`rangeData`、`canRefine`、包围体半径、child 是否已创建 | 为什么父层继续画或为什么需要 child |
| child 状态分流前 | `child.contentState`、`child.visible`、`requestedFrame`、`processFrame`、`touchedFrame` | child 当前是创建、下载、GPU 准备还是已接管；是否同帧被重复处理 |
| `_renderQueue` 汇总后 | selected PageLOD 数、每个 `renderEntities.length`、最终 render queue 长度、request tile priority | 本帧到底会画什么、会请求什么；不要只看页面画面 |

### 调度阶段现有截图

![冷启动：root Tile 首次进入请求分支](../debug-images/schedule_1.png)

图中断点位于 root Tile 的 `ContentState.UNLOADED` 分支。配套文字应说明：此时 `schedule` 已完成可见性判断，root 会进入 `_requestTiles`，但还没有进入解析和 GPU 创建；截图中的 root 状态、当前帧号和 root URL 是判断“是否发起首个请求”的核心证据。

![热运行或细化：PageLOD 计算 canRefine](../debug-images/schedule_2.png)

图中断点位于 PageLOD 遍历和 `canRefine` 分支。配套文字应说明：Tile 已经拥有 PageLOD 和 RenderEntity，当前 `rangeData`、`rangeMode`、`canRefine`、child 状态决定是继续选父层还是向更细层下钻。若截图中 `priority: NaN`，应按文档第 6.6 节记录为当前源码的优先级实现观察，不要把它误判为 PageLOD 的 `canRefine` 错误。

<!-- 截图占位符：Scheduler PageLOD 深度优先遍历结束。建议文件名：schedule-render-queue.png；断点：`selectPagelods` 汇总循环之后；应显示 stack.length、selected PageLOD 数、每个 renderEntities.length、layer._renderQueue.length。配套文字：本帧最终选择了哪些实体进入 updateTiles。 -->

> 截图占位符：`selectPageLods → _renderQueue` 的最终汇总结果。

**本节小结：** Scheduler 的本质不是递归地“把所有子 Tile 加载出来”，而是每帧做一份最小工作计划：不可见就剪枝；当前层够用就画当前层；需要细化但 child 未 ready 就保留父层并推进 child；child ready 才继续下钻。PageLOD 粒度、帧号去重、LRU touch 和后置优先级共同让这份计划既稳定又可扩展。

## 7. PageLOD 的 canRefine 判定：三种 LOD 公式

源码：[S3MPageLod.js:16](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MPageLod.js#L16)

`canRefine` 是一个布尔值，回答"当前精度是否不够、需要更细层级"。它由三种公式之一计算：

### 7.1 Distance 模式（rangeMode === 0）

```js
this.canRefine = distanceToCamera * lodRangeScale < rangeData;
```

**语义：** 相机到 PageLOD 包围体的距离足够小时，触发细化。`rangeData` 是这个 PageLOD 在 S3MB 文件中声明的距离阈值。

```text
distanceToCamera = 500m, rangeData = 800m, lodRangeScale = 1.0
  → 500 * 1.0 = 500 < 800 → canRefine = true（需要更细）

distanceToCamera = 1000m
  → 1000 * 1.0 = 1000 > 800 → canRefine = false（当前层够了）
```

### 7.2 Pixel 模式（rangeMode === 1）

```js
const height = context.drawingBufferHeight;
const theta = camera.frustum._fovy * 0.5;
const lamat = (height * 0.5) / Math.tan(theta);
const pixel = lamat * radius / distanceToCamera;
this.canRefine = pixel > rangeData * lodRangeScale;
```

**语义：** 包围球在屏幕上的投影像素大小超过阈值时，触发细化。这不是逐像素统计覆盖面积，而是一个基于几何关系的近似计算：

```text
pixel ≈ (屏幕高度/2) / tan(视场角/2) × 包围球半径 / 相机距离
```

距离越近、窗口越大、包围球越大 → pixel 越大 → 越倾向于细化。

### 7.3 GeometryError 模式（rangeMode === 2）

```js
const pixelSize = (geometricError * height) / 
                  (distanceToCamera * camera.frustum.sseDenominator) / 
                  resolutionScale;
this.canRefine = (pixelSize > 16 * lodRangeScale);
```

**语义：** 将几何误差投影到屏幕空间，误差超过 16 像素时细化。这里的 `16` 是当前 SDK 的实现常量。

### 7.4 lodRangeScale 的调控作用

`lodRangeScale` 是用户唯一的外部调节手段：

| lodRangeScale | 效果 |
| --- | --- |
| 调大（如 2.0） | Distance/Pixel 细化条件更难成立，降低网络和 GPU 压力，画质略降 |
| 调小（如 0.5） | 更早细化，画质更高，但网络请求和显存开销同步增加 |

## 8. 可见性判定：调度的前置门槛

源码：[S3MTile.js:174](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTile.js#L174)

在 LOD 计算之前，Scheduler 先通过 `updateVisibility` 判断 Tile 是否值得关注：

```js
S3MTile.prototype.updateVisibility = function(frameState, layer) {
    this.distanceToCamera = this.distanceToTile(frameState);
    this.centerZDepth = this.distanceToTileCenter(frameState);
    this.visibilityPlaneMask = this.visibility(frameState, parentVisibilityPlaneMask);
    this.visible = this.visibilityPlaneMask !== CullingVolume.MASK_OUTSIDE 
                   && this.distanceToCamera >= layer.visibleDistanceMin 
                   && this.distanceToCamera <= layer.visibleDistanceMax;
};
```

三个条件同时满足才算可见：

1. **视锥裁剪**：包围体不在相机视锥之外
2. **最小可见距离**：不小于 `visibleDistanceMin`
3. **最大可见距离**：不超过 `visibleDistanceMax`

Layer 级别还有高度裁剪：

```js
// S3MTilesLayer.js:887
function isLayerVisible(layer, frameState) {
    if (camera.positionCartographic.height < layer._minVisibleAltitude 
     || camera.positionCartographic.height > layer._maxVisibleAltitude) {
        return false;
    }
    return layer.visible;
}
```

**排查链：** 模型不显示时，第一步检查可见性，而非 LOD 或解析。

<!-- 截图占位符：Tile 可见性判定。建议文件名：tile-visibility.png；断点：S3MTile.updateVisibility 返回后；应显示 camera.positionWC、distanceToCamera、centerZDepth、visibilityPlaneMask、visible、visibleDistanceMin/Max。配套文字：只有视锥、距离范围和 Layer 可见性都通过，Tile 才能进入后续调度。 -->

> 截图占位符：`updateVisibility` 的相机、包围体和 `visible` 判定结果。

## 9. 父子 Tile 的切换时序

理解调度的关键在于理解"父层在什么时候让位给子层"。完整时序如下：

```text
帧 N：根 Tile READY
 └── PageLOD A 的 canRefine = true
      └── childTile 尚未创建
      └── 行为：createChildTile()，父 PageLOD 继续绘制
      └── ★ 本帧不会发 child 的网络请求

帧 N+1：child 存在但 UNLOADED
      └── 行为：loadTile(child) → 加入 _requestTiles
      └── requestContent() 发起 .s3mb 下载
      └── 父 PageLOD 继续绘制

帧 N+2~M：child 下载中 (LOADING)
      └── 不重复请求
      └── 父 PageLOD 继续绘制

帧 M+1：child 已解析、待 GPU（当前代码写入 `ContentState.LOADED`）
      └── 行为：processTile(child) → 创建 GPU 资源
      └── 父 PageLOD 继续绘制

帧 M+K：child READY
      └── 行为：stack.push(child) → 遍历 child 的 PageLOD
      └── 父 PageLOD 不再进入 selectPageLods
      └── ★ 视觉上：child 的几何替换父层
```

**两个关键点：**
1. 首次 `createChildTile()` 时不发网络请求——通常下一帧才加入 `_requestTiles`。
2. 在 child 未创建、UNLOADED、LOADING 或已解析待 GPU 时，父层会被选中并绘制；但 child 已创建后若被判为不可见，当前分支不会再显式选中父层，需结合包围体与 `visible` 排查。

<!-- 截图占位符：父子 Tile 接管过程。建议文件名：tile-parent-child-handoff.png；建议连续三张：父层继续绘制、child LOADING/处理、child READY 后进入 stack；应显示父/子 URL、contentState、canRefine、selected PageLOD 和 renderQueue。配套文字：父层持续显示的前提是 child 处于正常准备状态且可见；READY 后才下钻。 -->

> 截图占位符：父 PageLOD → child Tile 的三阶段接管过程。

## 10. 请求调度与优先级

当多个 Tile 同时需要下载时，不能无序发起请求。`S3MTile.updatePriority` 综合三个维度计算优先级：

```js
// S3MTile.js:306-322
S3MTile.prototype.updatePriority = function(layer, frameState) {
    // foveatedFactor：视线中心附近的 Tile 优先
    let foveatedDigits = isolateDigits(normalizedFoveatedFactor, 4, 4);
    // pixel：屏幕上看起来更大的优先（反向：大的数值小→优先级高）
    let pixelDigits = isolateDigits(1.0 - normalizedPixel, 4, 8);
    // distance：距离更近的优先
    let distanceDigit = isolateDigits(distancePriority, 4, 0);
    this.priority = foveatedDigits + pixelDigits + distanceDigit;
};
```

优先级越小的 Tile 越先被 Cesium `RequestScheduler` 分配到网络槽位。

---

# 第二部分：S3M 文件提供模型原材料

> 对应生产线 ②——S3MB 二进制格式的解析

## 11. 从网络请求到二进制解析的入口

源码：[S3MTile.js:252](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTile.js#L252)

当 Scheduler 将 Tile 放入 `_requestTiles` 后，`requestTiles(layer)` 遍历并调用 `tile.requestContent()`：

```text
requestContent()
 ├── 创建 Cesium Request（throttle + priority）
 ├── resource.fetchArrayBuffer()
 │    ├── RequestScheduler 接受 → 返回 Promise，状态 → LOADING
 │    └── RequestScheduler 拒绝 → 返回 undefined，稍后重试
 └── Promise.then → contentReadyFunction(layer, tile, arrayBuffer)
```

`contentReadyFunction` 是下载完成后的真正入口：

```js
// S3MTile.js:231-250
async function contentReadyFunction(layer, tile, arrayBuffer) {
    layer._cache.add(tile);

    let content;
    if (tile.fileExtension === 's3mb') {
        content = S3ModelParser.parseBuffer(arrayBuffer);  // ← 二进制解析
    }

    if (!content) {
        tile.contentState = ContentState.FAILED;
        return;
    }

    let data = await S3MContentParser.parse(layer, content, tile);  // ← 内容装配
    createChildren(tile, data);  // ← 建立 PageLOD 运行时对象
    tile.contentState = ContentState.LOADED;
}
```

**两步串联：**
1. `S3ModelParser.parseBuffer`：纯二进制解析，把 ArrayBuffer 拆成中间对象
2. `S3MContentParser.parse`：把中间对象装配为运行时的 PageLOD 和 RenderEntity

<!-- 截图占位符：requestContent 网络请求。建议文件名：request-content-network.png；断点：S3MTile.requestContent 中 fetchArrayBuffer 返回后；应同时显示 tile.contentResource.url、Request 状态、contentState=LOADING、Network 的 .s3mb 响应。配套文字：_requestTiles 只是候选清单，真正的请求在这里才尝试发出。 -->

> 截图占位符：`requestContent` 与 Network `.s3mb` 请求对应关系（URL、Request 状态、Tile 状态）。

<!-- 截图占位符：请求被 Cesium RequestScheduler 暂缓。建议文件名：request-throttled.png；断点：fetchArrayBuffer 返回 undefined 的分支；应显示 RequestScheduler 未接受请求、tile.requestedFrame、priority 和下一帧重试。配套文字：没有 Network 请求不一定是 URL 错误，也可能是请求节流。 -->

> 截图占位符：请求被节流时的 `undefined` Promise 与下一帧重试。

## 12. S3ModelParser.parseBuffer：S3MB 二进制格式剖析

源码：[S3ModelParser.js:1430](../S3M_SDK/S3M_JS/S3M_module/S3MParser/S3ModelParser.js#L1430)

### 12.1 文件头结构

```text
┌──────────────────────────────────────────────┐
│ S3MB 文件布局                                 │
├──────────────────────────────────────────────┤
│ [Float32] version                            │ ← 版本号（如 2.0, 3.0）
│ [Uint32]  compressedType  (version≥3)        │ ← 0=不压缩，其他=需解压
│ [Uint32]  unzipSize       (version≥2)        │ ← 解压后预期大小
│ [Uint32]  byteSize                           │ ← 数据段字节长度
│ [bytes]   数据段（可能是压缩的）                │
├──────────────────────────────────────────────┤
│           ↓ 解压后的数据主体 ↓                 │
│ [Uint32]  nOptions                           │
│ [...]     GroupNode（PageLOD 树结构）          │
│ [...]     Skeleton（几何数据：顶点/索引）       │
│ [...]     TexturePackage（纹理数据）           │
│ [...]     Material（材质定义）                  │
│ [...]     PickInfo（拾取信息）                  │
└──────────────────────────────────────────────┘
```

对应源码：

```js
// S3ModelParser.js:1430-1481
S3ModelParser.parseBuffer = function(buffer) {
    let bytesOffset = 0;
    let result = {
        version: undefined,
        groupNode: undefined,
        geoPackage: {},
        matrials: undefined,
        texturePackage: {}
    };

    let view = new DataView(buffer);
    result.version = view.getFloat32(bytesOffset, true);  // 小端序
    bytesOffset += 4;

    // version >= 3 才有压缩类型字段
    let compressedType = 0;
    if (result.version >= 3) {
        compressedType = view.getUint32(bytesOffset, true);
        bytesOffset += 4;
    }

    // version >= 2 读取解压大小（当前代码未用于校验）
    if (result.version >= 2.0) {
        let unzipSize = view.getUint32(bytesOffset, true);
        bytesOffset += 4;
    }

    let byteSize = view.getUint32(bytesOffset, true);
    bytesOffset += 4;

    // 关键分流：是否需要解压
    let unzipBuffer;
    if (result.version >= 3 && compressedType === 0) {
        unzipBuffer = buffer;  // 直接使用原 buffer
    } else {
        unzipBuffer = pako.inflate(...);  // 解压，bytesOffset 重置为 0
        bytesOffset = 0;
    }

    // 按固定顺序解析五大数据段
    bytesOffset = parseGroupNode(unzipBuffer, view, bytesOffset, result);
    bytesOffset = parseSkeleton(..., result.geoPackage, result.version);
    bytesOffset = parseTexturePackage(..., result.texturePackage, result.version);
    bytesOffset = parseMaterial(..., result);
    parsePickInfo(..., result.geoPackage, result.version);

    return result;
};
```

### 12.2 `bytesOffset` 机制：书签式顺序解析

整个解析过程维护一个全局 `bytesOffset`，像书签一样不断前移。每个子 parser 读完自己的段落后返回下一段的起始位置。

```text
bytesOffset 的推进：
  0 ──→ 文件头结束 ──→ GroupNode 结束 ──→ Skeleton 结束 ──→ Texture 结束 ──→ Material 结束 ──→ PickInfo
```

**这意味着：如果某个子 parser 读取的长度错误，后续所有段落都会从错误位置开始解析。** 排查格式问题时应逐段记录 offset 和输出，找到第一个错误位置。

### 12.3 parseGroupNode：建立 LOD 树结构

源码：[S3ModelParser.js:271](../S3M_SDK/S3M_JS/S3M_module/S3MParser/S3ModelParser.js#L271)

GroupNode 是 S3MB 的骨架，它描述了"这个文件内有哪些 LOD 分支、每个分支包含哪些几何"。

```text
GroupNode
 └── pageLods[]（一个或多个 PageLOD 记录）
      └── 每个 PageLOD 包含：
           ├── rangeList (Float32)         ← LOD 切换阈值
           ├── rangeMode (Uint16)          ← Distance/Pixel/GeometryError
           ├── boundingSphere              ← center(xyz, Float64×3) + radius(Float64)
           ├── obb (version≥3)             ← 有向包围盒
           ├── childTile (String)          ← 子 S3MB 文件名（空=叶子）
           └── geodes[]                    ← 几何引用列表
                └── 每个 geode：
                     ├── matrix (Float64×16)  ← 局部变换矩阵
                     └── skeletonNames[]      ← 引用 geoPackage 的 key
```

`parsePageLOD` 的二进制读取逻辑：

```js
// S3ModelParser.js:182-268
function parsePageLOD(buffer, view, bytesOffset, pageLods, version) {
    let pageLOD = {};
    pageLOD.rangeList = view.getFloat32(bytesOffset, true);    // 4 bytes
    bytesOffset += 4;
    pageLOD.rangeMode = view.getUint16(bytesOffset, true);     // 2 bytes
    bytesOffset += 2;

    // 包围球：center(3×Float64) + radius(Float64) = 32 bytes
    let center = {};
    center.x = view.getFloat64(bytesOffset, true); bytesOffset += 8;
    center.y = view.getFloat64(bytesOffset, true); bytesOffset += 8;
    center.z = view.getFloat64(bytesOffset, true); bytesOffset += 8;
    let radius = view.getFloat64(bytesOffset, true); bytesOffset += 8;
    pageLOD.boundingSphere = { center, radius };

    // version >= 3：额外读取 OBB（9×Float64 = 72 bytes）
    if (version >= 3) { /* ... 读取 center + xExtent + yExtent + zExtent ... */ }

    // 子文件名
    let res = parseString(buffer, view, bytesOffset);
    pageLOD.childTile = res.string;  // 空字符串 = 叶子节点
    bytesOffset = res.bytesOffset;

    // geode 列表
    let geodeCount = view.getUint32(bytesOffset, true);
    bytesOffset += 4;
    for (let i = 0; i < geodeCount; i++) {
        bytesOffset = parseGeode(buffer, view, bytesOffset, pageLOD.geodes);
    }

    pageLods.push(pageLOD);
    return bytesOffset;
}
```

### 12.4 parseSkeleton：几何数据（顶点/索引/属性）

Skeleton 是 S3MB 中体量最大的部分，存储所有几何原始数据。每个 skeleton 对应一个 `geoPackage[name]`：

```text
geoPackage[geoName]
 ├── vertexPackage
 │    ├── verticesCount           ← 顶点数量
 │    ├── vertexAttributes[]      ← 顶点属性数组
 │    │    ├── aPosition          ← 位置（Float32 × 3/4）
 │    │    ├── aNormal            ← 法线（Float32 × 3）
 │    │    ├── aColor             ← 顶点色（Uint8 × 4）
 │    │    └── aTexCoord0/1       ← 纹理坐标
 │    ├── compressOptions         ← 压缩标志位
 │    ├── instanceIndex           ← 实例化索引（-1 = 非实例）
 │    └── instanceBounds          ← 实例化包围范围
 │
 └── arrIndexPackage[]            ← 索引包数组
      └── 每个 indexPackage：
           ├── indexType           ← Uint16 或 Uint32
           ├── indicesTypedArray   ← 索引数据
           ├── primitiveType       ← 点/线/三角形
           └── materialCode        ← 关联的材质 ID
```

顶点数据的二进制读取示例（以 Position 为例）：

```js
// S3ModelParser.js:293-322
function parseVertex(buffer, view, bytesOffset, vertexPackage) {
    let verticesCount = view.getUint32(bytesOffset, true);
    bytesOffset += 4;

    let vertexDimension = view.getUint16(bytesOffset, true);  // 通常 3 或 4
    bytesOffset += 2;
    let vertexStride = view.getUint16(bytesOffset, true);
    bytesOffset += 2;

    let byteLength = verticesCount * vertexDimension * 4;  // Float32
    let vertexBuffer = new Uint8Array(buffer, bytesOffset, byteLength);
    bytesOffset += byteLength;

    vertexPackage.vertexAttributes.push({
        index: attrLocation['aPosition'],
        typedArray: vertexBuffer,
        componentsPerAttribute: vertexDimension,
        componentDatatype: 5126  // FLOAT
    });

    return bytesOffset;
}
```

### 12.5 parseTexturePackage：纹理数据

存储各种格式的纹理字节（DXT1/DXT5/CRN/WEBP/KTX2 等）：

```text
texturePackage[textureCode]
 ├── width / height              ← 纹理尺寸
 ├── compressType                ← 压缩格式（DXT5/CRN_DXT5/WEBP/...）
 ├── nFormat                     ← 像素格式
 ├── arrayBufferView             ← 纹理原始字节
 └── mipmap 层级信息
```

### 12.6 parseMaterial：材质定义

将纹理和渲染状态关联：

```text
result.materials
 └── materials[]
      └── 每个 material：
           ├── id / name           ← 材质唯一标识
           ├── ambient/diffuse/specular/shininess
           ├── alphaMode           ← 透明模式
           └── textureunitstates[] ← 纹理引用和采样参数
                ├── textureCode    ← 指向 texturePackage 的 key
                ├── addressmode    ← u/v 地址模式
                └── texmodmatrix   ← 纹理坐标变换矩阵
```

### 12.7 parseBuffer 输出总结

整个 `parseBuffer` 的输出是一个纯 JavaScript 中间对象：

```text
result = {
    version: 3.0,
    groupNode: { pageLods: [...] },        ← LOD 树 + geode 引用
    geoPackage: { "geo_001": {...}, ... },  ← 几何数据
    texturePackage: { "tex_001": {...} },   ← 纹理字节
    materials: { materials: [...] }         ← 材质定义
}
```

**它不含任何 GPU 资源**——没有 Buffer、没有 Texture 对象、没有 Shader。它只是把二进制字节翻译成了 JavaScript 可操作的结构化数据。

<!-- 截图占位符：parseBuffer 输出总览。建议文件名：parse-buffer-output.png；断点：parseBuffer 返回前；应显示 version、compressedType、bytesOffset、groupNode.pageLods.length、geoPackage 数量、texturePackage 数量和 materials。配套文字：二进制解析成功只代表结构化中间对象完整，尚未形成 GPU 资源。 -->

> 截图占位符：`S3ModelParser.parseBuffer` 返回前的中间对象统计与最后一个 `bytesOffset`。

## 13. S3MContentParser.parse：从中间对象到运行时描述

源码：[S3MContentParser.js:266](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MContentParser.js#L266)

`parseBuffer` 回答了"S3MB 字节分别是什么"，`S3MContentParser.parse` 回答"这些数据该怎样组合成可渲染对象"。

```js
S3MContentParser.parse = async function(layer, content, tile) {
    layer.dataVersion = content.version;
    let materialTable = await parseMaterial(layer.context, content, tile);
    let pagelods = parsePagelods(layer, content, materialTable);
    return pagelods;
};
```

### 13.1 parseMaterial：建立材质映射表

核心任务：将 `content.materials` 转换为 `materialTable[materialCode] = MaterialPass`。

```text
关联链：
  S3MB material.id → materialTable[materialCode] → indexPackage.materialCode → RenderEntity.material
```

纹理处理的三条路径（这是此方法为 `async` 的原因）：

| 纹理格式 | 处理方式 |
| --- | --- |
| DXT（默认） | 直接创建 `DDSTexture`，同步完成 |
| CRN_DXT5 | 调用 `CRNTranscoder.transcode` 转码后创建 DDSTexture |
| WEBP | `materialPass.createWebp(...)` 返回 Promise，需要异步解码 |

纹理缓存机制：以 `tile.fileName + textureCode` 为 key 查询 `context.textureCache`，命中则复用。

### 13.2 parsePagelods：保留 LOD 语义

```js
// S3MContentParser.js:231-263
function parsePagelods(layer, content, materialTable) {
    let pagelods = [];
    for (let i = 0; i < content.groupNode.pageLods.length; i++) {
        let pagelod = {};
        let pagelodNode = content.groupNode.pageLods[i];

        pagelod.rangeMode = pagelodNode.rangeMode;
        pagelod.childTile = pagelodNode.childTile;
        pagelod.rangeList = pagelodNode.rangeList;
        pagelod.isLeafTile = pagelod.childTile === '';  // 关键判定
        pagelod.renderEntities = [];

        // 包围体处理（有条件保留）
        if (pagelodNode.boundingSphere && (!pagelod.isLeafTile || layer.dataVersion > 2)) {
            pagelod.boundingVolume = { sphere: {...}, isCalc: false };
        }
        if (pagelodNode.obb) {
            pagelod.boundingVolume.obb = pagelodNode.obb;
        }

        parseGeodes(layer, content, materialTable, pagelodNode, pagelod);
        pagelods.push(pagelod);
    }
    return pagelods;
}
```

### 13.3 parseGeodes：几何、材质、工厂在此汇合

这是连接格式数据和渲染实体的关键函数：

```text
对每个 geode：
 ├── modelMatrix = layer.modelMatrix × geode.geoMatrix    ← 世界坐标变换
 ├── geoPackage[geoName] → vertexPackage + arrIndexPackage ← 几何数据
 ├── arrIndexPackage[0].materialCode → materialTable[code]  ← 材质
 ├── calcBoundingVolume(vertexPackage, modelMatrix)         ← 包围体
 └── S3MContentFactory[layer.fileType](options)             ← 创建 RenderEntity
```

`S3MContentFactory` 是一个工厂映射：

```text
"OSGBCacheFile" → S3MCacheFileRenderEntity  (CBD 使用)
"OSGBFile"      → S3MObliqueRenderEntity
```

**此步骤只创建 JavaScript 对象**，不创建 GPU buffer/shader/command。

### 13.4 createChildren：建立运行时 PageLOD 对象

回到 `S3MTile.js`，`contentReadyFunction` 的最后一步：

```js
// S3MTile.js:197-227
function createChildren(parent, datas) {
    for (let i = 0; i < datas.length; i++) {
        const pageLod = new S3MPageLod();
        let data = datas[i];

        pageLod.fileName = parent.baseUri + data.childTile;
        pageLod.rangeData = data.rangeList;
        pageLod.rangeMode = data.rangeMode;

        // 包围体变换
        if (data.boundingVolume.obb) {
            pageLod.boundingVolume = createBoundingBox(data.boundingVolume.obb, layer.modelMatrix);
        } else if (data.boundingVolume.sphere) {
            pageLod.boundingVolume = createSphere(data.boundingVolume.sphere, layer.modelMatrix);
        }

        pageLod.renderEntities = data.renderEntities;
        pageLod.isLeafTile = data.isLeafTile;
        parent.pageLods.push(pageLod);  // ← 挂入 Tile 的 LOD 树
    }
}
```

至此，一个 `.s3mb` 文件从二进制字节完成了到运行时对象的完整转换：

```text
ArrayBuffer
  → S3ModelParser.parseBuffer → 中间对象 (groupNode/geoPackage/texturePackage/materials)
  → S3MContentParser.parse   → PageLOD 描述 + RenderEntity
  → createChildren           → tile.pageLods[] 建立完成
  → tile 进入“已解析、待 GPU”中间阶段（当前代码写入未定义的 `ContentState.LOADED`）
```

<!-- 截图占位符：S3MContentParser.parse 装配结果。建议文件名：content-parser-assembly.png；断点：`await S3MContentParser.parse(...)` 返回后、`createChildren` 之前；应显示 content.version、materialTable 的材质/纹理数量、pagelods.length、每个 PageLOD 的 rangeMode/rangeList/childTile/renderEntities.length，以及 layer.fileType。配套文字：此时已完成格式对象到 RenderEntity 描述的装配，但还没有 GPU buffer、shader 或 DrawCommand。 -->

> 截图占位符：`S3MContentParser.parse` 返回的 PageLOD 描述、材质表和 RenderEntity 数量。

## 14. S3MB 格式的完整数据流图

```text
┌─────────────────────────────────────────────────────────────────────┐
│                    .s3mb 文件 (ArrayBuffer)                          │
├─────────────────────────────────────────────────────────────────────┤
│  文件头                                                              │
│  ┌──────────┬───────────────┬────────────┬──────────┐              │
│  │ version  │ compressType  │ unzipSize  │ byteSize │              │
│  └──────────┴───────────────┴────────────┴──────────┘              │
│                         │                                           │
│              ┌──────────┴──────────┐                                │
│              │ pako.inflate (如需) │                                 │
│              └──────────┬──────────┘                                │
│                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ GroupNode                                                    │   │
│  │  └─ PageLOD[]                                               │   │
│  │       ├─ rangeList/rangeMode    → S3MPageLod.rangeData      │   │
│  │       ├─ boundingSphere/OBB     → S3MPageLod.boundingVolume │   │
│  │       ├─ childTile (string)     → S3MPageLod.fileName       │   │
│  │       └─ geodes[]                                           │   │
│  │            └─ skeletonNames[]   → geoPackage 的引用 key      │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ Skeleton (geoPackage)                                       │   │
│  │  └─ geoPackage[name]                                        │   │
│  │       ├─ vertexPackage          → RenderEntity 的顶点数据    │   │
│  │       └─ arrIndexPackage[]      → RenderEntity 的索引数据    │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ TexturePackage                                              │   │
│  │  └─ texturePackage[code]        → MaterialPass 的纹理       │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ Material                                                    │   │
│  │  └─ materials[]                 → MaterialPass 对象          │   │
│  ├─────────────────────────────────────────────────────────────┤   │
│  │ PickInfo                        → BatchTable / 选择高亮     │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

# 第三部分：通用渲染（概要）

> 以下属于 ③④ 的通用 WebGL/Cesium 渲染流程，不是 S3M 的专有设计。

## 15. GPU 资源创建（概要）

源码：[S3MTile.js:325](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTile.js#L325), [S3MCacheFileRenderEntity.js:247](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/Factory/S3MCacheFileRenderEntity.js#L247)

当 Tile 处于“已解析、待 GPU”中间阶段时，Scheduler 将其放入 `_processTiles`。当前源码以未定义的 `ContentState.LOADED` 表达这一阶段，详见第 6 节的状态机说明。`processTiles` 调用 `tile.transformResource()`，它遍历所有 RenderEntity，逐步创建 GPU 资源：

```text
transformResource 执行顺序：
  createBatchTable    → 选择/高亮数据
  createPickIds       → 拾取 ID
  createBuffers       → 顶点/索引 → GPU VertexBuffer/IndexBuffer
  createShaderProgram → 着色器编译
  createCommand       → 组装 DrawCommand
```

GPU 资源创建通过 `frameState.jobScheduler` 预算分帧执行。所有 entity 都 ready 后，`tile.contentState` 才进入 `READY`。

<!-- 截图占位符：GPU 资源分帧创建。建议文件名：transform-resource-jobs.png；断点：S3MTile.transformResource 或 RenderEntity.transformResource；应显示 vertexBufferToCreate、indexBufferToCreate、shaderProgramToCreate 三个队列跨帧减少，VertexArray/ShaderProgram/colorCommand 和 entity.ready。配套文字：解析完成不等于 GPU ready，jobScheduler 可能让这一步持续多个 frame。 -->

> 截图占位符：`transformResource` 的三类 GPU 创建队列与 `entity.ready` 状态。

## 16. DrawCommand 提交（概要）

源码：[S3MCacheFileRenderEntity.js:259](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/Factory/S3MCacheFileRenderEntity.js#L259)

当 RenderEntity ready 且被 Scheduler 选入 `_renderQueue` 后，每帧 `updateTiles` 调用 entity 的 `update()`：

```text
entity.update(frameState)
  → push colorCommand 到 frameState.commandList
  → Cesium 在对应 pass 中执行该命令
  → GPU 绘制三角形 → 屏幕出现像素
```

`DrawCommand` 携带了 `VertexArray`、`ShaderProgram`、`UniformMap`、`RenderState` 和 `Pass` 等完整信息。它不是已经画好的像素，而是一张"请在本帧按这些资源绘制"的任务单。

<!-- 截图占位符：DrawCommand 提交前后。建议文件名：update-command-list.png；断点：S3MCacheFileRenderEntity.update 中 push 前后；应显示 entity.ready、colorCommand、style3D.fillStyle、command.pass、frameState.commandList.length 前后值。配套文字：RenderEntity 已 ready 仍要被 Scheduler 选中并 push command，才有机会进入 Cesium 后续渲染 pass。 -->

> 截图占位符：`RenderEntity.update` 将 `colorCommand` push 到 `frameState.commandList` 的前后对照。

## 17. 缓存与回收（概要）

源码：[S3MLayerCache.js](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerCache.js)

- 每帧 Scheduler 对访问的 Tile 调用 `touchTile`，标记为近期使用。
- `postPassesUpdate` 阶段调用 `unloadTiles`，按 LRU 策略回收不活跃的 Tile。
- `tile.free()` 销毁 PageLOD 和 RenderEntity 的 GPU 资源。
- 再次可见时重新走请求→解析→资源创建链路。

<!-- 截图占位符：Cache 回收。建议文件名：cache-unload-and-reload.png；断点：postPassesUpdate/freeResource/unloadTile；应显示 tile.cacheNode、touchedFrame、contentState、pageLods.length，以及重新进入视野后的 URL 和请求状态。配套文字：touch 保护当前访问内容，free 后 Tile 才能重新走冷启动链路。 -->

> 截图占位符：LRU touch、回收和重新请求的前后状态。

---

# 第四部分：融会贯通

## 18. 完整因果链一览

```text
cbd.scp 配置
  → modelMatrix + rootTile 建立

每帧 update：
  → Scheduler 遍历可见 Tile 树
    → PageLOD.canRefine 判定（Distance/Pixel/GeometryError）
      → 选中当前层 or 请求更细层
        → requestContent → fetchArrayBuffer
          → S3ModelParser.parseBuffer（二进制 → 中间对象）
            → S3MContentParser.parse（中间对象 → PageLOD + RenderEntity）
              → createChildren → tile.pageLods 建立
                → transformResource → GPU Buffer/Shader/VertexArray
                  → createCommand → DrawCommand
                    → frameState.commandList → GPU 绘制 → 屏幕像素
```

## 19. 调度策略与数据格式的协同设计

S3M 的核心设计智慧在于 **调度策略和数据格式的耦合**：

| 设计决策 | 调度侧的体现 | 数据格式侧的体现 |
| --- | --- | --- |
| 按需加载 | Scheduler 只在 canRefine 时才创建 childTile | 每个 PageLOD 在文件内声明 childTile 路径 |
| 渐进细化 | 父层在 child 就绪前持续显示 | S3MB 同时存储当前层几何和子层入口 |
| 空间索引 | 可见性判定使用包围体快速裁剪 | S3MB 内嵌 boundingSphere/OBB |
| 阈值可调 | lodRangeScale 统一缩放 | rangeList 存储数据生产时的建议阈值 |
| 类型分流 | fileType 决定 RenderEntity 工厂 | scp 配置声明 s3m:FileType |

## 20. 排查路线图

当遇到问题时，按以下顺序缩小范围：

```text
模型完全不显示
  → 检查 layer.ready（配置是否成功）
  → 检查 isLayerVisible（高度/视口是否可见）
  → 检查 rootTile.visible（包围体是否在视锥内）
  → 检查 rootTile.contentState（是否有网络请求）

模型加载但 LOD 不动
  → 检查 PageLOD.canRefine（阈值是否合理）
  → 检查 childTile 是否创建（是否遍历到该 PageLOD）
  → 检查 child.visible 和 contentState

模型解析错误
  → 检查 parseBuffer 的 version 和 compressedType
  → 逐段检查 bytesOffset（哪个子 parser 出错）
  → 检查 groupNode.pageLods.length 和 geoPackage 数量

模型数据正确但不显示
  → 检查 RenderEntity.ready（GPU 资源是否创建完成）
  → 检查 colorCommand（DrawCommand 是否存在）
  → 检查 frameState.commandList 长度变化
```

### 20.1 截图补充总表

文档中的截图应服务于“状态转移”说明，而不是单纯展示 DevTools 界面。建议按下面的优先级逐步补齐：

| 优先级 | 建议截图 | 当前状态 | 图片旁必须回答的问题 |
| --- | --- | --- | --- |
| P0 | `load-config_1.png`、`load-config_2.png` | 已有 | 配置读到了什么、root Tile 如何建立、首个 URL 和包围体是什么？ |
| P0 | `schedule_1.png`、`schedule_2.png` | 已有 | 冷启动 root 为什么进入请求、热运行 PageLOD 为什么触发 `canRefine`？ |
| P0 | `update.png` | 已有 | `S3MTilesLayer.update` 四个阶段从哪里开始、各阶段输出给谁？ |
| P0 | `request-content-network.png` | 占位 | `_requestTiles` 中的候选如何变成真实 `.s3mb` 网络请求？请求被节流时是什么状态？ |
| P0 | `parse-buffer-output.png`、`content-parser-assembly.png` | 占位 | 二进制中间对象何时完整、何时已经装配成 PageLOD/RenderEntity？ |
| P1 | `tile-visibility.png`、`schedule-render-queue.png` | 占位 | 可见性剪枝后本帧到底选择了哪些 PageLOD 和实体？ |
| P1 | `tile-parent-child-handoff.png`、`schedule-cold-vs-hot.png` | 占位 | 冷启动、热运行和父子 Tile 接管的差别是什么？ |
| P1 | `transform-resource-jobs.png`、`update-command-list.png` | 占位 | 解析完成后为什么还要等待 GPU job，以及 ready 实体如何进入 commandList？ |
| P2 | `cache-unload-and-reload.png` | 占位 | touch、LRU 回收和重新进入视野后的冷启动如何衔接？ |

每张图片建议配三句短文：第一句说明“断点在哪个方法”；第二句列出“此刻最重要的 3～6 个字段”；第三句明确“从这些字段能得出什么结论，下一步应追哪个方法”。避免只写“这里可以看到 Tile 已加载”，因为“已下载、已解析、GPU ready、已提交命令”是四个不同结论。

## 21. 源码阅读路线

建议按以下顺序阅读源码，每个文件只需关注标注的核心方法：

| 顺序 | 文件 | 核心关注 |
| --- | --- | --- |
| 1 | `S3MTilesLayer.js` | `loadConfig`（配置）、`update`（帧驱动） |
| 2 | `S3MLayerScheduler.js` | `schedule`（完整的调度算法，仅 153 行） |
| 3 | `S3MPageLod.js` | `update`（三种 LOD 公式，仅 44 行） |
| 4 | `S3MTile.js` | `requestContent`、`contentReadyFunction`、`transformResource` |
| 5 | `S3ModelParser.js` | `parseBuffer`（入口）、`parsePageLOD`、`parseSkeleton` |
| 6 | `S3MContentParser.js` | `parse`、`parsePagelods`、`parseGeodes` |
| 7 | `S3MCacheFileRenderEntity.js` | `transformResource`、`createCommand`、`update` |

其中 `S3MLayerScheduler.js`（153 行）和 `S3MPageLod.js`（65 行）是理解 S3M 调度最精简的两个文件——建议优先完整阅读。

## 附：与 Cesium 3D Tiles 的对应参考

| S3M 对象 | Cesium 3D Tiles 对应 | 差异要点 |
| --- | --- | --- |
| `S3MTilesLayer` | `Cesium3DTileset` | 3D Tiles 有更完整的 style/statistics/events |
| `S3MTile` + `S3MPageLod` | `Cesium3DTile` | S3M 的 LOD 边嵌在 S3MB 内部；3D Tiles 通过 tileset.json 描述 |
| `pageLod.canRefine` | `canTraverse` | S3M 比较 range；3D Tiles 比较 SSE |
| `S3ModelParser` | Content Factory + Model Pipeline | S3M 直接读取自定义二进制；3D Tiles 走 b3dm/glb 等标准格式 |
| `S3MCacheFileRenderEntity` | `Cesium3DTileContent` / Model | S3M 直接组织 VA/SP/DC；3D Tiles 封装更多细节 |
