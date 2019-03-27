## 数据传输格式

基于json格式进行数据的上传、更新、下载和删除。上传：post, 更新： put, 删除: del， 下载： get
```
[
    {
        "id": 44,
        "land_id": "3-20190326223616396",
        "code": "forrest",
        "upload_at": "2019-03-26 22:42:20",
        "lat": "39.988643",
        "lng": "116.358030",
        "alt": null,
        "type": "tree",
        "investigator_name": null,
        "investigated_at": null,
        "plot_list": [
            {
                "id": 32,
                "plot_id": "3-20190326223642765",
                "code": "qiaomu",
                "land_id": "3-20190326223616396",
                "type": "arbor",
                "data": {
                    "plot_width": "1",
                    "average_DBH": null,
                    "plot_length": "1",
                    "community_name": null,
                    "community_height": null,
                    "community_coverage": null
                },
                "lat": "39.988643",
                "lng": "116.358030",
                "alt": null,
                "investigator_name": "yjc",
                "investigated_at": "2019-03-26 00:00:00",
                "upload_at": "2019-03-26 22:42:20",
                "updated_at": "2019-03-26 14:42:18",
                "created_at": "2019-03-26 14:42:18",
                "species_list": [
                    {
                        "id": 26,
                        "species_id": "3-20190326223722296",
                        "code": "qiaomu",
                        "plot_id": "3-20190326223642765",
                        "type": "arbor",
                        "data": {
                            "DBH": "10",
                            "note": "test",
                            "height": "100",
                            "canopy_x": null,
                            "canopy_y": null,
                            "tree_number": "1"
                        },
                        "name": "qiaomu",
                        "latin_name": null,
                        "upload_at": "2019-03-26 22:42:20",
                        "updated_at": "2019-03-26 14:42:18",
                        "created_at": "2019-03-26 14:42:18",
                        "pictures_list": []
                    }
                ],
                "pictures_list": [
                    {
                        "id": 4,
                        "picture_id": "3-20190326223715047",
                        "type": "plot",
                        "owner_id": 32,
                        "url": "3-201903262237150471770989207.jpg",
                        "updated_at": "2019-03-26 14:42:20",
                        "created_at": "2019-03-26 14:42:20"
                    }
                ],
                "owner_list": {
                    "plot": []
                }
            },
            {
                "id": 33,
                "plot_id": "3-20190326223756270",
                "code": "bush",
                "land_id": "3-20190326223616396",
                "type": "shrub",
                "data": {
                    "plot_width": "1",
                    "plot_length": "1",
                    "community_name": "guancong",
                    "community_height": null,
                    "community_coverage": "0.5",
                    "average_basal_diameter": null
                },
                "lat": "39.988643",
                "lng": "116.358030",
                "alt": null,
                "investigator_name": "yjc",
                "investigated_at": "2019-03-26 00:00:00",
                "upload_at": "2019-03-26 22:42:20",
                "updated_at": "2019-03-26 14:42:18",
                "created_at": "2019-03-26 14:42:18",
                "species_list": [
                    {
                        "id": 27,
                        "species_id": "3-20190326223840231",
                        "code": "3",
                        "plot_id": "3-20190326223756270",
                        "type": "shrub",
                        "data": {
                            "note": "test",
                            "height": null,
                            "canopy_x": null,
                            "canopy_y": null,
                            "tree_number": "2",
                            "basal_diameter": null
                        },
                        "name": "bush",
                        "latin_name": null,
                        "upload_at": "2019-03-26 22:42:20",
                        "updated_at": "2019-03-26 14:42:18",
                        "created_at": "2019-03-26 14:42:18",
                        "pictures_list": []
                    }
                ],
                "pictures_list": [
                    {
                        "id": 5,
                        "picture_id": "3-20190326223834013",
                        "type": "plot",
                        "owner_id": 33,
                        "url": "3-20190326223834013373689573.jpg",
                        "updated_at": "2019-03-26 14:42:21",
                        "created_at": "2019-03-26 14:42:21"
                    }
                ],
                "owner_list": {
                    "plot": [
                        "3-20190326223642765"
                    ]
                }
            },
            {
                "id": 34,
                "plot_id": "3-20190326223905174",
                "code": "grass",
                "land_id": "3-20190326223616396",
                "type": "herb",
                "data": {
                    "plot_width": "1",
                    "plot_length": "1",
                    "community_name": null,
                    "community_height": null,
                    "community_coverage": null
                },
                "lat": "39.988162",
                "lng": "116.358139",
                "alt": null,
                "investigator_name": "yjc",
                "investigated_at": "2019-03-26 00:00:00",
                "upload_at": "2019-03-26 22:42:20",
                "updated_at": "2019-03-26 14:42:18",
                "created_at": "2019-03-26 14:42:18",
                "species_list": [
                    {
                        "id": 28,
                        "species_id": "3-20190326223941182",
                        "code": "1",
                        "plot_id": "3-20190326223905174",
                        "type": "herb",
                        "data": {
                            "note": "test",
                            "biomass": null,
                            "coverage": null,
                            "plant_count": "23",
                            "generative_bunch_height": null,
                            "vegetative_bunch_height": "10"
                        },
                        "name": "caoben",
                        "latin_name": null,
                        "upload_at": "2019-03-26 22:42:20",
                        "updated_at": "2019-03-26 14:42:18",
                        "created_at": "2019-03-26 14:42:18",
                        "pictures_list": []
                    }
                ],
                "pictures_list": [
                    {
                        "id": 6,
                        "picture_id": "3-20190326223934608",
                        "type": "plot",
                        "owner_id": 34,
                        "url": "3-20190326223934608458124862.jpg",
                        "updated_at": "2019-03-26 14:42:22",
                        "created_at": "2019-03-26 14:42:22"
                    }
                ],
                "owner_list": {
                    "plot": [
                        "3-20190326223642765",
                        "3-20190326223756270"
                    ]
                }
            }
        ],
        "pictures_list": [],
        "data": {
            "slope": null,
            "aspect": null,
            "landform": null,
            "human_activity": null,
            "slope_position": "上坡位",
            "soil_characteristic": null,
            "administrative_region": "中国北京市海淀区校园中路"
        }
    }
]

[
    {
        "point_id": "3-20190305134959291",
        "lat": null,
        "lng": null,
        "alt": null,
        "investigator_name": null,
        "investigated_at": null,
        "pictures_list": [],
        "data": {
            "note": null,
            "formation_type": null,
            "human_activity": null,
            "community_height": null,
            "dominant_species": null,
            "community_coverage": null,
            "administrative_name": null,
            "topography_vegetation_status": null
        }
    }
]
```


### sampleland(样地)
```
{
    "land_id": "xxx",//样地ID(app端生成)
    "code": "xxx",//样地编号(用户自定义)
    "type": "xxx",//样地类型grass草地 bush灌丛 tree森林
    "data": {	 
        "administrative_region": "xxx",//行政区域
        "aspect": "xxx",//坡向
        "slope": "xxx",//坡度
        "slope_position": "xxx",//坡位
        "landform": "xxx",//地貌
        "soil_characteristic": "xxx",//土壤特征
        "human_activity": "xxx",//人类活动
    },//数据
    "lat": xxx,//纬度
    "lng": xxx,//经度
    "alt": xxx,//高度
    "upload_at": 123,//上传时间毫秒值

}
```
### sampleplot(样方)
* herb plot(草本样方)
```
{
    "plot_id": "xxx",//样方ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
    "type": "herb",//草本样方
    "owner_list":{
        "plot": ["plot_id", "plot_id", "plot_id"]
    },
    "data": {
        "community_name": "xxx",//群落名称
        "plot_length": "xxx",//样方长
        "plot_width": "xxx",//样方宽
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度

    },//数据
    "lat": xxx,//纬度
    "lng": xxx,//经度
    "alt": xxx,//海拔高度
    "investigator_name": "xxx",//调查人
    "investigated_at": "xxx",//调查日期
    "upload_at": 123,//上传时间毫秒值
}
```
* shrub plot(灌木样方)
```
{
    "plot_id": "xxx",//样方ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
    "type": "shrub",//灌木样方
    "owner_list":{
        "plot": ["plot_id", "plot_id", "plot_id"]
    },
    "data": {
        "community_name": "xxx",//群落名称
        "plot_length": "xxx",//样方长
        "plot_width": "xxx",//样方宽
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度
        "average_basal_diameter": "xxx",//平均基径
    },//数据
    "lat": xxx,//纬度
    "lng": xxx,//经度
    "alt": xxx,
    "investigator_name": "xxx",//调查人
    "investigated_at": "xxx",//调查日期
    "upload_at": 123,//上传时间毫秒值
}
```
* arbor plot(乔木样方)
```
{
    "plot_id": "xxx",//样方ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
    "type": "arbor",//乔木样方
    "owner_list":{
        "plot": ["plot_id", "plot_id", "plot_id"]
    },
    "data": {
        "community_name": "xxx",//群落名称
        "plot_length": "xxx",//样方长
        "plot_width": "xxx",//样方宽
        "community_coverage": "xxx",//群落盖度
        "community_height": "xxx",//群落高度
        "average_DBH": "xxx",//平均胸径
    },//数据
    "lat": xxx,//纬度
    "lng": xxx,//经度
    "alt": xxx,
    "investigator_name": "xxx",//调查人
    "investigated_at": "xxx",//调查日期
    "upload_at": 123,//上传时间毫秒值
}
```
### species(物种)
* herb species(草本物种)
```
{
    "species_id": "xxx",//物种ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
    "type": "herb",//草本物种
    "name": "xxx",//物种名
    "latin_name": "xxx",//拉丁名
    "data": {
        "plant_count": "xxx",//株丛数
        "vegetative_bunch_height": "xxx",//营养枝高度
        "generative_bunch_height": "xxx",//生殖枝高度
        "coverage": "xxx",//盖度
        "biomass": "xxx",//生物量
        "note": "xxx",//备注
    },//数据
    "upload_at": 123,//上传时间毫秒值
}
```
* shrub species(灌木物种)
```
{
    "species_id": "xxx",//物种ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
    "type": "shrub",//灌木物种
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
    "upload_at": 123,//上传时间毫秒值
}
```
* arbor species(乔木物种)
```
{
    "species_id": "xxx",//物种ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
    "type": "arbor",//乔木物种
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
    "upload_at": 123,//上传时间毫秒值
}
```
### samplepoint(样点)
```
{
    "point_id": "xxx",//样点ID(app端生成)
    "code": "xxx",//样方编号(用户自定义)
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
    "alt": "xxx",//海拔
    "lat": "xxx",//纬度
    "lng": "xxx",//经度
    "investigator_name": "xxx",//调查人
    "investigated_at": "xxx",//调查日期
    "upload_at": 123,//上传时间毫秒值
}
```
### picuture(图片)
 ```
 {
     "picture_id": "xxx",//照片ID(app端生成)
     "type": "xxx",//所属对象类型，land\point\species\plot
     "owner_id": "xxx",//type类型对应数据表里xxx_id 例如type是land则对应的是land数据表的land_id字段
     "url": "xxx",//URL路径
 }
 ```

## 用户登录认证



## 用户注册

利用手机号码进行验证，用户的真实性，具体流程参见[手机注册流程讲解](https://laravel-china.org/courses/laravel-advance-training/5.5/explanation-of-mobile-registration-process/790)

具体代码可参见工程[thcpn](https://github.com/SaberGuo/thcpn),中的

## 找回密码


## 修改密码


## 数据相关操作

```
          // 样地数据
                $api->get('/data/lands/{land_id}','DatasController@showLand')->name('api.datas.showLand');
                $api->get('/data/lands','DatasController@indexLand')->name('api.datas.indexLand');
                $api->post('data/lands','DatasController@storeLand')->name('api.datas.storeLand');
                $api->put('data/lands/{land_id}','DatasController@updateLand')->name('api.datas.updateLand');
                $api->delete('data/lands/{land_id}','DatasController@deleteLand')->name('api.datas.deleteLand');
                // 样方数据
                $api->get('/data/lands/{land_id}/plots/{plot_id}','DatasController@showPlot')->name('api.datas.showPlot');
                $api->get('/data/lands/{land_id}/plots','DatasController@indexPlot')->name('api.datas.indexPlot');
                $api->post('data/lands/{land_id}/plots','DatasController@storePlot')->name('api.datas.storePlot');
                $api->put('data/lands/{land_id}/plots/{plot_id}','DatasController@updatePlot')->name('api.datas.updatePlot');
                $api->delete('data/lands/{land_id}/plots/{plot_id}','DatasController@deletePlot')->name('api.datas.deletePlot');
                // 物种数据
                $api->get('/data/lands/{land_id}/plots/{plot_id}/species/{specie_id}','DatasController@showSpecie')->name('api.datas.showSpecie');
                $api->get('data/lands/{land_id}/plots/{plot_id}/species','DatasController@indexSpecie')->name('api.datas.indexSpecie');
                $api->post('data/lands/{land_id}/plots/{plot_id}/species','DatasController@storeSpecie')->name('api.datas.storeSpecie');
                $api->put('data/lands/{land_id}/plots/{plot_id}/species/{specie_id}','DatasController@updateSpecie')->name('api.datas.updateSpecie');
                $api->delete('data/lands/{land_id}/plots/{plot_id}/species/{specie_id}','DatasController@deleteSpecie')->name('api.datas.deleteSpecie');
                // 样点数据
                $api->get('data/points','DatasController@indexPoint')->name('api.datas.indexPoint');
                $api->get('data/points/{point_id}','DatasController@showPoint')->name('api.datas.showPoint');
                $api->post('data/points','DatasController@storePoint')->name('api.datas.storePoint');
                $api->put('data/points/{point_id}','DatasController@updatePoint')->name('api.datas.updatePoint');
                $api->delete('data/points/{point_id}','DatasController@deletePoint')->name('api.datas.deletePoint');
                //picture 数据
                $api->get('data/pictures/{type}/{owner_id}','PictureController@index')->name('api.pictures.index');
                $api->get('data/pictures/{picture_id}','PictureController@show')->name('api.pictures.show');
                $api->post('data/pictures','PictureController@store')->name('api.pictures.store');
                $api->put('data/pictures/{picture_id}','PictureController@update')->name('api.pictures.update');
                $api->delete('data/pictures/{picture_id}','PictureController@delete')->name('api.pictures.delete');
```

## 上传图片(袁佳策，郭虓)

利用阿里云的OSS对象存储服务 针对App用户采用临时账号权限(STS)

[参考说明1-访问控制](https://help.aliyun.com/document_detail/31867.html?spm=a2c4g.11186623.2.11.30b040cf12zSO1#h2-url-8)、[参考说明2-STS临时授权访问](https://help.aliyun.com/document_detail/31935.html?spm=a2c4g.11186623.2.14.5ca63b05KldCtV)

* OSS：提供上传、下载、上传回调等功能。
* 开发者的移动客户端（app或者网页应用），简称客户端：通过开发者提供的服务，间接使用OSS。
* 应用服务器：客户端交互的服务器，也是开发者的业务服务器。
* 阿里云STS：颁发临时凭证。

![流程示意](http://static-aliyun-doc.oss-cn-hangzhou.aliyuncs.com/assets/img/4352/15382784671027_zh-CN.png)

在请求AssumeRole时，可以通过Policy实现更加精细化的App用户权限配置，例如添加```"acs:UserAgent": "java-sdk"```只允许通过java的sdk访问OSS内的资源，利用通配符```*```配置具体```Object```的操作权限，[Policy在线生成工具](http://gosspublic.alicdn.com/ram-policy-editor/index.html?spm=a2c4g.11186623.2.37.392d54d4CG0fLn)。

[移动应用直传最佳实践](https://help.aliyun.com/document_detail/31920.html?spm=a2c4g.11186623.6.638.4f841ca4TCOqHN)

[STS临时授权配置示例](https://help.aliyun.com/document_detail/31935.html?spm=a2c4g.11186623.6.687.c2c349472Pwm2E)


## 下载图片(袁佳策，郭虓)

## 下载配置（袁佳策）

* 物种库：方式一，保存在数据库，客户端利用api通过get的方式请求；方式二，保存成配置文件，托管在OSS上，客户端直接从OSS上获取，服务端负责定期更新

## web 数据库结构（刘庆庆）
* V1.1
![数据库设计V1.1](images/argserver_db1.1.png)

* V1.2
![数据库设计V1.2](images/argserver_db1.2.png)

## admin管理界面（郭虓）


## 12/12 mileStone
