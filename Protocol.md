## 数据传输格式(刘庆庆，袁佳策)

基于json格式进行数据的上传、更新、下载和删除。上传：post, 更新： put, 删除: del， 下载： get
```
{
	"user_id":1,
	"user_name":"name",
	"sampleland_list":[
		{
			"land_id":1,
			"land_name":"name1",
			"sampleplot_list":[
				{
					"plot_id":1,
					"plot_name":"xx1",
					"species_list":[
						{
							"species_id":1,
							"species_name":"a",
							"species_type":"1"
						},
						{
							"species_type":"2",
							"species_name":"b",
							"species_type":"1"
						}
					],
					"picture_list":[
						{
							"pic_id":1,
							"pic_name":"a"
						}
						{
							"pic_id":2,
							"pic_name":"b"
						}
					]
				},
				{
					"plot_id":2,
					"plot_name":"xx1",
					"species_list":[],
					"picture_list":[]
				},
				{
					"plot_id":3,
					"plot_name":"xx1",
					"species_list":[],
					"picture_list":[]
				}
			]
		},
		{
			"land_id":2,
			"land_name":"name2",
			"sampleplot_list":[]
		}
		
	],
	"samplepoint_list":[
		{
			"point_id":1,
			"point_code":"1111x"
		},
		{
			"point_id":2,
			"point_code":"2222x"
		}
	]
}
```
## 用户登录认证（郭虓）



## 用户注册（郭虓）
利用手机号码进行验证，用户的真实性，具体流程参见[手机注册流程讲解](https://laravel-china.org/courses/laravel-advance-training/5.5/explanation-of-mobile-registration-process/790)

具体代码可参见工程[thcpn](https://github.com/SaberGuo/thcpn),中的

## 找回密码（郭虓）


## 修改密码（郭虓）


## 上传数据(刘庆庆，袁佳策)

/api/data/upload
{
}

## 更新数据(刘庆庆，袁佳策)


## 上传图片(袁佳策，郭虓)


## 下载数据(刘庆庆，袁佳策)


## 下载图片(袁佳策，郭虓)

## 下载配置（袁佳策）


## web 数据库结构（刘庆庆）
![数据库设计V1.1](images/argserver_db1.1.png)

delete_at字段设置的必要性？？

## admin管理界面（郭虓）


## 12/12 mileStone
