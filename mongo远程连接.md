* 配置mongodb.conf
   1.` #bind_ip = 127.0.0.1`   //注释此行 
   2.` auth = true    `   //将此行前的注释去掉
* 重启mongodb
* 连接方式 
   `mongo 172.26.180.57:27017`
* 创建用户
    `db.addUser("root","123")`