* ubuntu apt-get 方式安装
  * 启动 停止数据库 <br/>
    `sudo service mysql stop`  start restart <br/>
* 导出数据 <br/>
     `mysqldump -u root -p mysql > mysql.sql`  `mysqldump -u 用户名 -p 数据库名 > 保存位置`  <br/>
* 导入数据 <br/>
      `mysql -u root -p test < mysql.sql`  `mysql -u 用户名 -p 数据库名 < 导入数据文件` <br/>