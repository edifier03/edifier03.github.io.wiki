* weblogic.application.ModuleException: org.springframework.beans.factory.NoSuchBeanDefinitionException: No matching bean of type [weblogic.server.ServerService] found for dependency: expected at least 1 bean which qualifies as autowire candidate for this dependency. Dependency annotations: {@javax.inject.Inject(), @javax.inject.Named(value=DiagnosticFoundationService)}:org.springframework.beans.factory.NoSuchBeanDefinitionException:No matching bean of type [weblogic.server.ServerService] found for dependency: expected at least 1 bean which qualifies as autowire candidate for this dependency. Dependency annotations: {@javax.inject.Inject(), @javax.inject.Named(value=DiagnosticFoundationService)}


**整个问题是由于开启注释功能，包写到了com下，weblogic 有很多包都在com下，所以也跟着一起扫描了。折腾了2天，再tomcat下没有出现这个问题**

* <2015-11-6 下午12时00分52秒 CST> <Warning> <HTTP> <BEA-101162> <User defined listener org.springframework.web.context.ContextLoaderListener failed: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'sqlSessionFactory' defined in ServletContext resource [/WEB-INF/conf/applicationContext_Common.xml]: Invocation of init method failed; nested exception is java.lang.NoSuchMethodError: oracle.i18n.text.converter.CharacterConverterOGS.getInstance(I)Loracle/sql/converter/CharacterConverters;.
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'sqlSessionFactory' defined in ServletContext resource [/WEB-INF/conf/applicationContext_Common.xml]: Invocation of init method failed; nested exception is java.lang.NoSuchMethodError: oracle.i18n.text.converter.CharacterConverterOGS.getInstance(I)Loracle/sql/converter/CharacterConverters;
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1455)
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:519)
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:456)
        at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:294)
        at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:225)
        Truncated. see log file for complete stacktrace
Caused By: java.lang.NoSuchMethodError: oracle.i18n.text.converter.CharacterConverterOGS.getInstance(I)Loracle/sql/converter/CharacterConverters;
        at oracle.sql.converter.CharacterConverterFactoryOGS.make(CharacterConverterFactoryOGS.java:48)
        at oracle.sql.CharacterSetWithConverter.getInstance(CharacterSetWithConverter.java:92)
        at oracle.sql.CharacterSetFactoryThin.make(CharacterSetFactoryThin.java:123)
        at oracle.sql.CharacterSet.make(CharacterSet.java:440)
        at oracle.jdbc.driver.DBConversion.<init>(DBConversion.java:145)
        Truncated. see log file for complete stacktrace
>


这个问题是由于jar包冲突，weblogic自带oracle的这个包 ojdbc14.jar
  