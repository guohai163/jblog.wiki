## 如何从源码安装本BLOG到你的服务器上

1. 本项目的构建和生产环境需要如下程序

* [JDK 1.8+](https://www.oracle.com/technetwork/java/javase/downloads/index.html)推荐使用OracleJDK
* [Maven 3.3+](https://maven.apache.org/)
* [Mysql5.6](https://dev.mysql.com/downloads/mysql/5.7.html) 或 [MariaDB]

2. 克隆并构建项目

``` shell
git clone https://github.com/guohai163/jblog.git
cd jblog
mvn clean package
```
一切顺利二进制包jblog-[version].jar会放在target目录下

3. 启动项目

首先下载数据库初始化脚本，导入到你所在的DB上。并创建好有相应权限的DB账号。拷贝出项目中的application.yml文件到你服务器上相对安全的位置，该文件建议只对运行jar包的项目有读写权限。

``` shell
cp src/main/resources/application.yml /{workspaces}/config/
vim /{workspaces}/config/application.yml
mysql -u jblog -p jblog < init.sql
cp target/jblog-[version].jar /{workspaces}/jblog.jar
nohup java -jar jblog.jar --spring.config.location=/{workspaces}/config/application.yml &
```
4. 登录后台

打开  http://blog.domain/admin/ 初始用户名admin 密码admin

###  附：初始化脚本
``` sql
/**
* ### init.sql
*/
USE jblog;
CREATE TABLE `jblog_posts` (
  `post_code` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `post_date` datetime NOT NULL,
  `post_title` varchar(200) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,
  `post_content` text CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,
  `post_status` varchar(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,
  `post_small_title` varchar(200) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  PRIMARY KEY (`post_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

CREATE TABLE `jblog_user` (
  `user_code` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `user_name` varchar(200) CHARACTER SET 'utf8mb4' COLLATE utf8mb4_general_ci NOT NULL,
  `user_pass` varchar(200) CHARACTER SET 'utf8mb4' COLLATE utf8mb4_general_ci NOT NULL,
  `user_key` varchar(50) CHARACTER SET 'utf8mb4' COLLATE utf8mb4_general_ci NOT NULL,
  PRIMARY KEY (`user_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

/**Init admin**/
INSERT INTO jblog_user (user_name,user_pass,user_key)VALUES('admin','05dc026de2609e935ed1539aedd24238','MH370');

CREATE TABLE `jblog_hotkey` (
  `hotkey` VARCHAR(50) CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_general_ci' NOT NULL,
  `hotkey_count` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`hotkey`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

CREATE TABLE `jblog_class` (
  `class_code` INT NOT NULL AUTO_INCREMENT,
  `class_name` VARCHAR(100) CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_general_ci' NOT NULL,
  PRIMARY KEY (`class_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

CREATE TABLE `jblog_class_map` (
  `map_code` INT NOT NULL AUTO_INCREMENT,
  `class_code` INT NOT NULL,
  `post_code` INT NOT NULL,
  PRIMARY KEY (`map_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
```


