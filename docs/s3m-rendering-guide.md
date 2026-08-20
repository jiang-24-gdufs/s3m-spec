# CBD S3M 渲染流程导读

<!-- markdownlint-disable MD013 -->

> 面向对象：没有 WebGL 经验、希望从 CBD 示例进入 S3M 源码的开发者。本文以 `S3M_SDK/S3M_JS/CBD.html` 为唯一主线，说明一个 S3M 数据集怎样从配置文件进入 Cesium 场景、怎样进行 LOD 选择、怎样解析 S3MB、怎样创建 GPU 资源并最终绘制。Cesium `Cesium3DTileset` 仅作为架构参考，不作为本文的主流程。

## 1. 先用一句话理解 S3M 渲染

浏览器中的 JavaScript 不会直接把“建筑模型”交给屏幕。它每帧先判断相机现在需要哪些 S3MB 文件，再把文件中的顶点、索引、纹理和材质整理为 GPU 能读的数据，最后向 Cesium 提交“画这些三角形”的命令。GPU 真正执行命令后，屏幕上才出现 CBD 模型。

可以把整个过程想成一条小型生产线：

```text
相机位置决定需要哪些细节
  → S3M 文件提供模型原材料
  → 解析器把二进制原材料拆成几何/纹理/材质
  → GPU 缓冲和着色器准备好画法
  → DrawCommand 让 Cesium 在正确的渲染阶段发出绘制调用
```

这里的 WebGL 是浏览器和 GPU 之间的底层图形接口；CBD 页面没有在业务代码中直接手写 WebGL 调用，而是通过 Cesium 的 `Buffer`、`VertexArray`、`ShaderProgram` 和 `DrawCommand` 等对象间接使用它。调试 S3M 时，优先理解这些对象之间的数据流，不必先学习全部 WebGL API。

### 1.1 阅读范围与核心结论

CBD 使用的是本地精模数据：

```text
CBD.html
  └─ data/CBD/cbd.scp                 顶层配置（JSON）
       └─ Tile_-14624_42667_0000.s3mb 根 S3MB
            └─ 后续 child S3MB          由根包内 PageLOD 指向
```

`cbd.scp` 的 `extensions["s3m:FileType"]` 为 `OSGBCacheFile`。因此 CBD 的真实渲染末端是 `S3MCacheFileRenderEntity`，而不是 `S3MObliqueRenderEntity`。

一个成功的渲染帧应满足下面的因果链：

```text
配置已建立根 tile
  → 根/子 tile 通过可见性和 LOD 被 scheduler 选中
  → tile 请求对应 .s3mb
  → S3MB 被解析为 PageLOD、几何、纹理、材质和 pick 信息
  → PageLOD 生成 RenderEntity
  → Vertex/Index buffer、ShaderProgram、VertexArray 依次完成
  → RenderEntity 创建 DrawCommand
  → DrawCommand 被 push 到 frameState.commandList
  → Cesium 在本帧对应 pass 中执行绘制
```

本文不只看“页面有模型”。每个箭头都给出可观察对象、源码断点和判断依据；任何空白、LOD 不动、纹理异常或拾取错误都可以定位到一个具体阶段。

### 1.2 初学者词汇表

| 术语 | 在本文中的简单含义 | 不必一开始掌握的细节 |
| --- | --- | --- |
| CPU / JavaScript | 浏览器中做判断、解析和组织工作的部分 | JavaScript 引擎内部实现 |
| GPU | 专门并行计算、最终把模型变成像素的硬件 | GPU 指令集和驱动 |
| 顶点与索引 | 顶点是三角形的点；索引说明哪些点组成一个三角形 | 各类顶点压缩格式 |
| Buffer | 已上传到 GPU 的顶点、索引等数据容器 | WebGL buffer 的绑定细节 |
| ShaderProgram | GPU 上运行的小程序，决定顶点如何变换、像素如何着色 | GLSL 语法和全部 shader 分支 |
| Texture / Material | 纹理是图片数据；材质规定模型怎样使用纹理和颜色 | 纹理压缩与光照模型 |
| Tile / LOD | Tile 是可按需加载的数据单元；LOD 是远处用粗、近处用细的策略 | S3MB 二进制字段布局 |
| DrawCommand | Cesium 对“一次绘制”的描述；最终会转为底层图形调用 | 渲染 pass 的全部排序规则 |

**本节小结：** 先把 S3M 看成“按相机需要逐步准备绘制命令”的系统。后文每个复杂对象都可对应到这条生产线中的一个环节。

## 2. 总体架构：谁负责什么

```text
Cesium Scene / FrameState
  └─ scene.primitives
       └─ S3MTilesLayer                 数据集级 primitive 与生命周期总控
            ├─ _rootTiles: S3MTile[]    当前已知 tile 树的根
            ├─ S3MLayerScheduler        本帧可见性、LOD、请求/处理/绘制选择
            ├─ _requestTiles            本帧应发网络请求的 tile
            ├─ _processTiles            已解析、应创建 GPU 资源的 tile
            ├─ _renderQueue             本帧应调用 update 的 RenderEntity
            └─ S3MLayerCache            tile 的最近使用与回收

S3MTile                              一个 S3MB 文件的运行时状态
  ├─ contentResource                  当前 .s3mb 的 Cesium Resource
  ├─ boundingVolume / visible         可见性与距离判断基础
  ├─ pageLods: S3MPageLod[]           当前文件声明的多个细化分支
  └─ contentState                     请求、解析、资源创建的阶段状态

S3MPageLod                           “当前内容 + 可选 child tile”的 LOD 边
  ├─ rangeMode / rangeData            是否继续细化的阈值
  ├─ renderEntities                   当前 LOD 要画的几何实体
  └─ childTile                        更细 S3MTile，按需创建

S3MCacheFileRenderEntity             CBD 的实际渲染实体
  ├─ vertexPackage / arrIndexPackage  CPU 侧顶点、索引和属性描述
  ├─ material / BatchTable            材质、纹理、选择与高亮数据
  ├─ VertexArray / ShaderProgram      GPU 资源
  └─ DrawCommand                      Cesium 可执行绘制命令
```

最重要的层次区分：

- `S3MTilesLayer` 是一个**数据集级调度器**，不是单个模型。
- `S3MTile` 对应一个 S3MB 内容文件及其子 LOD 关系，不等于某一条 DrawCommand。
- `S3MPageLod` 才是实际做“父层或子层”决策的粒度。
- `RenderEntity` 才携带一个可被转成 GPU 资源和 DrawCommand 的 geode/几何实体。

**本节小结：** `Layer` 管全局，`Tile` 管一个 S3MB 文件的生命周期，`PageLOD` 决定当前画父层还是继续找子层，`RenderEntity` 才真正准备 GPU 绘制资源。分清这四层，就不会把“文件下载”“LOD 决策”和“画三角形”混为一谈。

## 3. 渲染流程总览

| 阶段 | 主要方法 | 输入 → 输出 | 读到这里应确认 |
| --- | --- | --- | --- |
| A. 配置 | `S3MTilesLayer.loadConfig` | `cbd.scp` → `fileType`、`modelMatrix`、`_rootTiles` | `layer.ready` 为 true，根 tile URL 正确 |
| B. 帧前准备 | `prePassesUpdate` | 新帧 → 清空帧级队列、重置 cache | 队列从上一帧结果清空，但根 tile/已加载内容仍存在 |
| C. 选择 | `S3MLayerScheduler.schedule` | 相机 + tile 树 → 三个本帧队列 | 可见、需加载、待处理、可渲染的对象落入正确队列 |
| D. 请求 | `S3MTile.requestContent` | `contentResource` → `ArrayBuffer` Promise | Network 中对应 `.s3mb` 返回 200 或请求被明确节流/取消 |
| E. 二进制解析 | `S3ModelParser.parseBuffer` | S3MB bytes → group/geometry/texture/material/pick 对象 | `content.groupNode`、`geoPackage`、`texturePackage` 存在 |
| F. 渲染适配 | `S3MContentParser.parse` | 格式对象 → PageLOD + RenderEntity | `tile.pageLods` 与其 `renderEntities` 非空 |
| G. GPU 处理 | `S3MTile.transformResource` | CPU typed array → buffer/shader/command | 所有相关 `renderEntity.ready === true` |
| H. 命令提交 | `S3MCacheFileRenderEntity.update` | ready entity → `frameState.commandList` | `colorCommand` 存在且 commandList 长度增加 |
| I. 回收 | `postPassesUpdate` / `S3MLayerCache` | 非活跃 tile → `free()` | 资源释放不影响当前被 touch 的可见 tile |

## 4. 阶段 A：`loadConfig` 建立 S3M 的坐标与根节点

源码：[S3MTilesLayer.js:371](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTilesLayer.js#L371)。

### 4.1 它做什么

`loadConfig(url)` 的输入只是配置 URL，但它输出了后续所有模块依赖的四类状态：

```text
Resource 基址
  _url / _basePath / _baseResource
    └─ 任何 root 或 child 文件都由它派生 URL

空间定位
  position → _position → modelMatrix / invModelMatrix
    └─ S3MB 内局部 geode 坐标最终借此放到地球坐标

格式分流
  extensions["s3m:FileType"] → layer.fileType
    └─ OSGBCacheFile → S3MCacheFileRenderEntity

根节点
  config.tiles 或 config.rootTiles → new S3MTile(...) → _rootTiles
```

CBD 默认 `isS3MB: true`，虽然配置文件后缀为 `.scp`，仍会调用 `fetchJson()`。它读取 `position` 后，在 3D 模式下用 `Cesium.Transforms.eastNorthUpToFixedFrame` 构造 ENU 矩阵。每一个 geode 后续都会计算：

```text
RenderEntity.modelMatrix = layer.modelMatrix × geode.geoMatrix
```

所以模型位置错误时，第一步不是检查顶点值，而是检查 `position`、`layer.modelMatrix` 与根 tile 包围盒是否一致。

### 4.2 推荐断点与观察值

| 断点后观察 | 正确含义 | 常见失败解释 |
| --- | --- | --- |
| `resource.url` | 当前配置真正请求的 URL | 相对路径、服务根地址或跨域错误 |
| `layer._basePath` | child S3MB 派生 URL 的基础 | 服务 Realspace 路径拼接错误 |
| `layer.fileType` | 应为 `OSGBCacheFile` | 后续 factory 找不到渲染实体或走错实体类 |
| `layer._position` / `modelMatrix` | 地理插入点和局部坐标变换 | 坐标单位/经纬度/高程错误导致整体偏移 |
| `layer._rootTiles.length` | 已建立的根节点数 | 配置的 `tiles` / `rootTiles` 缺失或格式不兼容 |

`readyPromise` 在此阶段 resolve。它**只代表配置和根节点建立，绝不代表根 S3MB 已下载，更不代表模型已经画出。**

**本节小结：** 配置阶段的任务是回答“模型在哪里”和“从哪里开始加载”，而不是把模型画出来。若整体位置错误或根文件根本没有请求，先回到这里检查 URL、`fileType` 与 `modelMatrix`。

## 5. 阶段 B/C：每帧驱动与 Scheduler 的真正职责

源码入口：[S3MTilesLayer.update](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTilesLayer.js#L937)。

```text
prePassesUpdate
  └─ 新帧时清空 _requestTiles / _processTiles / _renderQueue

S3MTilesLayer.update
  ├─ scheduler.schedule(layer, frameState)
  ├─ requestTiles(layer)
  ├─ processTiles(layer, frameState)
  └─ updateTiles(layer, frameState)

postPassesUpdate
  └─ cache.unloadTiles(...)
```

`_requestTiles`、`_processTiles`、`_renderQueue` 都是**本帧工作清单**，不是永久状态容器。调试时不要只看数组长度；数组被清空后，tile 本身仍保留 `contentState`、`pageLods`、GPU 资源和 cache node。

### 5.1 Scheduler 输入和输出

源码：[S3MLayerScheduler.js:62](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerScheduler.js#L62)。

```text
输入
  layer._rootTiles、已展开的 childTile、frameState.camera、frameState.cullingVolume

输出
  _requestTiles  ：本帧需要尝试请求的 S3MTile
  _processTiles  ：S3MB 已解析、需要推进 GPU 创建的 S3MTile
  _renderQueue   ：本帧应该执行 entity.update 的 RenderEntity
```

它分两步工作：先处理每个 root tile 的可见性和状态，再用深度优先 stack 遍历 READY tile 内的 PageLOD。它本身不发请求、不解压 S3MB、不创建 buffer；它只是把“现在相机所需的内容”分类给后面的阶段。

### 5.2 root tile 的状态分流

```text
updateTile(root)
  ├─ root.visible === false  → 跳过：不请求、不处理、不渲染
  ├─ UNLOADED                → _requestTiles
  ├─ 已解析、待 GPU          → _processTiles
  └─ READY                   → 放入 stack，开始检查其 PageLOD
```

`updateTile()` 内部调用 `S3MTile.updateVisibility()`，计算到相机距离、视锥 mask、`visible` 和 foveated factor。`touchTile()` 则把可访问 tile 标记为近期使用，防止 cache 在帧后过早回收它。

根 tile 不可见时，整个根分支不会产生请求或绘制任务。这是空白模型排查中最先应确认的事实：若 `root.visible === false`，不应继续追 S3MB parser。

**本节小结：** Scheduler 像分诊台：它只把 tile 分到“下载、准备 GPU、绘制”三类本帧清单，本身不下载、不解压、也不调用 GPU。这样分帧处理能防止一次加载大量数据卡住页面。

## 6. 阶段 C 详细说明：PageLOD 如何实现渐进细化

本节给出渲染总览中的 PageLOD 位置；若希望单独理解格式字段、运行时对象、父子切换时序和断点，请读 [PageLOD 工作机制](./s3m-page-lod.md)。

### 6.1 PageLOD 是 LOD 的实际粒度

一个 `S3MTile` 下载并解析后，可包含多个 `S3MPageLod`。每个 PageLOD 持有：

- 当前层 `renderEntities`：可以立即绘制的几何；
- `rangeMode` 和 `rangeData`：是否需要更细层级；
- `childTile`：更精细 S3MB 的延迟创建运行时节点；
- `boundingVolume`：判定距离和投影像素的空间范围。

因此“一个 tile 是否细化”并不精确；更准确的表述是：**tile 中的每个 PageLOD 分支依据自己包围体和阈值，决定是否把控制权交给 child tile。**

### 6.2 Scheduler 的 PageLOD 状态机

| 条件 | 当前帧 scheduler 行为 | 父 PageLOD 是否仍入 `_renderQueue` |
| --- | --- | --- |
| `isLeafTile` | 直接选择当前 PageLOD | 是 |
| `canRefine === false` | 当前层精度够，直接选择 | 是 |
| `canRefine === true`，child 未创建 | `createChildTile`，只 touch | 是 |
| child 为 `UNLOADED` | 放入 `_requestTiles` | 是 |
| child 正在下载 | 不重复请求 | 是 |
| child 已解析、待 GPU | 放入 `_processTiles` | 是 |
| child 为 `READY` | push 到 stack，继续遍历 child 的 PageLOD | 否 |
| child 不可见 | 不继续处理该 child | 否；应检查该分支的父/子包围体 |

这张表解释了 CBD 的连续视觉效果：**在更细数据还没 READY 前，父 PageLOD 一直被选中并绘制；child READY 后 scheduler 不再把父 PageLOD 放进本分支的 render queue，而转到 child。**

### 6.3 `S3MPageLod.update` 的三种 LOD 公式

源码：[S3MPageLod.js:16](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MPageLod.js#L16)。

```text
Distance 模式
  canRefine = distanceToCamera × lodRangeScale < rangeData

Pixel 模式
  pixel = drawingBufferHeight / (2 × tan(fovy / 2))
          × boundingVolume.radius / distanceToCamera
  canRefine = pixel > rangeData × lodRangeScale

GeometryError 模式（当前实现）
  pixelSize = rangeData × drawingBufferHeight
              / (distanceToCamera × sseDenominator × pixelRatio)
  canRefine = pixelSize > 16 × lodRangeScale
```

`lodRangeScale` 是用户可调的阈值倍率：

- 调大：Distance/Pixel 的细化条件更难成立，通常减少请求、更早保留父层、降低 GPU 负担。
- 调小：更早细化，画质与网络/显存压力通常同时提高。

理解 LOD 时，把相机固定后观察一个 PageLOD 的 `rangeMode`、`rangeData`、包围体半径、相机距离和 `canRefine`。如果 `canRefine` 符合公式但没有 child 请求，再回到 Scheduler 状态机检查 child 是否已创建、是否可见和 contentState。

这里的 `pixel` 不是屏幕上真实覆盖的像素逐个计数，而是由包围球、视场角和距离计算出的近似尺寸；数值越大，通常越值得加载细节。GeometryError 分支里的固定阈值 `16` 是这份 SDK 当前代码的实现选择，不应当当作所有 S3M 数据或版本的通用标准。

### 6.4 一次细化的时序

网络和 JobScheduler 会使帧数变化，但状态因果固定：

```text
1. root UNLOADED → root 加入 _requestTiles → 请求 root.s3mb
2. root 解析完成 → root 加入 _processTiles → 创建 root 的 GPU 资源
3. root READY，PageLOD 需要细化 → 首次创建 child，父层继续画
4. 后续帧 child UNLOADED → child 加入 _requestTiles，父层继续画
5. child 已解析 → child 加入 _processTiles，父层继续画
6. child READY → scheduler 深入 child，child 的 PageLOD 接管绘制
```

特别注意第 3 步：首次 `createChildTile()` 时，当前实现仅创建并 touch child，并不在同一帧调用 `loadTile()`；通常下一帧才把它放入 `_requestTiles`。这不是网络漏发，而是当前 scheduler 的明确两帧时序。

### 6.5 LOD 判定与请求优先级是两件事

`pageLod.canRefine` 决定“需不需要更细”；`tile.priority` 决定“多个需要请求的 tile 哪个先发”。Scheduler 先收集需要请求的 tile，最后才调用 `updatePriority()`，`requestTiles()` 再按 priority 排序。

当前源码中有两项需要特别注意的实现观察：

1. `ContentState.js` 定义了 `PARSING`，但 scheduler 和 `S3MTile` 又读取/写入 `ContentState.LOADED`；该枚举成员当前并不存在。JavaScript 中这会得到 `undefined`，两侧比较仍可能碰巧成立，但它不是可靠的状态机契约。本文把这段称为“已解析、待 GPU”的中间阶段，而不把 `LOADED` 当成有效枚举值。
2. `S3MPageLod.update()` 的 Pixel 值是局部变量，当前 S3MTiles 模块中没有发现对 `tile.pixel` 的赋值；但请求优先级计算读取 `tile.pixel`。因此 Pixel LOD 本身仍按公式判断，但请求排序的 pixel 分量可能为 `NaN`。应将“是否细化”和“请求顺序是否合理”分开观察。

**本节小结：** LOD 的目的不是“总是加载最细模型”，而是在画质和加载成本之间做选择。父层会在子层还不可画时继续显示，因此相机移动时应看到渐进替换，而不是长时间空洞。

## 7. 阶段 D/E：请求与 S3MB 二进制解析

### 7.1 `S3MTile.requestContent`：发请求但不保证本帧已排队

源码：[S3MTile.js:252](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTile.js#L252)。

方法克隆 `contentResource`，以 Cesium `Request` 配置 `throttle`、`throttleByServer`、`RequestType.TILES3D`、priority function 和 server key 后调用 `fetchArrayBuffer()`。

```text
requestContent
  ├─ RequestScheduler 接受 → fetchArrayBuffer 返回 Promise → tile = LOADING
  ├─ RequestScheduler 暂不接受 → Promise 为 undefined → 返回 false，未来帧重试
  ├─ 成功 → contentReadyFunction(layer, tile, arrayBuffer)
  └─ CANCELLED → tile 回到 UNLOADED
```

观察点：Network 里应看到与 `tile.contentResource.url` 一致的 `.s3mb` 请求。若没有请求，先看 Scheduler 是否真的把该 tile 放入 `_requestTiles`，再看 `fetchArrayBuffer()` 是否因节流返回 `undefined`。

当前实现对请求失败的状态呈现也要谨慎理解：取消请求会回到 `UNLOADED`；但普通失败路径中调用 `contentFailedFunction` 的代码被注释，且异步 `contentReadyFunction` 没有在这里被 `await`。因此不要只依赖 `FAILED` 状态判断解析或网络错误，还应同时查看 Promise/控制台/Network 的异常。

### 7.2 `contentReadyFunction`：下载完成不等于可绘制

源码：[S3MTile.js:231](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTile.js#L231)。

```text
ArrayBuffer
  → S3ModelParser.parseBuffer
  → await S3MContentParser.parse
  → createChildren(tile, PageLOD data)
  → tile 进入“已解析、待 GPU 资源创建”的中间状态
```

三个应连续观察的值：

- `arrayBuffer.byteLength`：证明不是空下载或错误响应。
- `content.version`、`content.groupNode.pageLods.length`、`Object.keys(content.geoPackage)`：证明 S3MB 结构被读出。
- `tile.pageLods.length`、每个 `renderEntities.length`：证明解析内容已经映射为可渲染对象。

### 7.3 `S3ModelParser.parseBuffer`：从 bytesOffset 到渲染中间对象

源码：[S3ModelParser.js:1430](../S3M_SDK/S3M_JS/S3M_module/S3MParser/S3ModelParser.js#L1430)。

```text
文件头：version / compressType / size
  → 必要时 pako.inflate
  → groupNode
  → skeleton / geoPackage
  → texturePackage
  → material
  → pickInfo
```

`groupNode` 建立 PageLOD 与 geode 引用；`geoPackage` 保存顶点、索引、实例等几何信息；`texturePackage` 保存纹理字节和压缩格式；`material` 将纹理和渲染状态关联；`pickInfo` 支持对象选择与 BatchTable。每个子 parser 都通过 `bytesOffset` 返回下一段开始位置，因此排查格式问题时应逐段记录 offset 与输出对象数量，避免只凭最终异常猜测哪段错位。

**本节小结：** S3MB 是二进制文件，下载成功只说明“拿到了字节”。只有解析结果已经形成 PageLOD 与 RenderEntity，才说明这些字节已经被理解为可渲染的场景对象。

## 8. 阶段 F：从 S3MB 内容到 RenderEntity

源码：[S3MContentParser.js:266](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MContentParser.js#L266)。

`S3MContentParser.parse` 有两项职责：

1. `parseMaterial`：把 S3MB material/texture state 转为 `MaterialPass`。DXT 默认创建 `DDSTexture`，CRN 先经 transcoder，WebP 等待异步解码；材质纹理以 `tile.fileName + textureCode` 缓存。
2. `parsePagelods` / `parseGeodes`：把 S3MB group node 中的 geode 引用和 `geoPackage` 组合，创建带 `vertexPackage`、`arrIndexPackage`、`material`、`pickInfo`、`modelMatrix`、包围球的 RenderEntity。

```text
layer.modelMatrix × geode.geoMatrix
  → 实体 world modelMatrix

geoPackage + materialTable + pickInfo
  → S3MContentFactory[layer.fileType]
  → S3MCacheFileRenderEntity（CBD）
```

理解边界：`renderEntities` 存在说明 S3MB 的几何/材质关联已成功；它还没有证明 `VertexArray`、shader 或 DrawCommand 已经存在。

## 9. 阶段 G：分帧创建 GPU 资源

### 9.1 `S3MTile.transformResource`：tile READY 的聚合条件

源码：[S3MTile.js:325](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTile.js#L325)。

一个 tile 可能包含多个 PageLOD，每个 PageLOD 又有多个 RenderEntity。只有全部相关 entity 都 `ready` 后，tile 才进入 READY。任意一个 shader/buffer 创建尚未完成都会让 scheduler 在后续帧继续把 tile 放入 `_processTiles`。

应观察：

```text
pageLod.renderEntities.length
entity.vertexBufferToCreate.length
entity.indexBufferToCreate.length
entity.shaderProgramToCreate.length
entity.ready
tile.contentState
```

这些队列由 Cesium `frameState.jobScheduler` 预算驱动。资源很多或 GPU/浏览器忙时，`transformResource` 多帧执行是正常行为；不要把“下载结束但还没 READY”误判为解析失败。

还要注意该方法的检查时机：它在遍历实体时先看到某个实体尚未 ready，就会把聚合结果标记为未完成；即使该实体在本次调用末尾刚好完成，tile 通常也要等下一次处理时重新检查所有实体后才进入 READY。这是分帧资源创建带来的正常延迟。

### 9.2 `S3MCacheFileRenderEntity.transformResource`：CBD 的资源顺序

源码：[S3MCacheFileRenderEntity.js:247](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/Factory/S3MCacheFileRenderEntity.js#L247)。

```text
createBatchTable
  → createPickIds
  → createBuffers
       ├─ S3MCreateVertexJob：typed array → VertexBuffer
       └─ S3MCreateIndexJob ：indices → IndexBuffer
  → createShaderProgram
  → createCommand
  → initLayerSetting
```

这个顺序说明：选择/高亮数据在 DrawCommand 创建前就写入 BatchTable；顶点/索引数据先上传 GPU；shader variant 由顶点属性、实例、压缩、纹理和颜色调整等条件决定；最后才能拼出一个引用完整资源的 command。

**本节小结：** GPU 不认识 JavaScript 的普通数组。`transformResource` 做的事情就是把 CPU 侧的顶点、索引和纹理，逐步变成 GPU 可访问的 buffer、shader 与 vertex array；这一步可跨多帧完成。

## 10. 阶段 H：从 RenderEntity 到真正的绘制命令

### 10.1 `createCommand`：资源完整性检查点

源码：[S3MCacheFileRenderEntity.js:171](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/Factory/S3MCacheFileRenderEntity.js#L171)。

它首先检查三类创建队列是否均为空；只要 vertex/index/shader 任何一类未完成，就返回并等待下一帧。资源齐备后它：

- 用 attributes 与 index buffer 创建 `Cesium.VertexArray`；
- 根据索引 primitive type 决定点、线或三角形；
- 根据 alpha mode、透明优化和材质排序决定 `CESIUM_3D_TILE` 或 `TRANSLUCENT` pass；
- 建立包含材质、纹理、坐标变换、颜色调整、BatchTable 的 uniform map；
- 创建 `Cesium.DrawCommand`，并将 entity 标记为 ready。

`colorCommand` 存在是 CPU/GPU 资源链条打通的核心信号。

### 10.2 `update`：每帧提交命令而非重复建资源

源码：[S3MCacheFileRenderEntity.js:259](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/Factory/S3MCacheFileRenderEntity.js#L259)。

每帧 `update` 的职责很轻：若 BatchTable 有脏属性则同步；更新 batch table；随后依据 `style3D.fillStyle` 将 `colorCommand` 和可选边线 command push 到 `frameState.commandList`。

```text
fillStyle != WireFrame → push colorCommand
fillStyle != Fill      → push regular/silhouette edge command（若存在）
```

调试时，可在调用前后记录 `frameState.commandList.length`。若 entity ready 但长度不增，检查 `fillStyle`、`colorCommand`、当前 pass、包围体/深度测试与 shader 运行时错误。

**本节小结：** `DrawCommand` 不是已经画到屏幕上的像素，而是“请 Cesium 在本帧按这些 GPU 资源绘制”的任务单。只有它进入 `frameState.commandList`，后续的 Cesium 渲染 pass 才有机会真正执行该绘制。

## 11. 阶段 I：缓存、释放与内存

源码：[S3MLayerCache.js](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerCache.js)。

Scheduler 对本帧访问的 tile 调用 `touchTile`，将其移动到 cache 最近使用端；请求/解析时 tile 被 `add` 进 cache。帧后 `postPassesUpdate` 调用 `unloadTiles`，当 `totalMemoryUsageInBytes` 超过 `maximumMemoryUsage` 或显式 trim 时，从 LRU 旧端卸载 tile。`tile.free()` 会销毁 PageLOD；PageLOD 再委托各个 RenderEntity 释放自己的渲染资源。

观察要点：当前帧 `visible` 或已进入 stack 的 tile 应被 touch；被回收后其 `contentState` 回到 UNLOADED；再次可见时应能够重新进入请求链，而不是保留悬空的 PageLOD/command 引用。

当前 SDK 的 `_maximumMemoryUsage` 初始值为 `-1`；在这一套 S3MTiles 模块中，`_totalMemoryUsageInBytes` 只看到读取/设置接口，未看到随 tile 资源创建而累加的写入点。因此这里展示的是 LRU 式回收框架，不能直接据此断言运行时显存统计精确。若业务要依赖内存阈值，先补充或验证真实的字节统计来源。

**本节小结：** Cache 的目标是“优先保留最近用过的 tile，必要时释放很久没用的 tile”。它是性能优化层，不应被当作 CBD 首次显示是否成功的前置条件；当前源码的内存计数实现还需要单独核实。

## 12. CBD 最小调试操作清单

打开 `http://127.0.0.1:5501/S3M_SDK/S3M_JS/CBD.html`，在 DevTools 中按以下顺序验证：

1. **配置**：刷新后停在 `loadConfig`，确认 `fileType === "OSGBCacheFile"`、根 tile 数量和第一个 `.s3mb` URL。
2. **根请求**：在 Network 过滤 `s3mb`；在 `requestContent` 看 `contentResource.url` 与请求一致，且 `contentState` 转为 LOADING。
3. **二进制结果**：在 `contentReadyFunction` / `parseBuffer` 后确认 group node、geometry package、texture package 非空。
4. **渲染对象**：在 `S3MContentParser.parse` 后确认 PageLOD 和 RenderEntity 数量；CBD 应选择 `S3MCacheFileRenderEntity`。
5. **GPU**：在 `transformResource` 观察三类创建队列逐步清零，最后 `renderEntity.ready === true`。
6. **命令**：在 `createCommand` 确认 `vertexArray`、`shaderProgram`、`colorCommand`；在 entity `update` 前后确认 commandList 增长。
7. **LOD**：缩放相机，观察 `pageLod.canRefine`、child state、父层是否在 child READY 前持续进入 render queue。
8. **回收**：移动相机离开数据并再返回，观察 cache 是否回收且 tile 是否可重新请求。

建议为高频方法设置条件断点，而不是每帧都暂停：

```js
// Scheduler / layer update：只在当前帧产生请求或 GPU 处理工作时停
layer._requestTiles.length > 0 || layer._processTiles.length > 0

// Tile GPU 处理：只在资源尚未全部 ready 时停
!tile.pageLods.every((pageLod) => pageLod.ready)
```

当前工作区在 `loadConfig`、`requestContent`、`S3MContentParser.parse`、`S3MCacheFileRenderEntity.createCommand` 中已有 `debugger` 语句，正好覆盖配置、请求、解析和首次命令创建四个低频关键停点。

### 12.1 建议保留的五组状态截图

截图的目的不是证明“断点停住了”，而是保存一条能够复原数据流的证据链。每张图都应包含：当前方法名（Call Stack 顶部）、关键局部变量、`frameState.frameNumber`（方法有该参数时）和对应的 Network 条目或页面画面。不要截完整的大对象；展开并截取表中的字段即可。

| 编号 | 最推荐的方法与停止位置 | 截图中应关注的状态 | 它回答的问题 |
| --- | --- | --- | --- |
| 1. 配置已建立 | `S3MTilesLayer.loadConfig`，创建根 `S3MTile` 之后 | `config.extensions["s3m:FileType"]`、`layer.fileType`、`layer._basePath`、`layer._position`、`layer.modelMatrix`、`layer._rootTiles.length`、首个 root 的 `contentResource.url` | 数据是什么类型、坐标放在哪里、第一份 S3MB 从哪里获取？ |
| 2. 可见性与 LOD | `S3MLayerScheduler.schedule` 中 `pageLod.update(frameState, layer)` 之后；建议远、近各截一次 | `frameState.frameNumber`、`tile.visible`、`tile.distanceToCamera`、`tile.visibilityPlaneMask`、`pageLod.rangeMode`、`rangeData`、`canRefine`、`childTile`、三个帧队列长度 | 这个分支为什么不画/为什么要继续细化？远近相机下决策有没有变化？ |
| 3. 下载已经被解析 | `contentReadyFunction` 中 `createChildren(tile, data)` 之后 | `arrayBuffer.byteLength`、`content.version`、`content.groupNode.pageLods.length`、`Object.keys(content.geoPackage).length`、`tile.pageLods.length`、各 PageLOD 的 `renderEntities.length` | 请求成功的字节是否真的已转成 S3M 运行时对象？ |
| 4. GPU 资源逐步就绪 | `S3MTile.transformResource` 中 `ro.transformResource(frameState, layer)` 返回后，或 `S3MCacheFileRenderEntity.createCommand` 末尾 | `vertexBufferToCreate.length`、`indexBufferToCreate.length`、`shaderProgramToCreate.length`、`vertexArray`、`shaderProgram`、`colorCommand`、`renderEntity.ready`、`tile.contentState` | 为什么数据已解析却还没显示：是 GPU job 尚未获调度，还是资源创建失败？ |
| 5. 命令已提交 | `S3MCacheFileRenderEntity.update`，分别在 push 前后截图 | `frameState.frameNumber`、`layer.style3D.fillStyle`、`colorCommand`、可选 edge command、`frameState.commandList.length` 的前后值、命令的 `pass` | 已准备好的实体有没有把真正的绘制任务交给 Cesium？ |

第 2 组是理解 LOD 最有价值的截图：保持同一个 PageLOD，只改变相机距离；当 `canRefine` 从 false 变为 true 时，再连续截 child 的 `UNLOADED → 已解析、待 GPU → READY`。这比单独截一张“模型变清晰”的页面图更能解释父子接管过程。

第 3 组中请同时保存 `tile.contentState` 的原始值和文字说明。当前源码的 `ContentState.LOADED` 枚举问题会使原始值看起来不直观；截图注释应写“已解析、待 GPU”，不要把该值误标为稳定的 `LOADED` 枚举状态。

### 12.2 父/子 Tile 对比：节点对象究竟差在哪里

CBD 中 root Tile 和 child Tile 通常都是同一个 `S3MTile` 类。它们不是“粗模型类”和“细模型类”两种对象；差别来自各自指向的 S3MB 文件、空间范围、解析出的内容以及当前运行时状态。

```text
S3MTile：一个 .s3mb 文件的运行时载体
  └─ pageLods[]：该文件内的一个或多个 LOD 分支
       ├─ renderEntities：当前层可以绘制的几何实体
       └─ childTile：需要细化时才创建的下一个 S3MTile
```

因此，`S3MPageLod` 才是“当前画父层，还是继续找子层”的决策点。一个 Tile 可以包含多个 PageLOD；一个 PageLOD 又可以有当前层实体和一个按需创建的 child Tile。不要把“Tile 已经 READY”和“这个 Tile 的所有 PageLOD 都正在画”视为同一件事。

| 对比项 | Root Tile | Child Tile | 截图应关注的字段 |
| --- | --- | --- | --- |
| 创建来源 | `loadConfig` 解析 `.scp` 后创建 | 父 `pageLod.createChildTile` 按需创建 | `tile.parent`、`pageLod.childTile` |
| 数据文件 | 来自配置的 `tiles` / `rootTiles` | 来自父 `pageLod.fileName` | `fileName`、`contentResource.url`、父 URL |
| 空间范围 | 配置给出的根包围体 | 父 PageLOD 的 `boundingVolume` | `boundingVolume`、`distanceToCamera`、`visible` |
| LOD 关系 | 承载一个或多个初始 PageLOD | 成为某个父 PageLOD 更细分支的内容 | `rangeMode`、`rangeData`、`canRefine`、`isLeafTile` |
| 内容复杂度 | 由根 S3MB 解析结果决定 | 由子 S3MB 解析结果决定，可能完全不同 | `pageLods.length`、每个 `renderEntities.length` |
| 生命周期 | 配置后通常从 `UNLOADED` 开始 | 首次细化时先创建/touch，通常下一帧才请求 | `contentState`、`requestedFrame`、`processFrame`、`touchedFrame` |

最有教学价值的截图是一组“父 Tile + 同一 PageLOD 的 child Tile”并排对照。先在远处截一次：父 PageLOD 的 `canRefine` 应为 false 或 child 尚未接管；再靠近截一次：`canRefine` 变为 true，child 依次经过创建、请求、解析、GPU 就绪；最后截 child READY 后父 PageLOD 不再进入该分支 `_renderQueue` 的状态。这样能够解释模型为何逐步变细，而不只是看到画面变化。

在 Scheduler 或 PageLOD 断点中，可用下列临时表达式整理当前 Tile；若 `pageLod.childTile` 尚未创建，`child` 字段会是 `undefined`，这正是需要记录的状态：

```js
({
  tile: {
    url: tile.contentResource?.url,
    parentUrl: tile.parent?.contentResource?.url,
    state: tile.contentState,
    visible: tile.visible,
    distance: tile.distanceToCamera,
    pageLodCount: tile.pageLods.length,
  },
  pageLod: {
    rangeMode: pageLod.rangeMode,
    rangeData: pageLod.rangeData,
    canRefine: pageLod.canRefine,
    isLeafTile: pageLod.isLeafTile,
    renderEntityCount: pageLod.renderEntities.length,
  },
  child: pageLod.childTile && {
    url: pageLod.childTile.contentResource?.url,
    state: pageLod.childTile.contentState,
    visible: pageLod.childTile.visible,
    distance: pageLod.childTile.distanceToCamera,
    pageLodCount: pageLod.childTile.pageLods.length,
  },
})
```

**本节小结：** `S3MTile` 解决“哪个 S3MB 文件及其资源现在处于什么状态”，`S3MPageLod` 解决“这个文件的当前层是否应细化”。比较节点时应优先比较 URL、包围体、PageLOD、状态和本帧队列归属，而不是比较 JavaScript 对象类型。

### 12.3 一张截图的推荐标注格式

对零 WebGL 经验的阅读者，建议在截图文件名或图片说明中使用下面的格式。这样不需要记住复杂对象结构，也能按编号重放整条链路：

```text
02-lod-near-frame-123
位置：S3MLayerScheduler.schedule / pageLod.update 之后
结论：tile 可见；pixel 条件成立；child 已创建但尚未请求；父 PageLOD 仍在 render queue
下一步：下一帧观察 child 是否进入 _requestTiles
```

如果只能保留三张截图，优先保留第 2、4、5 组：它们分别覆盖“为什么选择这块数据”“为什么还不能画”“是否真的提交绘制命令”。配置和解析可用断点观察记录补充。

### 12.4 `frameState` 中会影响 Tile 渲染的字段

`frameState` 可以理解为 Cesium 为“这一帧”传递的工作包：相机在哪里、屏幕多大、哪些渲染阶段正在执行、还有多少 GPU 创建任务可以做，以及本帧的命令清单。它每帧更新，不应被保存下来跨帧使用。

下表仅列出当前 S3MTiles 源码实际读取或写入、且会影响 CBD tile 选择、资源准备或命令提交的字段。

| 字段 | 当前源码中的作用 | 对 Tile 的直接影响 | 调试时看什么 |
| --- | --- | --- | --- |
| `frameNumber` | Scheduler 用它避免同一 tile 在一帧内重复 visibility、request、process、touch | 不改变 LOD 公式，但决定本帧队列操作是否去重 | 与 `tile.updatedVisibilityFrame`、`requestedFrame`、`processFrame`、`touchedFrame` 比较；它们应等于当前帧才表示本帧已处理 |
| `newFrame` | `prePassesUpdate` 在新帧清空 `_requestTiles`、`_processTiles`、`_renderQueue`，并 reset cache 分界 | 改变帧级工作清单的生命周期；不是清空已下载 tile | 若队列“突然为空”，先确认是否刚进入新帧，不要误判为资源丢失 |
| `camera.positionWC` | `S3MTile` 用它计算到包围体的距离；水面逻辑也用它求最近距离 | 影响可见距离、Distance/Pixel/GeometryError LOD 计算和请求优先级 | `tile.distanceToCamera`、PageLOD 包围体、相机世界坐标 |
| `camera.directionWC` | 用于 tile 中心深度和 foveated factor | 影响请求优先级；相机朝向改变时，同距 tile 的优先级可不同 | `tile.centerZDepth`、`tile.foveatedFactor`，并结合相机朝向理解 |
| `camera.positionCartographic.height` | `isLayerVisible` 与 layer 的最小/最大可见高度比较 | 高度超出范围时 `S3MTilesLayer.update` 直接返回，后续调度完全不执行 | `layer._minVisibleAltitude`、`layer._maxVisibleAltitude`、相机高度 |
| `camera.frustum._fovy` | Pixel LOD 模式计算投影尺寸 | 视场角越宽，同一包围球在屏幕上的估算尺寸越小，细化决策可能改变 | `rangeMode === Pixel` 时记录 `_fovy`、`drawingBufferHeight`、距离、半径。`_fovy` 是当前代码读取的内部字段，Cesium 版本升级时需复核 |
| `camera.frustum.sseDenominator` | GeometryError LOD 模式的误差投影公式 | 改变 `pixelSize`，进而改变 `canRefine` | `rangeMode === GeometryError` 时记录它与 `pixelSize`；CBD 是否使用该模式由数据决定 |
| `cullingVolume` | `S3MTile.visibility` 调用它做视锥裁剪 | 包围体在视锥外时 `tile.visible = false`，该分支不请求、不处理、不绘制 | `tile.visibilityPlaneMask` 与 `tile.visible`；先判可见性，再看 LOD |
| `context.drawingBufferHeight` | Pixel/GeometryError LOD 将空间大小换算为屏幕尺度 | 浏览器窗口、分辨率或设备像素比变化会改变细化门槛 | 实际绘制缓冲高度，而非仅 CSS 高度；与相机 `fovy` 一起看 |
| `context.uniformState.pixelRatio` | GeometryError LOD 用它校正像素尺度 | 高 DPI 屏幕可能改变 GeometryError 的 `pixelSize` 与细化结果 | `pixelRatio`、`drawingBufferHeight`、`pixelSize` |
| `jobScheduler` | 顶点、索引 buffer 和 shader job 必须通过它的预算才会执行 | 预算不足时 entity 会持续未 ready，tile 只能留在处理队列 | 三类 `*ToCreate` 队列长度是否跨帧不减；这通常是延迟，不一定是错误 |
| `passes.pick` | 若正在 pick pass 且 `layer._selectEnabled === false`，layer 的 `update` 直接返回 | 此次拾取渲染不参与该 layer；普通 color pass 不受这一条件本身影响 | `frameState.passes`、`layer._selectEnabled`；不要把 pick pass 的行为当作正常显示帧 |
| `multiViewportIndex` | `isLayerVisible` 用它查询 layer 在当前子视口是否可见 | 多视口中，某一个视口可单独跳过整个 layer | `layer.getVisibleInViewport(frameState.multiViewportIndex)`；单视口 CBD 通常只需确认它未被关闭 |
| `commandList` | RenderEntity 的 `update` 向其中 push DrawCommand | 它是命令提交的输出，不参与前面的可见性和 LOD 决策；若没有新增命令，GPU 就没有这份绘制任务 | 进入 entity `update` 前后比较长度，并检查新增 command 的 `pass`、`vertexArray`、`shaderProgram` |

还有两个只在水面相关逻辑中使用的扩展字段：`frameState.curDis` 与 `frameState.heightOffset`。`updateWaterPlane` 会初始化并更新它们；它们不属于 CBD 普通 OSGB CacheFile Tile 的主选择链，除非该数据集启用了水面效果，否则不必作为首要观察项。

**本节小结：** 排查“为什么没有 Tile”时，先看 `camera`、`cullingVolume` 和 layer 可见高度；排查“为什么迟迟不显示”时，看 `jobScheduler` 与资源队列；排查“为什么 ready 却没画”时，看 `passes` 和 `commandList`。这三个层次对应选择、准备、提交，顺序不要颠倒。

## 13. Cesium3DTileset 参考对比（非主线）

S3M 的上述管线在 Cesium 3D Tiles 中有相似的结构，但实现与数据语义不同：

| S3M 主线 | Cesium3DTileset 参考对象 | 对比重点 |
| --- | --- | --- |
| `S3MTilesLayer` | `Cesium3DTileset` | 都是数据集级 primitive；3D Tiles 具备更完整的 pass、style、统计、事件框架 |
| `S3MTile` + `S3MPageLod` | `Cesium3DTile` | S3M 的 LOD 边嵌在 S3MB PageLOD；3D Tiles 的节点和 `content.uri` 主要来自 tileset JSON/implicit tree |
| `pageLod.canRefine` | `Cesium3DTilesetTraversal.canTraverse` | S3M 比较每个 PageLOD range；3D Tiles 比较几何误差投影 SSE 与动态阈值 |
| `S3ModelParser` | 3D Tile Content Factory + Model 内容管线 | S3M parser 直接读取 geometry/texture/material；3D Tiles 先按 b3dm/glb/pnts 等类型分发 |
| `S3MCacheFileRenderEntity` | `Cesium3DTileContent` / Model | S3M 直接组织 VertexArray、ShaderProgram、BatchTable、DrawCommand；3D Tiles 的内容层隐藏更多渲染资源细节 |

参考源码：

- [Cesium3DTileset.js](../../cesium/packages/engine/Source/Scene/Cesium3DTileset.js)
- [Cesium3DTile.js](../../cesium/packages/engine/Source/Scene/Cesium3DTile.js)
- [Cesium3DTilesetTraversal.js](../../cesium/packages/engine/Source/Scene/Cesium3DTilesetTraversal.js)

将 3D Tiles 视为“可借鉴的通用框架”即可：它帮助理解帧前处理、遍历、请求、processing、command 提交和 LRU 缓存的分层；CBD 的分析仍应以本文的 S3M 真实对象、真实状态和真实 S3MB 数据为准。

## 14. 调试记录模板

完成一次 CBD 调试后，可按下面格式记录：

```text
环境：Cesium Build 版本 / 浏览器 / 分辨率
配置：cbd.scp 已获取；fileType=OSGBCacheFile；root tile 数=N
请求：根 S3MB URL=...；HTTP 状态=...
解析：S3MB version=...；PageLOD 数=...；geoPackage 数=...；texturePackage 数=...
GPU：RenderEntity 数=...；所有 entity.ready=是/否；失败队列=...
命令：colorCommand 数=...；render pass command 增量=...
LOD：相机位置=...；PageLOD rangeMode/rangeData=...；child 请求与接管行为=...
缓存：maximumMemoryUsage=...；回收/重加载行为=...
当前实现观察：LOADED/PARSING 状态不一致；tile.pixel priority 分量待验证；其他...
```

这份记录能将“页面看起来加载了”提升为可复现、可比较、可定位的 S3M 渲染调试结论。
