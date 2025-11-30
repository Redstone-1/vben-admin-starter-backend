# 开发或者部署

首先需要安装 docker

服务端需要将 docker-compose.yaml 上传或者在服务器新建，并执行：

```docker-compose up -d```

拉取各镜像并启动容器

服务端部署，需要上传服务端项目代码到服务器

## （一）初始化 sql

在项目根目录执行

```mysql -h 127.0.0.1 -P 13307 -u root -p nest-admin < db/init.sql```

输入密码，完成 sql 数据库的初始化

## （二）启动服务端

在项目根目录执行

```npm run start:prod```
