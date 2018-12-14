## 配置需求
git

docker>=17.12

docker-compose>=1.11

## 安装
`git clone https://github.com/SaberGuo/ArgServer.git`

`cd ArgServer/laradock`

`sudo docker-compose up -d nginx mysql`

`sudo docker-compose exec workspace bash`

具体dock相关操作可参见[laradock.io](https://laradock.io/)

## server 安装
 
`composer install`

`php artisan migrate //数据库迁移`

`php artisan passport:keys ／／公钥生成`

`php artisan passport:client --password --name='argserver-android ／／client key  生成`


