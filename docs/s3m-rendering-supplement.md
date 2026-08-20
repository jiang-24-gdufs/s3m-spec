# S3M 渲染原理补充：范围审查、证据截图与核心缺口

<!-- markdownlint-disable MD013 MD025 MD032 -->

> 本文是 [S3M 渲染原理主文档](./s3m-rendering-guide.md) 的补充说明，也用于约束它与 [S3M/3D Tiles 精简对照文档](../../cesium/docs/s3m-rendering-vs-3dtiles-architecture-summary.md) 的分工。本文只保留会影响源码理解和调试判断的核心内容，不扩展为完整 WebGL、S3MB 字段手册或 3D Tiles 规范教程。

## 1. 两份主文档的分工与质量结论

当前两份文档的分工是合理的：

| 文档 | 主要回答的问题 | 适合放置的内容 | 不宜继续扩展的内容 |
| --- | --- | --- | --- |
| `s3m-rendering-guide.md` | CBD 中 S3M 从相机决策到 S3MB 内容、Tile 状态和调度队列是怎样工作的？ | S3M 源码事实、冷启动/热运行、PageLOD、S3MB 解析、断点和状态截图 | Cesium 3D Tiles 全量规范、完整 GLSL/WebGL 教程、所有行业扩展 |
| `s3m-rendering-vs-3dtiles-architecture-summary.md` | S3M 与 `Cesium3DTileset` 在帧循环、树、LOD、Content、GPU 和断点上如何对应？ | 架构映射、概念边界、同一问题的最小对照表、不可直接等价的参数 | 再次完整展开 S3M 二进制字段和每个 Scheduler 分支 |
| 本补充文档 | 目前还缺哪些核心判断，截图证据应如何收敛？ | 范围审查、少量核心缺口、调度/解析章节的截图策略、后续补充顺序 | 新增 GPU/总结章节截图，或无边界地增加方法卡 |

主文档已经覆盖 S3M 的主链：`loadConfig → update → schedule → requestContent → parseBuffer → ContentParser → transformResource → commandList`。架构对照文档也已经覆盖 S3M/3D Tiles 的主要抽象对应。因此下一步不应再重复写一套完整流程，而应补齐“如何判断状态”和“如何用证据支撑判断”。

## 2. 只保留四个核心补充点

### 2.1 FrameState 是调度输入，不是普通的全局配置

主文档已经在 `update` 和 LOD 章节使用了 FrameState 字段；建议将以下字段作为固定的最小观察集合：

| 字段 | 影响的阶段 | 必须理解的含义 |
| --- | --- | --- |
| `frameState.newFrame` | 帧前清单 reset | 新帧会清空 `_requestTiles`、`_processTiles`、`_renderQueue`，但不会清掉已加载 Tile |
| `frameState.frameNumber` | Scheduler 去重 | 与 `requestedFrame`、`processFrame`、`touchedFrame`、`updatedVisibilityFrame` 比较，防止同帧重复工作 |
| `camera.positionWC`、`directionWC` | 可见性、距离、优先级 | 改变 Tile 距离、中心深度、foveated factor 和请求排序 |
| `camera.positionCartographic.height` | Layer 早退 | 超出 Layer 可见高度时，`S3MTilesLayer.update` 不会进入 Scheduler |
| `camera.frustum._fovy`、`sseDenominator` | PageLOD LOD | 分别参与 Pixel 与 GeometryError 计算；`_fovy` 是当前实现使用的内部字段，升级 Cesium 时需复核 |
| `cullingVolume` | Tile 可见性 | 包围体在视锥外时，Tile 分支不请求、不处理、不提交 |
| `context.drawingBufferHeight`、`uniformState.pixelRatio` | 屏幕空间 LOD | 将包围体或几何误差换算到屏幕尺度 |
| `jobScheduler` | GPU 处理 | 顶点、索引和 shader 创建可能因预算跨帧延迟 |
| `passes.pick`、`multiViewportIndex` | Layer 早退/视口 | Pick pass 禁用选择或当前子视口不可见时，Layer 可能完全跳过 |
| `commandList` | 命令提交结果 | 它是最终输出，不参与前面的 LOD 选择；ready 实体仍必须被选中并 push 才可能绘制 |

这些字段足以解释绝大多数“没有请求、没有细化、没有 ready、没有绘制”的问题。更细的渲染状态、阴影、BRDF、水面等字段暂不纳入主线。

### 2.2 状态名称与生命周期必须分成“源码事实”和“概念阶段”

当前 S3M SDK 的枚举和使用存在不一致：`ContentState.js` 有 `PARSING`，但 `S3MTile`/Scheduler 使用 `ContentState.LOADED`。后者在当前枚举中不存在，读到的是 `undefined`。因此文档和截图应采用下面的双层写法：

```text
概念阶段：已解析、待 GPU
源码表现：contentReadyFunction 写入 ContentState.LOADED（当前为 undefined）
```

调试结论不应只依赖 `contentState`，而应组合观察：

```text
网络：.s3mb 是否返回
解析：groupNode / geoPackage / texturePackage 是否存在
装配：tile.pageLods / renderEntities 是否存在
GPU：vertex/index/shader 创建队列与 entity.ready
提交：colorCommand 与 frameState.commandList.length
```

同样，普通请求失败路径中的失败回调处理较弱，`parseBuffer` 的同步异常也不一定稳定映射到 `FAILED`。截图和记录应保留“最后一个成功阶段”，而不是只写一个失败状态。

### 2.3 `S3MTile` 与 `S3MPageLod` 的关系是两层树，不要混成一个节点

核心模型应固定为：

```text
S3MTile = 一个 .s3mb 文件的运行时状态
  └─ pageLods[] = 该文件内的 LOD 分支
       ├─ renderEntities = 当前分支的可绘制对象
       └─ childTile = PageLOD 细化后惰性创建的下一份 .s3mb
```

这也是 S3M 与 3D Tiles 的重要差别之一：3D Tiles 通常在顶层 Tile 节点上表达 `geometricError`、`refine` 和 children；S3M 将相当一部分细化入口放进 S3MB 的 `groupNode.pageLods`。对比时只比较 `S3MTile` 和 `Cesium3DTile` 会丢掉 PageLOD 这一层，导致错误地认为“一个 S3M Tile 只有一个 LOD 决策”。

### 2.4 请求优先级只决定候选顺序，不决定是否细化

`pageLod.canRefine` 决定是否需要更细数据；`tile.priority` 只在 `_requestTiles` 已经收集完成后决定请求先后。当前源码还存在两个应保留在审阅记录中的实现观察：

- `S3MPageLod.update` 中的 Pixel 值是局部变量，当前没有发现对 `tile.pixel` 的赋值；优先级 pixel 分量可能是 `NaN`。
- `_minimumPriority` / `_maximumPriority` 在 Layer 构造时初始化，当前调度模块没有发现每帧重置，因此归一化范围可能跨帧累积。

这两点影响请求顺序的可信度，但不应被误判为 Pixel LOD 的 `canRefine` 公式错误。对比 3D Tiles 时也不要把 S3M priority 与 3D Tiles traversal 的 SSE/priority 当成同一算法。

## 3. 截图和视频资源的审查结果

### 3.1 已有资源应承担的证据角色

| 资源 | 放入主文档的位置 | 证据角色 |
| --- | --- | --- |
| `load-config_1.png` | 配置阶段 | `config`、`fileType`、位置和根配置已读入 |
| `load-config_2.png` | 配置阶段 | `S3MTile` 创建、root URL、包围体和初始状态 |
| `schedule_1.png` | 冷启动调度 | root `UNLOADED` 进入请求分支 |
| `schedule_2.png` | 热运行/细化调度 | PageLOD `rangeMode`、`rangeData`、`canRefine` 和 child 关系 |
| `schedule_3_frame_start.png` / `schedule_3_frame_end.png` | 冷热运行对照 | 同一更新中工作清单从空到 `_renderQueue` 有实体 |
| `update.png` | Layer 总控 | `S3MTilesLayer.update` 四步调用顺序 |
| `model-invisible.png` / `model-invisible.mp4` | 可见性排查 | “画面不可见”是症状，不能代替 Tile 状态证据；图片和视频用于关联复现时刻 |

主文档现在只在配置、更新、Scheduler、可见性、请求、二进制解析和内容装配等 S3M 核心部分保留截图或截图占位符。“GPU 资源与绘制命令（简要衔接）”以及“从调度到绘制：整体因果链与排查”不再安排截图占位符，避免读者把通用渲染细节当成 S3M 主线内容。

### 3.2 后续截图只补调度与解析章节的五类证据

如果继续截图，建议只补以下五类；补齐后停止扩展：

1. `requestContent` 与 Network 的 `.s3mb` URL/Request 状态对应。
2. `S3ModelParser.parseBuffer` 返回前的版本、offset、group/geo/texture 数量。
3. `S3MContentParser.parse` 返回后的 PageLOD 描述和 RenderEntity 数量。
4. `updateVisibility` 的包围体、距离、视锥 mask 与 `visible`。
5. 父 PageLOD、child `LOADING/处理中`、child READY 的三阶段接管。

每张图只需要三句配文：断点位置、关键字段、由字段得到的下一步结论。GPU 资源、DrawCommand、Cache 以及整体排查路线保留文字说明即可，不再制作截图占位符。

## 4. “从调度到绘制”章节的处理建议

主文档“从调度到绘制：整体因果链与排查”章节的作用是把前面的源码事实重新串成一条因果链，内容本身仍然有价值，但它不应继续承载截图方案、方法卡或新的源码细节。当前建议是：

- 主文档保留该章节的简短因果链和排查路线，作为阅读收束。
- 具体的跨文档研究策略、参数比较方法和未来扩展清单放在本补充文档或架构对照文档中。
- 若后续主文档继续增长，再将该章节整体拆成独立的“调试索引”，而不是继续向主线追加章节。

这样可以保持主文档的阅读路径：先理解 S3M 的专有机制，再用架构文档做 Cesium 3D Tiles 对照，最后用本补充文档查缺口和组织调试证据。

## 5. 当前范围内的最终补充结论

两份主文档已经足以支持以下三个目标：

- 从 CBD 示例理解 S3M 的配置、Tile/PageLOD 调度、S3MB 解析和 RenderEntity 装配。
- 解释 S3M 与 Cesium `Cesium3DTileset` 在树结构、LOD、内容工厂、资源处理和命令提交上的差异。
- 使用少量关键断点和状态截图定位“不可见、未请求、未解析、未 ready、未提交”的主要问题。

当前不建议继续扩展的主题包括完整 WebGL/GLSL 教程、S3MB 每个字段的规范化字典、所有材质/行业扩展、3D Tiles 全部内容类型和性能基准测试。它们会改变文档目标，而不会显著提高对 CBD 核心渲染链的理解。
