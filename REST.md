* 文章链接：[Rest搭建](http://wenzhang.baidu.com/article/view?key=26e697f4f3e1118b-1446983003)
* 问题
   * 编写一个全局的异常处理切面类，用它来统一处理所有的异常行为，在Spring 3.2中才开始提供。beanvalidation 需要spring4.0 以上
   * 使用全局exception的时候，需要将带有@ControllerAdvice的类，放到spring可以扫描的包中。
   * 使用beanvalidation,自定义注释的时候，使用时报错：
         * classNotFound:javax.***.validator <br/>
            需要引入包：validation-api-1.0.0.GA.jar
         * classNotFound:jboos****  <br/>
            需要引入包：jboss-logging-3.1.0.GA.jar
   