## 1.创建数据库  
mysqladmin -h 172.17.0.2 -u root -p create demoDb

## 2.连接  
mysql -h 172.17.0.2 -u root -p

## 3.切换数据库  
use demoDb

## 4.创建表  
use demoDb

>CREATE TABLE IF NOT EXISTS T_USER_INFO(  
   `user_id` INT UNSIGNED AUTO_INCREMENT,  
   `user_account` VARCHAR(64) NOT NULL,  
   `user_name` VARCHAR(64) NOT NULL,  
   `create_time` DATE,  
   PRIMARY KEY ( `user_id` )  
)ENGINE=InnoDB DEFAULT CHARSET=utf8;  

## 5.查看表目录  
show tables;
## 6.查看表结构  
desc T_USER_INFO;

## 7、分配权限  
GRANT ALL privileges ON *.* TO 'root'@'%' identified by '010407' with grant option;
确认保存
flush privileges;

## 8、查看用户权限  
SELECT * FROM mysql.user WHERE USER='root' ;