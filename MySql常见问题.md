* 结局无法远程连接的问题：`Can't connect to MySQL server on '211.87.***.***'` <br/>
   ` sudo gedit /etc/mysql/my.cnf` <br/>
   `找到bind-address      =127.0.0.1`  修改为 `修改为bind-address   =0.0.0.0` <br/>
   