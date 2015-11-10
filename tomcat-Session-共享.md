* 所有的 tomcat context.xml中加入 <br/>
`<Valve className="com.radiadesign.catalina.session.RedisSessionHandlerValve"/>` <br/>
    `<Manager className="com.radiadesign.catalina.session.RedisSessionManager"` <br/>
	`host="127.0.0.1"` <br/>
	`port="6379"` <br/>
	`database="0"` <br/>
	`maxInactiveInterval="60" />` <br/>