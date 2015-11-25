* 文章链接：[Rest搭建](http://wenzhang.baidu.com/article/view?key=26e697f4f3e1118b-1446983003)
* 文章链接：[beanvalidation](http://wenzhang.baidu.com/article/view?key=6c22168ca3658f6e-1447984026)
* 问题
   * 编写一个全局的异常处理切面类，用它来统一处理所有的异常行为，在Spring 3.2中才开始提供。beanvalidation 需要spring4.0 以上
   * 使用全局exception的时候，需要将带有@ControllerAdvice的类，放到spring可以扫描的包中。
   * 使用beanvalidation,自定义注释的时候，使用时报错：
         * classNotFound:javax.***.validator <br/>
            需要引入包：validation-api-1.0.0.GA.jar
         * classNotFound:jboos****  <br/>
            需要引入包：jboss-logging-3.1.0.GA.jar
   * bean validation <br/>
     `@Valid 自定义对象等 List<Bean>等，进行向下引用校验` <br/>


     `@Null 验证对象是否为空` <br/>
     `@NotNull 验证对象是否为非空` <br/>
     `@AssertTrue 验证 Boolean 对象是否为 true` <br/>
     `@AssertFalse 验证 Boolean 对象是否为 false` <br/>
     `@Min 验证 Number 和 String 对象是否大等于指定的值` <br/>
     `@Max 验证 Number 和 String 对象是否小等于指定的值` <br/>
     `@DecimalMin 验证 Number 和 String 对象是否大等于指定的值，小数存在精度` <br/>
     `@DecimalMax 验证 Number 和 String 对象是否小等于指定的值，小数存在精度` <br/>
     `@Size 验证对象（Array,Collection,Map,String）长度是否在给定的范围之内` <br/>
     `@Digits 验证 Number 和 String 的构成是否合法` <br/>
     `@Past 验证 Date 和 Calendar 对象是否在当前时间之前` <br/>
     `@Future 验证 Date 和 Calendar 对象是否在当前时间之后` <br/>
     `@Pattern 验证 String 对象是否符合正则表达式的规则` <br/>
    * validation校验不通过时抛出的是：org.springframework.web.bind.MethodArgumentNotValidException而不是validationException异常,并且可以使用e.getBindingResult().getFieldError().getDefaultMessage();得到自定义异常。
    * 配置 security的时候 不要忘了在web.xml中，配置相应的拦截器。springSecurityFilterChain 和处理类 DelegatingFilterProxy