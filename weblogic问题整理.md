* weblogic.application.ModuleException: org.springframework.beans.factory.NoSuchBeanDefinitionException: No matching bean of type [weblogic.server.ServerService] found for dependency: expected at least 1 bean which qualifies as autowire candidate for this dependency. Dependency annotations: {@javax.inject.Inject(), @javax.inject.Named(value=DiagnosticFoundationService)}:org.springframework.beans.factory.NoSuchBeanDefinitionException:No matching bean of type [weblogic.server.ServerService] found for dependency: expected at least 1 bean which qualifies as autowire candidate for this dependency. Dependency annotations: {@javax.inject.Inject(), @javax.inject.Named(value=DiagnosticFoundationService)}


整个问题是由于开启注释功能，包写到了com下，weblogic 有很多包都在com下，所以也跟着一起扫描了。
  