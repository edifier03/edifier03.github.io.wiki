* 解决无法远程连接的问题：`Can't connect to MySQL server on '211.87.***.***'` <br/>
   ` sudo gedit /etc/mysql/my.cnf` <br/>
   `找到bind-address      =127.0.0.1`  修改为 `修改为bind-address   =0.0.0.0` <br/>
* 解决无法远程连接的问题：`ERROR 1130 (HY000): Host '211.87.***.***'is not allowed to connect to this MySQL server` <br/>
    用户角色的问题，可以先建立个用户，或者使用root用户 <br/>
    `CREATE USER 'john'@'192.168.189.%' IDENTIFIED BY '';`  <br/>
    `update user set host = '%' where user = 'root';` <br/>
    `flush privileges`    //这句话很重要，否则无效 <br/> 
    `select host, user from user;`  <br/>
* `key file does not start with a group`  <br/>
  `--defaults-file=/etc/XXX.cnf` 由于cnf文件中没有设置key file:`[mysql-proxy]` 
   