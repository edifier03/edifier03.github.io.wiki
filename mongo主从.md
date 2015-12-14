* 主从服务器
  mongodb官网并不建议使用主从服务器，希望使用副本集。此处简单说一下主从服务器的配置。
* 配置方式
  * 主服务器：mongod --dbpath=[db路径] --master --port [端口号]
  * 从服务器：mongod --dbpath=[db路径] --port 端口号 --slave --sourc=[主服务器地址：端口号]
* 后补形式的主从
  * 进入到从db  <br/>
     `use local` <br/>
     `db.sources.insert({"host":""})` //主服务器地址：端口号 <br/>
     'use test'  <br/>
* 读写分离 
      mongodb，在默认情况下，从属数据库不支持数据读取，但是在驱动中提供了一个slaveOkey，让我们可以读取从数据库，减轻主数据库的压力。