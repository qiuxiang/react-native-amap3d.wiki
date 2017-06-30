## MapView
#### mapType: enum  地图类型

- standard: 标准地图
- satellite: 卫星地图
- navigation: 导航地图
- night: 夜间地图
- bus: 公交地图
#### locationEnabled: bool  是否启用定位
#### showsIndoorMap: bool  是否显示室内地图
#### showsIndoorSwitch: bool  是否显示室内地图楼层切换控件
#### showsBuildings: bool  是否显示3D建筑
#### showsLabels: bool  是否显示文本标签
#### showsCompass: bool  是否显示指南针
#### showsZoomControls: bool  是否显示放大缩小按钮
#### showsScale: bool  是否显示比例尺
#### showsLocationButton: bool  是否显示定位按钮
#### showsTraffic: bool  是否显示路况
#### maxZoomLevel: number  最大缩放级别
#### minZoomLevel: number  最小缩放级别
#### zoomLevel: number  当前缩放级别，取值范围 [3, 20]
#### coordinate: LatLng  中心坐标
#### tilt: number  倾斜角度，取值范围 [0, 60]
#### zoomEnabled: bool  是否启用缩放手势，用于放大缩小
#### scrollEnabled: bool  是否启用滑动手势，用于平移
#### rotateEnabled: bool  是否启用旋转手势，用于调整方向
#### tiltEnabled: bool  是否启用倾斜手势，用于改变视角
#### onPress: func  点击事件
#### onLongPress: func  长按事件
#### onLocation: func  定位事件
#### onAnimateFinish: func  动画完成事件
#### onAnimateCancel: func  动画取消事件

## Marker
#### coordinate: LatLng `required` 坐标
#### title: string  标题
#### description: string  描述
#### icon: union  自定义图标

可以是回调函数返回的自定义 View，需要注意的是，
Root View 必须是 Overlay，且需设置 style width。

内置的颜色有限，如需真正的自定义颜色，
建议使用自定义 View 引用 Image，如此，
任何颜色都可以通过 tintColor 进行设置。
#### opacity: number  透明度 [0, 1]
#### draggable: bool  是否可拖拽
#### flat: bool  是否平贴地图
#### zIndex: number  层级
#### active: bool  是否选中，选中时将显示信息窗体，一个地图只能有一个正在选中的 marker
#### infoWindowEnabled: bool  是否启用信息窗体，该属性只能开始时设置一次
#### onPress: func  点击事件
#### onDragStart: func  拖放开始事件
#### onDrag: func  拖放进行事件，类似于 mousemove，在结束之前会不断调用
#### onDragEnd: func  拖放结束事件，最终坐标将传入参数
#### onInfoWindowPress: func  信息窗体点击事件

## Polyline
#### coordinates: arrayOf(LatLng) `required` 
#### width: number  
#### color: string  
#### zIndex: number  
#### opacity: number  
#### colors: union  多段颜色
#### gradient: bool  是否使用颜色渐变
#### geodesic: bool  是否绘制大地线
#### dashed: bool  是否绘制虚线
#### onPress: func  点击事件

## Polygon
#### coordinates: arrayOf(LatLng) `required` 
#### strokeWidth: number  
#### strokeColor: string  
#### fillColor: string  
#### zIndex: number  

## Circle
#### coordinate: LatLng `required` 圆点
#### radius: number `required` 半径（米）
#### strokeWidth: number  
#### strokeColor: string  
#### fillColor: string  
#### zIndex: number  
