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
## 下载数据(刘庆庆，袁佳策)


## 下载图片(袁佳策，郭虓)

## 下载配置（袁佳策）
* 物种库：方式一，保存在数据库，客户端利用api通过get的方式请求；方式二，保存成配置文件，托管在OSS上，客户端直接从OSS上获取，服务端负责定期更新
## web 数据库结构（刘庆庆）
![数据库设计V1.1](images/argserver_db1.1.png)

delete_at字段设置的必要性？？

## admin管理界面（郭虓）


## 12/12 mileStone
