# S3M PageLOD：从一个数据包到渐进细化的工作机制

<!-- markdownlint-disable MD013 -->

> 本文以 `S3M_SDK/S3M_JS/CBD.html` 及其当前 JavaScript 源码为准，面向希望理解 PageLOD、但不要求具有 WebGL 经验的开发者。有关完整的配置、解析、GPU 资源与命令提交流程，请先读 [CBD S3M 渲染流程导读](./s3m-rendering-guide.md)。

## 1. 一句话理解

**PageLOD 是一个“当前可画的模型块 + 进入更细 S3MB 文件的条件和入口”。**

相机远时，渲染当前 PageLOD 的几何；相机足够近且子文件已经可画时，调度器改为遍历子文件中的 PageLOD。子文件下载或准备 GPU 资源期间，父 PageLOD 会继续显示，因此正常的细化过程不应出现由加载本身造成的空洞。

可以把它想成地图应用中的一张概览图：概览图本身能先显示；当你放大到一定程度，应用才去取更详细的图块；详细图块准备好以后才替换概览图。

```text
一个 S3MB 文件（运行时为 S3MTile）
  ├─ PageLOD A：当前几何 A + 细化条件 A + childA.s3mb
  └─ PageLOD B：当前几何 B + 细化条件 B + childB.s3mb

相机 / 屏幕尺寸
  └─ scheduler 对每个 PageLOD 独立判断
       ├─ 不需细化，或它是叶子 → 绘制当前 renderEntities
       └─ 需要细化 → 请求并准备 childTile
                            └─ child READY 后，遍历 child 内的 PageLOD
```

**本节小结：** PageLOD 的粒度比 Tile 更细。一个 S3MB（一个 Tile）可以有多个 PageLOD 分支，每个分支可以在不同条件下独立继续细化。

## 2. 先区分格式对象、解析对象与运行时对象

这三个名字容易混淆，但它们处在不同阶段：

| 阶段 | 名称 | 作用 | 在本仓库中的来源 |
| --- | --- | --- | --- |
| S3MB 格式规范 | `LODPackage` | 文件中描述 LOD 阈值、包围体、子文件路径和 Patch 的记录 | [S3MB.md](../Specification/S3MB/S3MB.md#细节层次数据包对象) |
| 二进制解析结果 | `groupNode.pageLods[]` 中的普通对象 | 将二进制字段读成 `rangeList`、`rangeMode`、`boundingSphere`、`childTile` 和 `geodes` | [S3ModelParser.js](../S3M_SDK/S3M_JS/S3M_module/S3MParser/S3ModelParser.js#L182) |
| 渲染运行时 | `S3MPageLod` | 保存当前分支的渲染实体、是否细化和惰性创建的子 Tile | [S3MPageLod.js](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MPageLod.js#L4) |

SDK 读取时的对应关系为：

```text
S3MB LODPackage
  ├─ rangeValue       → parser: rangeList      → runtime: rangeData
  ├─ rangeMode        → parser: rangeMode      → runtime: rangeMode
  ├─ bounding sphere / box
  │                    → runtime: boundingVolume（已乘上 layer.modelMatrix）
  ├─ strChildTile     → parser: childTile      → runtime: fileName / childTile
  └─ patches / geodes → S3MContentParser       → runtime: renderEntities
```

`S3MContentParser.parsePagelods()` 根据 `childTile === ''` 标记 `isLeafTile`；随后 `S3MTile.createChildren()` 创建 `S3MPageLod`，把相对路径与父 Tile 的 `baseUri` 拼成 `fileName`，并把解析出的 `renderEntities` 绑定到该 PageLOD。

因此，PageLOD 不是一个 `.s3mb` 文件：**它是父 S3MB 内的一条分支记录；只有真正需要细化时，才由这条记录惰性创建一个指向 child `.s3mb` 的 `S3MTile`。**

## 3. 一个 PageLOD 运行时保存什么

`S3MPageLod` 的构造函数只保存少量状态：

| 字段 | 含义 | 它不表示什么 |
| --- | --- | --- |
| `renderEntities` | 当前层可以提交绘制命令的几何实体数组 | 子文件内容；一个 entity 也不等于一个 Tile |
| `rangeMode` / `rangeData` | 是否该请求更细层级的计算方式与阈值 | 渲染实体的质量分数 |
| `boundingVolume` | 用于距离、屏幕投影大小计算的范围 | 对 child 可见性的直接判定；可见性由 child Tile 自己计算 |
| `fileName` | 子 S3MB 的最终相对/派生路径 | 当前 PageLOD 的文件名 |
| `childTile` | 需要细化后才创建的运行时子节点 | 已经下载完成的证明 |
| `canRefine` | 本帧 LOD 公式的计算结果 | 子层已经 ready 的证明 |
| `isLeafTile` | `childTile` 路径为空，不能再细化 | `renderEntities` 必然为空 |
| `ready` | 当前 PageLOD 的所有实体是否完成 GPU 资源创建 | PageLOD 是否被本帧选中 |

`renderEntities` 中才有顶点缓冲、纹理、shader 和 `DrawCommand` 等图形资源。PageLOD 只负责决定哪一批实体在当前层被 scheduler 选中；它本身不发网络请求，也不直接调用 WebGL。

## 4. 如何判定“需要细化”

每帧 `S3MLayerScheduler.schedule()` 对非叶子 PageLOD 调用 `pageLod.update(frameState, layer)`。`update` 只计算 `canRefine`，不创建资源。

### 4.1 三种 `rangeMode`

| 模式 | 代码枚举值 | 当前源码计算 | 直观含义 |
| --- | ---: | --- | --- |
| Distance | `0` | `distanceToCamera × lodRangeScale < rangeData` | 相机足够近才细化 |
| Pixel | `1` | `pixel > rangeData × lodRangeScale` | 当前包围球在屏幕上看起来足够大才细化 |
| GeometryError | `2` | `pixelSize > 16 × lodRangeScale` | 估算的屏幕误差超过固定阈值才细化 |

其中 Pixel 模式的近似屏幕半径为：

```text
pixel = drawingBufferHeight / (2 × tan(fovy / 2))
        × boundingVolume.radius / distanceToCamera
```

它不是逐像素计算模型覆盖面积，而是通过包围球半径、视场角和相机距离估算“这个分支在屏幕上有多大”。距离变近、窗口渲染缓冲变高、包围球变大，都会使该值变大，因而更倾向细化。

`layer.lodRangeScale` 是三种模式共用的调节倍率，默认值为 `1.0`：

- 调大：阈值更难超过，通常更晚细化、请求与 GPU 压力更小。
- 调小：更早细化，通常画面更细，但网络、解析和显存压力更高。

GeometryError 分支也会先计算 `pixelSize`，但当前代码最终与固定常量 `16` 比较，而不是与 `rangeData` 比较；`rangeData` 只作为 `geometricError` 参与 `pixelSize` 计算。这是此 SDK 版本的实现细节，不应把 `16` 视为 S3M 格式规范的固定要求。

**本节小结：** `canRefine === true` 的意思只是“值得尝试更细”，不是“立刻切换”。真正的切换还取决于 child Tile 是否创建、可见以及完成资源准备。

## 5. 从父层到子层：真实调度时序

下表对应 [S3MLayerScheduler.js](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerScheduler.js#L95) 的 PageLOD 遍历逻辑。

| PageLOD / childTile 状态 | scheduler 本帧动作 | 父 PageLOD 是否加入选择集合 |
| --- | --- | --- |
| `isLeafTile === true` | 直接选中当前 PageLOD | 是 |
| `canRefine === false` | 直接选中当前 PageLOD | 是 |
| `canRefine === true` 且尚无 `childTile` | `createChildTile()`，并 touch child | 是 |
| child 为 `UNLOADED` | 放入 `_requestTiles`，稍后尝试网络请求 | 是 |
| child 正在 `LOADING` | 不会重复请求 | 是 |
| child 已解析、待 GPU | 放入 `_processTiles` | 是 |
| child 为 `READY` | 压入 DFS stack，继续判断 child 的 PageLOD | 否，改由 child 分支接管 |
| child 不可见 | 跳过该 child 分支 | 否；这是当前实现，需检查 child 包围体/可见距离 |

这里的“父层继续显示”不是额外的淡入淡出逻辑，而是 scheduler 在 child 尚未 `READY` 时仍把父 PageLOD 放入 `selectPageLods`。遍历结束后，scheduler 将每个被选中 PageLOD 的 `renderEntities` 拼入 `layer._renderQueue`；`S3MTilesLayer.updateTiles()` 再调用各 entity 的 `update()` 提交 DrawCommand。

完整时序通常如下：

```text
帧 N：父 Tile READY，PageLOD 的 canRefine=true
  → 首次 createChildTile
  → 父 PageLOD 仍进入 _renderQueue

帧 N+1：child UNLOADED
  → child 加入 _requestTiles，requestContent() 发起 child.s3mb 请求
  → 父 PageLOD 仍进入 _renderQueue

后续帧：child 已解析但 GPU 资源尚未全部完成
  → child 加入 _processTiles，transformResource() 继续推进
  → 父 PageLOD 仍进入 _renderQueue

child READY 的帧：
  → scheduler 深入 child，而不是选择该父 PageLOD
  → child 内 PageLOD 的 renderEntities 进入 _renderQueue
```

首次发现需要细化的那一帧仅创建 child，并不会在同一分支中调用 `loadTile()`；通常下一帧才把这个新 child 加入请求列表。这是当前 scheduler 的两帧时序，不能仅因为第一帧没有 Network 请求就判断为请求失败。

## 6. PageLOD 与 Tile 状态机的边界

`S3MPageLod` 没有自己的网络状态机，状态属于 `childTile.contentState`。可以按职责理解为：

```text
PageLOD
  ├─ 问：现在是否值得细化？          → canRefine
  ├─ 答：子文件在哪里？                → fileName
  └─ 持有：当前层应该画什么？          → renderEntities

S3MTile
  ├─ 问：子文件是否可见、是否已请求？  → visible / contentState
  ├─ 做：请求、解析、创建 GPU 资源      → requestContent / transformResource
  └─ 产出：它自己的 PageLOD 数组        → pageLods
```

当前实现有一个调试时必须知道的状态枚举问题：`ContentState.js` 声明的是 `UNLOADED`、`LOADING`、`PARSING`、`READY` 和 `FAILED`，但 `contentReadyFunction()` 和 scheduler 使用 `ContentState.LOADED`。这个成员并未定义；JavaScript 读取它会得到 `undefined`，赋值和比较会在当前代码中“碰巧”对应上。因此文档中的“已解析、待 GPU”是流程概念，**不要把 `LOADED` 当作可依赖的有效枚举值或跨版本契约。**

## 7. 如何调试 PageLOD

推荐把断点放在以下四处，而不是直接从 shader 开始：

| 断点 | 先看什么 | 能回答的问题 |
| --- | --- | --- |
| [S3ModelParser.parsePageLOD](../S3M_SDK/S3M_JS/S3M_module/S3MParser/S3ModelParser.js#L182) | `rangeList`、`rangeMode`、`childTile`、`geodeCount` | 文件是否真的声明了正确的 LOD 分支？ |
| [S3MContentParser.parsePagelods](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MContentParser.js#L231) | `isLeafTile`、`boundingVolume`、`renderEntities.length` | 格式记录是否被正确转换为可渲染的 PageLOD？ |
| [S3MPageLod.update](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MPageLod.js#L16) | `rangeMode`、`rangeData`、`distanceToCamera`、`boundingVolume.radius`、`canRefine` | 为什么此时要或不要细化？ |
| [S3MLayerScheduler.schedule](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerScheduler.js#L107) | `childTile`、`childTile.visible`、`contentState`、`_requestTiles`、`_processTiles`、`_renderQueue` | 子层为何没有请求、没有接管，或父层为何仍在画？ |

调试时可在 `S3MPageLod.update` 的末尾临时使用条件断点，例如只在 `this.canRefine` 为真时停下。高频 `schedule` 断点会每帧命中，适合只停一次观察调用栈，再移除。

排查现象时，按下面顺序缩小范围：

1. `canRefine` 为假：检查 `rangeMode`、`rangeData`、相机距离、窗口大小和 `lodRangeScale`；问题在阈值判断前。
2. `canRefine` 为真但 `childTile` 为空：检查 scheduler 是否真的遍历到该 PageLOD；正常情况下这一帧只会创建 child。
3. child 存在但没有请求：先确认它下一帧仍可见且为 `UNLOADED`，再看 `_requestTiles` 和 `fetchArrayBuffer()` 是否被 Cesium RequestScheduler 节流。
4. child 已下载却未接管：检查“已解析、待 GPU”阶段的 `renderEntity.ready`，并继续到 `S3MTile.transformResource()`。
5. child READY 但画面缺一块：当前 scheduler 在 `childTile.visible === false` 时不会回退选择父 PageLOD；优先检查 child 的包围体变换、视锥剔除和 `visibleDistanceMin/Max`。

## 8. 当前源码的两个实现注意点

1. Pixel 模式中计算出的 `pixel` 是 `S3MPageLod.update()` 的局部变量；而 Tile 请求优先级计算读取 `tile.pixel`。当前 S3MTiles 模块没有给 `tile.pixel` 赋值的路径，因此 Pixel LOD 的“是否细化”计算与“多个请求谁优先”的排序应分开验证，后者可能得到 `NaN` 分量。
2. `S3MPageLod.destroy()` 会销毁该分支的每个 `renderEntity`，并清空 `childTile` 引用；当父 Tile 因缓存回收调用 `free()` 时，整组 PageLOD 和它们持有的 GPU 资源都会被释放。再次可见时需要重新走请求、解析与资源创建链路。

## 9. 与总览文档的阅读关系

本页只解决“PageLOD 如何决定父子层切换”。若问题属于其他环节，请回到总览：

- 根 S3MB 根本没有请求：查看 [配置与 Scheduler](./s3m-rendering-guide.md#阶段-bc每帧驱动与-scheduler-的真正职责)。
- child 请求返回异常或解析失败：查看 [请求与 S3MB 二进制解析](./s3m-rendering-guide.md#阶段-de请求与-s3mb-二进制解析)。
- child 已解析但不能画：查看 [GPU 资源创建](./s3m-rendering-guide.md#阶段-fghgpu-资源创建与命令提交)。

最重要的结论是：**PageLOD 负责“要不要继续向下找细节”和“父层能画什么”；Tile 负责“子文件能不能拿到并准备好”。只有两者都满足，细节层才会替换父层。**
