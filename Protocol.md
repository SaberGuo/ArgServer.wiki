# 数据传输格式(刘庆庆，袁佳策)
基于json格式进行数据的上传、更新、下载和删除。上传：post, 更新： put, 删除: del， 下载： get
## Plot(样地)
```
{
    "plot_id": "xxx",//样地编号
    "type": "xxx",//样地类型grass草地 bush灌丛 forest森林
    "data": {
        "administrative_region": "xxx",//行政区域
        "aspect": "xxx",//坡向
        "slope": "xxx",//坡度
        "slope_position": "xxx",//坡位
        "landform": "xxx",//地貌
        "soil_characteristic": "xxx",//土壤特征
        "human_activity": "xxx",//人类活动

    },//数据
    "lat": "xxx",//纬度
    "lng": "xxx",//经度
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
## Quadrat(样方)
### Herb quadrat(草本样方)
```
{
    "quadrat_id": "xxx",//样方编号
    "type": "herb",//草本样方
    "data": {
        "arbor_quadrat_id": "xxx",//所属乔木样方编号
        "shrub_quadrat_id": "xxx",//所属灌木样方编号
        "community_name": "xxx",//群落名称
        "quadrat_length": "xxx",//样方长
        "quadrat_width": "xxx",//样方宽
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度

    },//数据
    "image": [],//照片url列表
    "lat": "xxx",//纬度
    "lng": "xxx",//经度
    "investigator": "xxx",//调查人
    "investigate_date": "xxx",//调查日期
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
### Arbor quadrat(灌木样方)
```
{
    "quadrat_id": "xxx",//样方编号
    "type": "arbor",//灌木样方
    "data": {
        "arbor_quadrat_id": "xxx",//所属乔木样方编号
        "community_name": "xxx",//群落名称
        "quadrat_length": "xxx",//样方长
        "quadrat_width": "xxx",//样方宽
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度
        "average_basal_diameter": "xxx",//平均基径
    },//数据
    "image": [],//照片url列表
    "lat": "xxx",//纬度
    "lng": "xxx",//经度
    "investigator": "xxx",//调查人
    "investigate_date": "xxx",//调查日期
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
### Shrub quadrat(乔木样方)
```
{
    "quadrat_id": "xxx",//样方编号
    "type": "shrub",//乔木样方
    "data": {
        "community_name": "xxx",//群落名称
        "quadrat_length": "xxx",//样方长
        "quadrat_width": "xxx",//样方宽
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度
        "average_DBH": "xxx",//平均胸径
    },//数据
    "image": [],//照片url列表
    "lat": "xxx",//纬度
    "lng": "xxx",//经度
    "investigator": "xxx",//调查人
    "investigate_date": "xxx",//调查日期
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
## Species(物种)
### Herb species(草本物种)
```
{
    "species_id": "xxx",//物种编号
    "type": "herb",//草本物种
    "name": "xxx",//物种名
    "latin_name": "xxx",//拉丁名
    "data": {
        "plant_number": "xxx",//株丛数
        "vegetative_bunch_height": "xxx",//营养枝高度
        "generative_bunch_height": "xxx",//生殖枝高度
        "coverage": "xxx",//盖度
        "biomass": "xxx",//生物量
        "note": "xxx",//备注
    },//数据
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
### Arbor species(灌木物种)
```
{
    "species_id": "xxx",//物种编号
    "type": "arbor",//灌木物种
    "name": "xxx",//物种名
    "latin_name": "xxx",//拉丁名
    "data": {
        "tree_number": "xxx",//树号
        "basal_diameter": "xxx",//基径
        "height": "xxx",//高度
        "canopy_x": "xxx",//冠幅X
        "canopy_y": "xxx",//冠幅Y
        "note": "xxx",//备注
    },//数据
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
### Shrub species(乔木物种)
```
{
    "species_id": "xxx",//物种编号
    "type": "shrub",//乔木物种
    "name": "xxx",//物种名
    "latin_name": "xxx",//拉丁名
    "data": {
        "tree_number": "xxx",//树号
        "DBH": "xxx",//胸径
        "height": "xxx",//高度
        "canopy_x": "xxx",//冠幅X
        "canopy_y": "xxx",//冠幅Y
        "note": "xxx",//备注
    },//数据
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
## Sampling point(样点)
```
{
    "point_id": "xxx",//样点编号
    "data": {
        "formation_type": "xxx",//群系类型
        "dominant_species": "xxx",//优势种
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度
        "topography_vegetation_status": "xxx",//地形和植被概况
        "administrative_name": "xxx",//行政地名
        "human_activity": "xxx",//人类活动
        "note": "xxx",//备注
    },
    "lat": "xxx",//纬度
    "lng": "xxx",//经度
    "investigator": "xxx",//调查人
    "investigate_date": "xxx",//调查日期
    "create_at": 123,//创建时间毫秒值
    "update_at": 123,//修改时间毫秒值
    "upload_at": 123,//上传时间毫秒值
    "delete_at": 123,//删除时间毫秒值
}
```
# 用户登录认证（郭虓）

# 用户注册（郭虓）
利用手机号码进行验证，用户的真实性，具体流程参见[手机注册流程讲解](https://laravel-china.org/courses/laravel-advance-training/5.5/explanation-of-mobile-registration-process/790)

具体代码可参见工程[thcpn](https://github.com/SaberGuo/thcpn),中的
# 找回密码（郭虓）
# 修改密码（郭虓）
# 上传数据(刘庆庆，袁佳策)

/api/data/upload

POST请求上传数据

样地 /api/data/plot

样方 /api/data/plot/{plot_id}/quadrat

物种 /api/data/plot/{plot_id}/quadrat/{quadrat_id}/species

样点 /api/data/point

# 更新数据(刘庆庆，袁佳策)

UPDATE请求更新数据

样地 /api/data/plot/{plot_id}

样方 /api/data/plot/{plot_id}/quadrat/{quadrat_id}

物种 /api/data/plot/{plot_id}/quadrat/{quadrat_id}/species/{species_id}

样点 /api/data/point/{point_id}

# 上传图片(袁佳策，郭虓)
# 下载数据(刘庆庆，袁佳策)

GET请求下载数据

单个样地 /api/data/plot/{plot_id}

所有样地 /api/data/plot

单个样方 /api/data/plot/{plot_id}/quadrat/{quadrat_id}

所有样方 /api/data/plot/{plot_id}/quadrat

单个物种 /api/data/plot/{plot_id}/quadrat/{quadrat_id}/species/{species_id}

所有物种 /api/data/plot/{plot_id}/quadrat/{quadrat_id}/species

单个样点 /api/data/point/{point_id}

所有样点 /api/data/point

# 下载图片(袁佳策，郭虓)
# 下载配置（袁佳策）
# web 数据库结构（刘庆庆）
# admin管理界面（郭虓）
# 12/12 mileStone