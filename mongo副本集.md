* 副本集和主从服务器的区别
  1. 没有特定的主服务器
  2. 如果那个服务器挂了，集群中就会选一个从库顶上。
* 配置方式
  * 服务器1：`mongod --dbpath=[db路径] --port [端口号] --replSet [集群名]/[另一服务器ip:端口]`
  * 服务器2：`mongod --dbpath=[db路径] --port [端口号] --replSet [集群名]/[服务器1ip：端口]`
  * 服务器1初始化：
     `mongo [服务器1ip:端口]/admin` //这里必须用admin <br/>
     ` db.runCommand({"replSetInitiate":{"_id":"shop","members":[{"_id":1,"host":"192.168.189.134:2222"},{"_id":2,"host":"192.168.189.131:3333"}]}})`  <br/>
   * 仲裁服务器: `mongod --dbpath=[db路径] --port [端口号] --replSet [集群名]/[主服务器ip:端口]`
   * 服务器1：admin db 后 `rs.addArb("[仲裁服务器ip:端口]")`
   * 服务器1: `rs.status()` //查看状态
* 当主服务器断开，从服务器会顶上。

* 配置多个的时候
  貌似服务器不需要加另一个服务器ip，在初始化的时候，members加入多个地址