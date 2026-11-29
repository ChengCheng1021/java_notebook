### 过滤器【`重点`】

---

#### 现有问题

> 在以往的Servlet中，有没有冗余的代码，多个Servlet都要进行编写。

  

#### 概念

> 过滤器（Filter）是处于客户端与服务器目标资源之间的一道过滤技术。
> 
> -   生活中的过滤器：净水器,空气净化器
> -   web中的过滤器：当访问服务器的资源时，过滤器可以将请求拦截下来，完成一些特殊的功能。

![Filter0.png](assets/Filter过滤器_Listener拦截器-1.png)

#### 过滤器作用

> -   执行地位在Servlet之前，客户端发送请求时，会先经过Filter，再到达目标Servlet中；响应时，会根据执行流程再次反向执行Filter
> -   一般用于完成通用的操作。如：登录验证、统一编码处理、敏感字符过滤...

  

#### 编写过滤器

> Servlet API中提供了一个Filter接口，开发人员编写一个Java类实现了这个接口即可，这个Java类称之为过滤器（Filter）

  

##### 实现过程

> -   编写Java类实现Filter接口
> -   在doFilter方法中编写拦截逻辑
> -   设置拦截路径

```java
package com.tuling.web.filter;

import javax.servlet.*;
import javax.servlet.annotation.WebFilter;
import java.io.IOException;

@WebFilter("/myservlet1")//过滤路径
public class MyFilter1 implements Filter {

    //初始化过滤器
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        System.out.println("过滤器初始化了........init...  "+filterConfig);
    }

    //执行过滤
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        System.out.println("过滤前........doFilter ");
        //放行
        chain.doFilter(request, response);

        System.out.println("过滤后.......doFilter");

    }

    //销毁
    @Override
    public void destroy() {
        System.out.println("销毁了.....destroy");
    }
}
```

  

##### 过滤器生命周期方法

1.  init:在服务器启动后，会创建Filter对象，然后调用init方法。只执行一次。用于加载资源
2.  doFilter:每一次请求被拦截资源时，会执行。执行多次
3.  destroy:在服务器关闭后，Filter对象被销毁。如果服务器是正常关闭，则会执行destroy方法。只执行一次。用于释放资源

#### 过滤器配置

##### 注解配置

> 在自定义的Filter类上使用注解@WebFilter(value=“/过滤目标资源”)

##### xml配置

```xml
<!--过滤器的xml配置  -->
  <filter>
  <!--名称-->
    <filter-name>sf</filter-name>
    <!--过滤器类全称-->
    <filter-class>com.qf.web.filter.SecondFilter</filter-class>
  </filter>
 <!--映射路径配置-->
  <filter-mapping>
     <!--名称-->
    <filter-name>sf</filter-name>
     <!--过滤的url匹配规则和Servlet类似-->
    <url-pattern>/*</url-pattern>
  </filter-mapping>
```

  

##### 过滤器路径

```java
过滤器的过滤路径通常有三种形式:

精确过滤匹配 ，比如/index.jsp   /myservlet1

后缀过滤匹配，比如*.jsp、*.html、*.jpg

通配符过滤匹配/*，表示拦截所有。注意过滤器不能使用/匹配。
	/aaa/bbb/* 允许
```

  

```java
//@WebFilter("/index.jsp")
//@WebFilter("/user/*")
//@WebFilter("*.jsp")
@WebFilter("/*")
public class FilterDemo4 implements Filter {
    public void destroy() {
    }

    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain) throws ServletException, IOException {
        System.out.println("filterDemo4.....");
        chain.doFilter(req, resp);
    }

    public void init(FilterConfig config) throws ServletException {

    }

}
```

  

#### 过滤器链和优先级

##### 过滤器链

> 客户端对服务器请求之后，服务器调用Servlet之前会执行一组过滤器（多个过滤器），那么这组过滤器就称为一条过滤器链。
> 
> 每个过滤器实现某个特定的功能，当第一个Filter的doFilter方法被调用时，Web服务器会创建一个代表Filter链的FilterChain对象传递给该方法。在doFilter方法中，开发人员如果调用了FilterChain对象的doFilter方法，则Web服务器会检查FilterChain对象中是否还有filter，如果有，则调用第2个filter，如果没有，则调用目标资源。

![Filter.png](assets/Filter过滤器_Listener拦截器-2.png)

  

> 示例：

```java
@WebFilter("/*")
public class FilterDemo6 implements Filter {
    public void destroy() {
    }

    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain) throws ServletException, IOException {
        System.out.println("FilterDemo6执行了。。。。");
        chain.doFilter(req, resp);
        System.out.println("FilterDemo6回来了。。。。");
    }

    public void init(FilterConfig config) throws ServletException {

    }

}
```

  

```java
@WebFilter("/*")
public class FilterDemo7 implements Filter {
    public void destroy() {
    }

    public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain) throws ServletException, IOException {
        System.out.println("FilterDemo7执行了。。。。");
        chain.doFilter(req, resp);
        System.out.println("FilterDemo7回来了。。。。");
    }

    public void init(FilterConfig config) throws ServletException {

    }

}
```

  

##### 过滤器优先级

> 在一个Web应用中，可以开发编写多个Filter，这些Filter组合起来称之为一个Filter链。  
> 优先级：
> 
> -   如果为注解的话，是按照类全名称的字符串顺序决定作用顺序
> -   如果web.xml，按照 filter-mapping注册顺序，从上往下
> -   web.xml配置高于注解方式
> -   如果注解和web.xml同时配置，会创建多个过滤器对象，造成过滤多次。

  

#### 过滤器典型应用

##### 过滤器解决编码

```java
package com.tuling.filter;

import javax.servlet.*;
import javax.servlet.annotation.WebFilter;
import java.io.IOException;
@WebFilter(value = "/*")
public class EncodingFilter implements Filter {
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {

    }

    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        //统一处理请求和响应的乱码
        servletRequest.setCharacterEncoding("UTF-8");
        servletResponse.setContentType("text/html;charset=utf-8");

        filterChain.doFilter(servletRequest,servletResponse);
    }

    @Override
    public void destroy() {

    }
}
```

  

  

### Listener：监听器

-   概念：web的三大组件之一。

-   事件监听机制
-   事件 ：一件事情
-   事件源 ：事件发生的地方
-   监听器 ：一个对象
-   注册监听：将事件、事件源、监听器绑定在一起。 当事件源上发生某个事件后，执行监听器代码

-   ServletContextListener:监听ServletContext对象的创建和销毁

-   方法：
-   void contextDestroyed(ServletContextEvent sce) ：ServletContext对象被销毁之前会调用该方法
-   void contextInitialized(ServletContextEvent sce) ：ServletContext对象创建后会调用该方法

-   步骤：

1.  定义一个类，实现ServletContextListener接口
2.  复写方法
3.  配置
4.  web.xml

```xml
<!--配置监听器
       -->
       <listener>
              <listener-class>listener.ContextLoaderListener</listener-class>
       </listener>

       <!--指定初始化的参数-->
       <context-param>
              <param-name>contextLoadConfig</param-name>
              <param-value>/WEB-INF/classes/applicationContext.xml</param-value>
       </context-param>
```

  

-   指定初始化参数

  

2.  注解：

-   [@WebListener](/WebListener )

  

```java
package listener;

import javax.servlet.ServletContext;
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

/**
 * 监听器
 */
public class ContextLoaderListener implements ServletContextListener {
    /**
     * 监听ServletContext对象的创建。ServletContext对象服务器启动后自动创建
     * 在服务器启动后，自动调用
     * @param servletContextEvent
     */
    @Override
    public void contextInitialized(ServletContextEvent servletContextEvent) {

        //加载资源
        //1,获取ServletContext对象
        ServletContext servletContext = servletContextEvent.getServletContext();
        //2,加载资源文件
        String contextLoadConfig = servletContext.getInitParameter("contextLoadConfig");
        System.out.println("contextLoadConfig:"+contextLoadConfig);

        System.out.println("ServletContext对象呗创建了。。。");
    }

    /**
     * 在服务器关闭后，ServletContext对象被销毁。当服务器正常关闭后，该方法被调用
     * @param servletContextEvent
     */
    @Override
    public void contextDestroyed(ServletContextEvent servletContextEvent) {
        System.out.println("ServletContext对象呗销毁了。。。");
    }
}
```