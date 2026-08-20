# S3M 渲染原理：从相机决策到模型原材料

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
 ├── contentState                    ← UNLOADED → LOADING → (LOADED) → READY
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

## 5. 每帧驱动：Scheduler 的三阶段流水线

源码：[S3MTilesLayer.update](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MTilesLayer.js#L937)

Cesium 每帧调用 `S3MTilesLayer.update(frameState)`，它依次执行：

```text
update(frameState)
 ├── scheduler.schedule(layer, frameState)  ← 决策：谁该下载/处理/绘制
 ├── requestTiles(layer)                    ← 执行：发网络请求
 ├── processTiles(layer, frameState)        ← 执行：推进 GPU 资源创建
 └── updateTiles(layer, frameState)         ← 执行：提交 DrawCommand
```

在此之前，`prePassesUpdate` 会在新帧清空三个工作清单：

```js
// S3MTilesLayer.js:856
if (frameState.newFrame) {
    this._requestTiles.length = 0;
    this._processTiles.length = 0;
    this._renderQueue.length = 0;
}
```

**核心设计原则：** 这三个数组是**本帧工作清单**，不是永久状态。每帧都是一次全新的决策，Tile 本身的 `contentState` 和 GPU 资源才是跨帧的持久状态。

## 6. Scheduler：LOD 调度的完整算法

源码：[S3MLayerScheduler.js:62](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerScheduler.js#L62)

这是 S3M 调度的核心。完整算法分两个阶段：

### 6.1 阶段一：处理根节点

```text
对每个 rootTile：
 ├── updateVisibility：计算可见性和距离
 ├── visible === false → 跳过（整棵子树不参与本帧）
 ├── contentState === UNLOADED → 放入 _requestTiles（需要下载）
 ├── contentState === LOADED → 放入 _processTiles（需要创建 GPU 资源）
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

### 6.2 阶段二：深度优先遍历 PageLOD

当一个 Tile 进入 READY 状态后，Scheduler 遍历它的所有 PageLOD，对每个分支做独立决策：

```text
while (stack 非空) {
    tile = stack.pop()
    对 tile 的每个 PageLOD：
     ├── 叶子节点 → 选中当前 PageLOD
     ├── canRefine === false → 选中当前 PageLOD（精度够了）
     ├── canRefine === true，child 未创建 → 创建 child，选中当前 PageLOD
     ├── child 不可见 → 跳过
     ├── child UNLOADED → 请求 child，选中当前 PageLOD
     ├── child LOADED → 处理 child，选中当前 PageLOD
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

**关键洞察：** 父 PageLOD 会一直被选中并绘制，直到 child 完全 READY。这保证了细化过程中画面不会出现空洞——这是 S3M 调度最重要的用户体验保证。

### 6.3 最终输出：selectPageLods → _renderQueue

```js
// S3MLayerScheduler.js:145-148
for (let i = 0, j = selectPagelods.length; i < j; i++) {
    const pageLod = selectPagelods[i];
    layer._renderQueue = layer._renderQueue.concat(pageLod.renderEntities);
}
```

所有被选中的 PageLOD 的 `renderEntities` 汇聚为本帧的绘制队列。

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

帧 M+1：child 已解析 (LOADED)
      └── 行为：processTile(child) → 创建 GPU 资源
      └── 父 PageLOD 继续绘制

帧 M+K：child READY
      └── 行为：stack.push(child) → 遍历 child 的 PageLOD
      └── 父 PageLOD 不再进入 selectPageLods
      └── ★ 视觉上：child 的几何替换父层
```

**两个关键点：**
1. 首次 `createChildTile()` 时不发网络请求——通常下一帧才加入 `_requestTiles`。
2. 在 child READY 之前，父层**始终被选中并绘制**——这保证了连续的视觉体验。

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
  → tile.contentState = LOADED
```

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

当 Tile 处于 `LOADED` 状态，Scheduler 将其放入 `_processTiles`。`processTiles` 调用 `tile.transformResource()`，它遍历所有 RenderEntity，逐步创建 GPU 资源：

```text
transformResource 执行顺序：
  createBatchTable    → 选择/高亮数据
  createPickIds       → 拾取 ID
  createBuffers       → 顶点/索引 → GPU VertexBuffer/IndexBuffer
  createShaderProgram → 着色器编译
  createCommand       → 组装 DrawCommand
```

GPU 资源创建通过 `frameState.jobScheduler` 预算分帧执行。所有 entity 都 ready 后，`tile.contentState` 才进入 `READY`。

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

## 17. 缓存与回收（概要）

源码：[S3MLayerCache.js](../S3M_SDK/S3M_JS/S3M_module/S3MTiles/S3MLayerCache.js)

- 每帧 Scheduler 对访问的 Tile 调用 `touchTile`，标记为近期使用。
- `postPassesUpdate` 阶段调用 `unloadTiles`，按 LRU 策略回收不活跃的 Tile。
- `tile.free()` 销毁 PageLOD 和 RenderEntity 的 GPU 资源。
- 再次可见时重新走请求→解析→资源创建链路。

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
