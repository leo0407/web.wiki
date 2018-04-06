# Docker 命令大全
## 容器生命周期管理
+ run  
创建容器，运行命令  
>docker run -p 3306:3306 --name mymysql -v $PWD/conf/my.cnf:/etc/mysql/my.cnf -v $PWD/logs:/logs -v $PWD/data:/mysql_data -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.6

-p 映射端口  
--name 容器名  
-v目录挂载  
-e 环境变量    
-d 后台运行容器  
-m 内存最大值  

+ start/stop/restart
+ kill
+ rm
+ pause/unpause
+ create  
创建容器  
+ exec
## 容器操作
+ ps

 -a 所有容器  
 -s 所有运行中的容器  

+ inspect  
获取容器数据
>runoob@runoob:~$ docker inspect mysql:5.6  
[  
    {  
        "Id": "sha256:2c0964ec182ae9a045f866bbc2553087f6e42bfc16074a74fb820af235f070ec",  
        "RepoTags": [  
            "mysql:5.6"  
        ],  
        "RepoDigests": [],  
        "Parent": "",  
        "Comment": "",  
        "Created": "2016-05-24T04:01:41.168371815Z",  
        "Container": "e0924bc460ff97787f34610115e9363e6363b30b8efa406e28eb495ab199ca54",  
        "ContainerConfig": {  
            "Hostname": "b0cf605c7757",  
            "Domainname": "",  
            "User": "",  
            "AttachStdin": false,  
            "AttachStdout": false,  
            "AttachStderr": false,  
            "ExposedPorts": {  
                "3306/tcp": {}  
            },  
...  

+ top
+ attach
+ events
+ logs
+ wait
+ export
+ port
>runoob@runoob:~$ docker port mymysql  
3306/tcp -> 0.0.0.0:3306  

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