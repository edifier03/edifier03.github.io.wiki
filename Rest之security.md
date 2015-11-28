*  基本思路
   * web.xml中配置相应的拦截器springSecurityFilterChain 处理类 DelegatingFilterProxy
   * 配置一个security.xml 内容见 REST工程 
*  代码详解
   * `public class MySecurityMetadataSource implements FilterInvocationSecurityMetadataSource` <br/>
      loadResourceDefine（） 自定义的权限，在项目启动的时候，调用，可以将数据库中的数据存储到缓存中。
   * `public class SessionTokenAuthenticationFilter extends AbstractSecurityInterceptor implements Filter` <br/>
      afterPropertiesSet() 需要手动设置 accessDecisionManager authenticationManager <br/>
      doFilter() <br/>
      1. 通过request获取token <br/>
      2. 设置使用认证管理器进行认证。调用下面方法。 <br/>
      3. 使用自定义的source 获取角色权限。<br/>
          `FilterInvocation fi = new FilterInvocation(request, response, chain);` <br/>
          `InterceptorStatusToken token1 = super.beforeInvocation(fi);  ` <br/>
          `fi.getChain().doFilter(fi.getRequest(), fi.getResponse());  ` <br/>
   *  `public class SessionTokenAuthenticationProvider implements AuthenticationProvider, InitializingBean ` <br/>
      authenticate（） <br/>
      `SessionTokenAuthentication result = new SessionTokenAuthentication(AuthorityUtils.createAuthorityList( new String[] { "ROLE_ADMIN" } ), sessionToken );`  <br/>
   *  `public class SessionTokenAuthenticationEntryPoint implements AuthenticationEntryPoint`  <br/>
       处理security的异常。