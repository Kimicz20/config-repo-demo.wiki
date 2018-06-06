## git云笔记

* 1. 学习Spring Boot搭建
* 2. Spring Boot热部署
* 3. Spring Boot与SpringMVC之间对应关系
    * 1). Spring Boot中DispatcherServletAutoConfiguration会自动配置DispatcherServlet
    * 2). ViewResolver两种方式配置
       * a. 通过application.pproperties 
       * b. 通过统一配置类继承WebMvcConfigurerAdapter添加一个ViewResolver的Bean 
    * 3). 拦截器 ，配置类继承WebMvcConfigurerAdapter通过addInterceptors添加
    * 4). 静态资源 
       * a. 通过application.pproperties，默认为
	 "classpath:/META-INF/resources/"
	 "classpath:/resources/"
	 "classpath:/static/"
	 "classpath:/public/"
       * b. 配置类继承WebMvcConfigurerAdapter通过addResourceHandlers添加 