* 解压缩到指定文件夹
* make test
* make prefix=install
* 配置redis.conf 三个位置 <br/>
    daemonize yes <br/>
    port 6379  <br/>
    logfile ""
* 启动redis <br/>
    在redis安装路径下，3.0版本实在src下
    ./redis-server & <br/>
* 测试是否启动成功返回PONG
    ./redis-cli ping <br/>
* 命令行赋值取值 <br/>
    redis-cli set mykey somevalue <br/>
    redis-cli get mykey <br/> 