# Docker 命令大全
## 容器生命周期管理
+ run
>docker run -p 3306:3306 --name mymysql -v $PWD/conf/my.cnf:/etc/mysql/my.cnf -v $PWD/logs:/logs -v $PWD/data:/mysql_data -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.6
-v目录挂载
-e初始化数据
-e database
+ start/stop/restart
+ kill
+ rm
+ pause/unpause
+ create
+ exec
## 容器操作
+ ps
 -a 所有容器
 -s 所有运行中的容器
+ inspect
+ top
+ attach
+ events
+ logs
+ wait
+ export
+ port
## 容器rootfs命令
+ commit
+ cp
+ diff
## 镜像仓库
+ login
+ pull
+ push
+ search
## 本地镜像管理
+ images
+ rmi
+ tag
+ build
+ history
+ save
+ import
+ info|version
+ info
+ version