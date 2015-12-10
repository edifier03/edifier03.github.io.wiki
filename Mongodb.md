* 启动 <br/>
  bin文件夹下 <br/>
  `mongod --dbpath=` db文件夹路径  <br/>
* 增删改查 <br/>
  * 增  <br/>
    `db.表名.insert({"name":"jack","age":20})`  <br/>
  * 删除  <br/>
    `db.表名.remove({"name":"jack"})` <br/>
  * 改 <br/>
     `db.表名.update({"name":"jack"},{"name":"jack"})` <br/> 
     第一个{} 条件 第二个{}内容 如上述写法，会删除其他字段 仅剩name <br/> 
     `db.表名.update({"name":"jack"},{"name":"jack"},true)` <br/> 
     最后一个参数是true 根据条件，如果没有查询到则新增，如果查询到则修改 <br/> 
  * 查 <br/>
    `db.表名.find({条件},{查询字段})` <br/>
* 常用参数 <br/> 
   * $inc <br/> 
     自增，相当于i+=j,例如：`db.表名.update({"name":"jack"},{$inc:{"age":30}})` 在原有的age基础上+30  <br/> 
   * $set <br/> 
     局部修改，相当于update set,例如：`db.表名.update({"name":"jack"},{$set:{"age":30}})` 将原来的age改为30，其他字段不变，不同于上面的改。<br/> 
* 转义字符 <br/> 
  1. >, >=, <, <=, !=, =。
  2. "$gt", "$gte", "$lt", "$lte", "$ne", 
* 数据库操作 <br/>
  * 删除数据库 <br/>
    `use dbname` `db.dropDatabase()` <br/>
  * 查看数据库  <br/>
    `show dbs`  <br/>
  * 创建数据库   <br/>
    `use newdbname` 如果没有则创建，并且插入一个对象，后就可以看到了  <br/>
* 数据库导入导出 <br/>
  * 导出 <br/>
    * DUMP <br/>
      `mongodump -h 127.0.0.1:27017 -d test -o d:\data\dump`  <br/>
    * CSV <br/>
      `mongoexport -d test -c test1 -f id,name --csv -o d:\data\test.csv`  <br/>
    * json <br/>
      `mongoexport -d test -c test1 -o d:\data\test.json`  <br/>
  * 导入  <br/>
    * DUMP <br/>
      `mongorestore -h 127.0.0.1:27017 -d test --directoryperdb d:\data\dump\test` 需要设置到导出的下一级目录  <br/>
    * CSV <br/>
      `mongoimport -d test -c test1 --type csv --headerline --file d:\data\test.csv` <br/>
    * json <br/>
      `mongoimport -d test -c test1 --file d:\data\test.json`  <br/>
  
    