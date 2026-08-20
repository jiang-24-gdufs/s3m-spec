1. 补充这个核心方法的更多信息:
```
S3MTilesLayer.prototype.update = function(frameState) {
    if(!this.ready || !isLayerVisible(this, frameState) || (frameState.passes.pick && !this._selectEnabled)) {
        return ;
    }

    if(!CRNTranscoder.wasmReady) {
        CRNTranscoder.init();
        return ;
    }

    this._schuduler.schedule(this, frameState);
    requestTiles(this);
    processTiles(this, frameState);
    updateTiles(this, frameState);

    if(this._style3D._dirty) {
        updateMatModel(this);
        this._style3D._dirty = false;
    }
    this._frameState = frameState;
};

```
尤其是4个核心的关键步骤;

2. 补充调度器源码S3M_SDK\S3M_JS\S3M_module\S3MTiles\S3MLayerScheduler.js的更多细节
3. 缺失的核心的源码细节应可能补充(包括总结性的和关键的必须要的细节), 补充的内容要有深度, 说明核心部分代码的作用以及为什么要这么做