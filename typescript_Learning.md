# the hooks for ts:
   loadMap(call = () => { }, plugins = []) {
        this.mapConfig = this.commonService.getInitConfig();
        if (this.mapConfig) {
            if (this.mapConfig.mapMark == MapTypeData.GOOGLE) {
                this.mapService = this.googleMapService;
                this.mapService.loadMap(() => {
                    call();
                })
            } else if (this.mapConfig.mapMark == MapTypeData.GAODE) {
                this.mapService = this.gaodeMapService;
                this.mapService.loadMap(call, plugins)
            }
        }
    }
回调函数：
让地图先加载，根据地图类型再次回调本函数，加载正确的地图数据

