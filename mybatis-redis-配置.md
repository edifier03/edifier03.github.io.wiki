* 文章链接：[mybatis redis配置](http://wenzhang.baidu.com/article/view?key=a7ea309bad8001e4-1447129292)
* 遇到问题 <br/>
  *  `java.io.NotSerializableException: com.zhoutao.mvc.eg.bean.TestBean` <br/>
     `自定义类型，没有implements Serializable`<br/>
  * 无法连接的情况 <br/>
   `JedisPool pool = new JedisPool(config,"192.168.160.132",6379);`  加入端口 <br/>