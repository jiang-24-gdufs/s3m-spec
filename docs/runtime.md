# Runtime 调试过程中的变量


## S3MTilesLayer.prototype.loadConfig
fetchJson返回的S3MB config:
```
{
    "asset": "SuperMap",
    "crs": "epsg:0",
    "dataType": "BIM",
    "extensions": {
        "attachFiles": [],
        "hasSpatialIndex": "TRUE",
        "levels": [],
        "pointCloudLayers": [],
        "processType": "Normal",
        "renderMode": "Batch",
        "s3m:FileType": "OSGBCacheFile",
        "s3m:TextureSharing": "FALSE",
        "s3m:TileSplitType": "GLOBAL",
        "s3m:TransparencyOptimization": "TRUE",
        "s3m:VertexWeightMode": "DatasetField",
        "scales": [
            {
                "caption": "4485",
                "tilewidth": "303.84",
                "value": "0.0002229272308896519"
            }
        ],
        "vol": []
    },
    "geoBounds": {
        "bottom": 39.90288464646415,
        "left": 116.4444634480989,
        "right": 116.4717575064941,
        "top": 39.9217123559968
    },
    "heightRange": {
        "max": 335.4868469248145,
        "min": 3.812862395528483
    },
    "lodType": "Replace",
    "position": {
        "units": "Degree",
        "x": 116.4581104772965,
        "y": 39.91229850123048,
        "z": 0
    },
    "pyramidSplitType": "QuadTree",
    "tiles": [
        {
            "boundingbox": {
                "max": {
                    "x": 184.1859636656495,
                    "y": 355.6962626403032,
                    "z": 310.4428908230186
                },
                "min": {
                    "x": -264.5320684642847,
                    "y": -93.021769489631,
                    "z": -138.2751413069156
                }
            },
            "url": "./Tile_-14624_42667_0000/Tile_-14624_42667_0000.s3mb"
        }
    ],
    "version": 1,
    "wDescript": {
        "category": "",
        "range": {
            "max": 335.4868469248145,
            "min": 3.812862395528483
        }
    }
}
```

## S3MTilesLayer.prototype.update
S3MTilesLayer执行更新时这一帧的全局状态的属性名称:
```
[
    "context",
    "commandList",
    "shadowMaps",
    "brdfLutGenerator",
    "environmentMap",
    "sphericalHarmonicCoefficients",
    "specularEnvironmentMaps",
    "specularEnvironmentMapsMaximumLOD",
    "mode",
    "morphTime",
    "frameNumber",
    "newFrame",
    "time",
    "jobScheduler",
    "mapProjection",
    "camera",
    "cameraUnderground",
    "globeTranslucencyState",
    "cullingVolume",
    "occluder",
    "maximumScreenSpaceError",
    "pixelRatio",
    "passes",
    "creditDisplay",
    "afterRender",
    "scene3DOnly",
    "fog",
    "atmosphere",
    "verticalExaggeration",
    "verticalExaggerationRelativeHeight",
    "shadowState",
    "splitPosition",
    "frustumSplits",
    "backgroundColor",
    "light",
    "minimumDisableDepthTestDistance",
    "invertClassification",
    "invertClassificationColor",
    "useLogDepth",
    "tilesetPassState",
    "minimumTerrainHeight",
    "pickingMetadata",
    "pickedMetadataInfo"
]
```