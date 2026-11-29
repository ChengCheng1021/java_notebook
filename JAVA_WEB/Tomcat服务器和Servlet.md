### 一、引言

---

#### 1.1 C/S架构和B/S架构

> C/S和B/S是软件发展过程中出现的两种软件架构方式。

  

#### 1.2 C/S架构（Client/Server 客户端/服务器）

> -   特点：必须在客户端安装特定软件
> -   优点：图形效果显示较好(如：3D游戏)
> -   缺点：服务器的软件和功能进行升级，客户端也必须升级、不利于维护
> -   常见的C/S程序：QQ、微信等

  

#### 1.3 B/S架构（Browser/Server 浏览器/服务器）

> -   特点：无需安装客户端，任何浏览器都可直接访问
> -   优点：涉及到功能的升级，只需要升级服务器端
> -   缺点：图形显示效果不如C/S架构
> -   需要通过HTTP协议访问

  

### 二 、服务器

---

#### 2.1 概念

##### 2.1.1 什么是Web

> Web(World Wide Web) 称为万维网，简单理解就是网站，它用来表示Internet主机上供外界访问的资源。
> 
> Internet上供外界访问的资源分为两大类
> 
> -   静态资源：指Web页面中供人们浏览的数据始终是不变的。(HTML、CSS)
> -   动态资源：指Web页面中供人们浏览的数据是由程序产生的，不同时间点，甚至不同设备访问Web页面看到的内容各不相同。（JSP/Servlet）
> -   在Java中，动态Web资源开发技术我们统称为Java Web。

  

##### 2.1.2 什么是Web服务器

> Web服务器是运行及发布Web应用的容器，只有将开发的Web项目放置到该容器中，才能使网络中的所有用户通过浏览器进行访问。

  

#### 2.2 常见服务器

> -   开源：OpenSource（1、开放源代码 2、免费）
> 
> -   Tomcat(主流Web服务器之一，适合初学者)
> -   jetty（淘宝，运行效率比Tomcat高）
> -   resin（新浪，所有开源服务器软件中，运行效率最高的）
> -   三者的用法从代码角度完全相同，只有在开启、关闭服务器软件时对应的命令稍有区别。掌握一个即掌握所有
> 
> -   收费
> 
> -   WebLogic（Oracle）
> -   WebSphere（IBM）
> -   提供相应的服务与支持，软件大，耗资源

  

#### 2.3 Tomcat服务器

> Tomcat是Apache 软件基金会（Apache Software Foundation）的Jakarta 项目中的一个核心项目，免费开源、并支持Servlet 和JSP 规范。目前Tomcat最新版本为9.0。
> 
> Tomcat 技术先进、性能稳定，深受Java 爱好者喜爱并得到了部分软件开发商的认可，成为目前比较流行的Web 应用服务器。

  

#### 2.4 Tomcat安装

##### 2.4.1 下载

> 官网下载([http://tomcat.apache.org/](http://tomcat.apache.org/)) Tomcat8.5解压缩版本

  

##### 2.4.2 解压安装

> 将Tomcat解压到一个没有特殊符号的目录中（一般纯英文即可）
> 
> 注意
> 
> -   不建议将服务器软件放在磁盘层次很多的文件夹
> -   不建议放在中文路径下

  

##### 2.4.3 Tomcat目录结构

| 文件夹 | 说明 | 备注 |
| --- | --- | --- |
| bin | 该目录下存放的是二进制可执行文件 | startup.bat启动Tomcat、shutdown.bat停止Tomcat |
| conf | 这是一个非常重要的目录，这个目录下有两个最为重要的文件server.xml和web.xml | server.xml：配置整个服务器信息。例如修改端口号，编码格式等。<br>web.xml：项目部署描述符文件，这个文件中注册了很多MIME类型，即文档类型。 |
| lib | Tomcat的类库，里面存放Tomcat运行所需要的jar文件。 |  |
| logs | 存放日志文件，记录了Tomcat启动和关闭的信息，如果启动Tomcat时有错误，异常也会记录在日志文件中。 |  |
| temp | Tomcat的临时文件，这个目录下的东西在停止Tomcat后删除。 |  |
| webapps | 存放web项目的目录，其中每个文件夹都是一个项目；其中ROOT是一个特殊的项目，在地址栏中没有给出项目目录时，对应的就是ROOT项目。 |  |
| work | 运行时生成的文件，最终运行的文件都在这里。 | 当客户端用户访问一个JSP文件时，Tomcat会通过JSP生成Java文件，然后再编译Java文件生成class文件，生成的java和class文件都会存放到这个目录下。 |

  

#### 2.5 Tomcat启动和停止

##### 2.5.1 启动

> 进入tomcat安装目录bin下，双击startup.bat 启动程序，出现如下界面

![005.png](assets/Tomcat服务器和Servlet-1.png)

##### 2.5.2 验证

  

> 打开浏览器，输入 [http://localhost:8080](http://localhost:8080)
> 
> 如果出现以下界面证明Tomcat启动成功。

  

![tomcat.png](assets/Tomcat服务器和Servlet-2.png)

##### 2.5.3 停止

> 双击shutdown.bat即可关闭Tomcat启动窗口。

  

  

##### 2.5.4 修改端口号

  

> Tomcat默认端口号为8080，可以通过conf/server.xml文件修改

  

```xml
 <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
```

-   注意：修改端口号需要重新启动Tomcat才能生效

  

#### 2.6 项目部署及访问静态资源

> Tomcat是Web服务器，我们的项目应用是部署在webapps下，然后通过特定的URL访问。

  

##### 2.6.1 创建项目

> -   在webapps中建立文件夹（项目应用），比如：myweb
> -   创建WEB-INF文件夹，用于存放项目的核心内容
> -   创建classes，用于存放.class文件
> -   创建lib，用于存放jar文件
> -   创建web.xml，项目配置文件（到ROOT项目下的WEB-INF复制即可）
> -   把网页hello.html复制到myweb文件夹中，与WEB-INF在同级目录

  

##### 2.6.2 URL访问资源

> 浏览器地址中输入URL：[http://localhost:8080/myweb/hello.html](http://localhost:8080/myweb/hello.html)

  

-   经验：URL主要有4部分组成：协议、主机、端口、资源路径

![url.png](assets/Tomcat服务器和Servlet-3.png)

  

##### 2.6.3 Tomcat响应流程图

![请求流程.png](assets/Tomcat服务器和Servlet-4.png)

  

#### 2.7 常见错误

##### 2.7.1 Tomcat控制台闪退

> 闪退问题是由于JAVA\_HOME配置导致的，检查JAVA\_HOME配置是否正确

  

### 三 、Servlet【`重点`】

---

#### 3.1 概念

> -   Servlet：Server Applet的简称，是服务器端的程序（代码、功能实现），可交互式的处理客户端发送到服务端的请求，并完成操作响应。
> -   动态网页技术
> -   JavaWeb程序开发的基础，JavaEE规范（一套接口）的一个组成部分。

  

> JavaEE：Java语言在企业级开发中使用的技术规范的总和，一共规定了13项大的规范
> 
> [https://blog.csdn.net/u012410733/article/details/72567195](https://blog.csdn.net/u012410733/article/details/72567195)

  

![Tomcat服务器响应客户请求过程.png](assets/Tomcat服务器和Servlet-5.png)

  

> -   Servlet就是一个接口，定义了Java类被浏览器访问到(tomcat识别)的规则。
> -   将来我们自定义一个类，实现Servlet接口，复写方法。

  

#### 3.2 快速入门

  

1.  创建JavaEE项目
2.  定义一个类，实现Servlet接口

  

-   public class ServletDemo1 implements Servlet

  

3.  实现接口中的抽象方法
4.  配置Servlet  
    在web.xml中配置：

  

```xml
<!--配置Servlet -->
	<servlet>
        <servlet-name>demo1</servlet-name>
        <servlet-class>com.tuling.part1.ServletDemo1</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>demo1</servlet-name>
        <url-pattern>/demo1</url-pattern>
    </servlet-mapping>
```

  

#### 3.3 执行原理

  

1.  当服务器接受到客户端浏览器的请求后，会解析请求URL路径，获取访问的Servlet的资源路径
2.  查找web.xml文件，是否有对应的标签体内容。
3.  如果有，则在找到对应的全类名
4.  tomcat会将字节码文件加载进内存，并且创建其对象
5.  调用其方法

![image.png](assets/Tomcat服务器和Servlet-6.png)

**​**  

  

#### 3.4 Servlet中的生命周期方法

  

```java
public class ServletDemo2 implements Servlet {
    /**
     * 初始化的方法，创建Servlet
     * @param servletConfig
     * @throws ServletException
     */
    @Override
    public void init(ServletConfig servletConfig) throws ServletException {
        System.out.println("这是 ServletDemo2 init().....");
    }

    /**
     * 获取ServletConfig对象
     * @return
     */
    @Override
    public ServletConfig getServletConfig() {
        return null;
    }

    /**
     * 提供服务
     * @param servletRequest
     * @param servletResponse
     * @throws ServletException
     * @throws IOException
     */
    @Override
    public void service(ServletRequest servletRequest, ServletResponse servletResponse) throws ServletException, IOException {
        System.out.println("service()........");
    }

    /**
     * 获取Servlet 信息，版本等等。。。
     * @return
     */
    @Override
    public String getServletInfo() {
        return null;
    }

    /**
     * 被销毁
     */
    @Override
    public void destroy() {
        System.out.println("destroy()......");
    }
}
```

  

##### 3.4.1 实例化

  

> 当用户第一次访问Servlet时，由容器调用Servlet的构造器创建具体的Servlet对象。也可以在容器启动之后立刻创建实例。使用如下代码可以设置Servlet是否在服务器启动时就创建。  
> 1
> 
> -   注意：只执行一次

  

##### 3.4.2 初始化

  

> 在初始化阶段，init()方法会被调用。这个方法在javax.servlet.Servlet接口中定义。其中，方法以一个ServletConfig类型的对象作为参数。
> 
> -   注意：init方法只被执行一次

  

##### 3.4.3 服务

  

> 当客户端有一个请求时，容器就会将请求ServletRequest与响应ServletResponse对象转给Servlet，以参数的形式传给service方法。
> 
> -   此方法会执行多次

  

##### 3.4.4 销毁

  

> 当Servlet容器停止或者重新启动都会引起销毁Servlet对象并调用destroy方法。
> 
> -   destroy方法执行一次

  

##### 3.4.5 Servlet执行流程

![Servlet声明周期.png](assets/Tomcat服务器和Servlet-7.png)

  

Servlet的生命周期可以被归纳为以下几步：  
　　（1） 装载Servlet，这一项操作一般是动态执行的。然而，Servlet通常会提供一个管理的选项，用于在Servlet启动时强制装载和初始化特定的Servlet　　（2） Server创建一个Servlet实例　　（3） Server调用Servlet的init方法　　（4） 一个客户端请求到达Server　　（5） Server创建一个请求对象　　（6） Server创建一个响应对象　　（7） Server激活Servlet的service方法，传递请求和响应对象作为参数　　（8） service方法获得关于请求对象的信息，处理请求，访问其他资源，获得需要的信息　　（9） service方法使用响应对象的方法。将响应传回Server，最终到达客户端。Service方法可能激活其他方法以处理请求。如doGet，doPost或其他程序员自己开发的方法　　（10） 对于更多的客户端请求，Server创建新的请求和响应对象，仍然激活此servlet的service方法，将这两个对象作为参数传递给它，如此重复以上的循环，但无需再次调用init方法，Servlet一般只初始化一次　　（11） 当Server不再需要Servlet时，比如当Server要关闭时，Server调用Servlet的destroy　　　　实例化-----》初始化-----》提供服务-----》销毁

  

```java
/**
 * Servlet implementation class LifeServlet
 * 演示Servlet的生命周期：
 * 1、实例化
 * 2、init:初始化
 * 3、service：服务
 * 4、destory：销毁
 */
@WebServlet("/lifeservlet")
public class LifeServlet extends HttpServlet {
    
    public LifeServlet() {
        super();
        System.out.println("1、完成了实例化");
    }
    @Override
    public void init() throws ServletException {
    	super.init();
    	System.out.println("2、完成了初始化");
    }

	
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		System.out.println("3、就绪中");
		response.getWriter().append("Served at: ").append(request.getContextPath());
	}

	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}
	
	@Override
	public void destroy() {
		super.destroy();
		System.out.println("4、销毁了");
	}
}
```

  

#### 3.6 常见错误

  

##### 3.6.1 500错误

  

> 服务端出现异常

![008.png](assets/Tomcat服务器和Servlet-8.png)

  

##### 3.6.2 404错误

  

> 访问资源不存在，出现404错误

![007.png](assets/Tomcat服务器和Servlet-9.png)

  

  

  

### 四、IDEA创建Web项目

---

####   

### 五、HTTP协议

---

#### 5.1 什么是HTTP

> 超文本传输协议（HTTP，HyperText Transfer Protocol)是互联网上应用最为广泛的一种网络协议,是一个基于请求与响应模式的、无状态的、应用层的协议，运行于TCP协议基础之上。

  

#### 5.2 HTTP协议特点

> -   支持客户端（浏览器）/服务器模式。
> -   简单快速：客户端只向服务器发送请求方法和路径，服务器即可响应数据，因而通信速度很快。请求方法常用的有GET、POST等。
> -   灵活：HTTP允许传输任意类型的数据，传输的数据类型由Content-Type标识。
> -   无连接：无连接指的是每次TCP连接只处理一个或多个请求，服务器处理完客户的请求后，即断开连接。采用这种方式可以节省传输时间。
> 
> -   HTTP1.0版本是一个请求响应之后，直接就断开了。称为短连接。
> -   HTTP1.1版本不是响应后直接就断开了，而是等几秒钟,这几秒钟之内有新的请求，那么还是通过之前的连接通道来收发消息，如果过了这几秒钟用户没有发送新的请求，就会断开连接。称为长连接。
> 
> -   无状态：HTTP协议是无状态协议。
> 
> -   无状态是指协议对于事务处理没有记忆能力。

  

#### 5.3 HTTP协议通信流程

> -   客户与服务器建立连接（三次握手）。
> -   客户向服务器发送请求。
> -   服务器接受请求，并根据请求返回相应的文件作为应答。
> -   客户与服务器关闭连接（四次挥手）。

![http.png](assets/Tomcat服务器和Servlet-10.png)

### 六、Servlet详解【`重点`】

---

#### 6.1 Servlet核心接口和类

> 在Servlet体系结构中，除了实现Servlet接口，还可以通过继承GenericServlet 或 HttpServlet类，完成编写。

  

##### 6.1.1 Servlet接口

> 在Servlet API中最重要的是Servlet接口，所有Servlet都会直接或间接的与该接口发生联系，或是直接实现该接口，或间接继承自实现了该接口的类。  
> 该接口包括以下五个方法：
> 
> -   init(ServletConfig config)
> -   ServletConfig getServletConfig()
> -   service(ServletRequest req,ServletResponse res)
> -   String getServletInfo()
> -   destroy( )

  

##### 6.1.2 GenericServlet抽象类

> GenericServlet 使编写 Servlet 变得更容易。它提供生命周期方法 init 和 destroy 的简单实现，要编写一般的 Servlet，只需重写抽象 service 方法即可。

  

##### 6.1.3 HttpServlet类

> HttpServlet是继承GenericServlet的基础上进一步的扩展。  
> 提供将要被子类化以创建适用于 Web 站点的 HTTP servlet 的抽象类。HttpServlet 的子类至少必须重写一个方法，该方法通常是以下这些方法之一：  
> doGet，如果 servlet 支持 HTTP GET 请求  
> doPost，用于 HTTP POST 请求  
> doPut，用于 HTTP PUT 请求  
> doDelete，用于 HTTP DELETE 请求

  

#### 6.2 Servlet两种创建方式

##### 6.2.1 实现接口Servlet

```java
/**
 * Servlet创建的第一种方式：实现接口Servlet
 * */
public class HelloServlet2 implements Servlet{

	@Override
	public void destroy() {
	}

	@Override
	public ServletConfig getServletConfig() {
		return null;
	}

	@Override
	public String getServletInfo() {
		return null;
	}

	@Override
	public void init(ServletConfig arg0) throws ServletException {
	}
	@Override
	public void service(ServletRequest request, ServletResponse response) throws ServletException, IOException {
		System.out.println("OK");
		response.getWriter().println("welcome use servlet");
	}
}
```

  

-   该方式比较麻烦，需要实现接口中所有方法。

  

##### 6.2.2 继承HttpServlet（推荐）

```java
/**
 * Servlet implementation class HelloServlet
 * Servlet的第二种创建方式，继承HttpServlet.也是开发中推荐的
 * 
 */
public class HelloServlet extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		response.getWriter().print("welcome use servlet");
	}
    
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}
}
```

  

##### 6.2.3 常见错误

> -   HTTP Status 404   资源找不到 。
> 
> -   第一种情况：地址书写错误。
> -   第二种情况：地址没有问题，把IDEA项目中out目录删除，然后重新运行。
> 
> -   Serlvet地址配置重复。both mapped to the url-pattern [/helloservlet] which is not permitted。
> -   Serlvet地址配置错误。比如没有写/  Invalid  [helloservlet2] in servlet mapping。

  

#### 6.3 Servlet两种配置方式

##### 6.3.1 使用web.xml（Servlet2.5之前使用）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd" version="3.1">
  <display-name>Web_Day11</display-name>
  <!--Servlet的第二种配置  -->
  <!--Servlet配置  -->
  <servlet>
  <!--名称  -->
    <servlet-name>hello2</servlet-name>
    <!--Servlet的全称类名  -->
    <servlet-class>com.tuling.web.servlet.HelloServlet</servlet-class>
    <!--启动的优先级，数字越小越先起作用  -->
    <load-on-startup>1</load-on-startup>
  </servlet>
  <!--映射配置  -->
  <servlet-mapping>
  <!--名称  -->
    <servlet-name>hello2</servlet-name>
    <!--资源的匹配规则：精确匹配  -->
    <url-pattern>/hello2</url-pattern>
  </servlet-mapping>
  <welcome-file-list>
    <welcome-file>login.html</welcome-file>
  </welcome-file-list>
</web-app>
```

  

##### 6.3.2 配置属性

```java
url-pattern定义匹配规则，取值说明：
精确匹配     /具体的名称		只有url路径是具体的名称的时候才会触发Servlet
后缀匹配     *.xxx		   只要是以xxx结尾的就匹配触发Servlet
通配符匹配   /* 			   匹配所有请求，包含服务器的所有资源

load-on-startup 
1元素标记容器是否应该在web应用程序启动的时候就加载这个servlet。
2它的值必须是一个整数，表示servlet被加载的先后顺序。
3如果该元素的值为负数或者没有设置，则容器会当Servlet被请求时再加载。
4如果值为正整数或者0时，表示容器在应用启动时就加载并初始化这个servlet，值越小，servlet的优先级越高，就越先被加载。值相同时，容器就会自己选择顺序来加载。
```

  

##### 6.3.3 使用注解 （Servlet3.0后支持，推荐）

```java
/**
 * Servlet implementation class HelloServlet
 * 演示Servlet注解式配置
 */
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
	
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		response.getWriter().print("OK");
	}
	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}
}
```

  

##### 6.3.4 @WebServlet注解常用属性

> -   name: Serlvet名字 （可选）
> -   value: 配置url路径,可以配置多个
> -   urlPatterns：配置url路径 ，和value作用一样，不能同时使用
> -   loadOnStartup:配置Servlet的创建的时机， 如果是0或者正数 启动程序时创建，如果是负数，则访问时创建。 数子越小优先级越高。

  

### 七、Servlet特性

---

#### 7.1 线程安全问题

> Servlet在访问之后，会执行实例化操作，创建一个Servlet对象。而我们Tomcat容器可以同时多个线程并发访问同一个Servlet，如果在方法中对成员变量做修改操作，就会有线程安全的问题。

  

#### 7.2 如何保证线程安全

> -   synchronized
> 
> -   将存在线程安全问题的代码放到同步代码块中
> 
> -   实现SingleThreadModel接口
> 
> -   servlet实现SingleThreadModel接口后，每个线程都会创建servlet实例，这样每个客户端请求就不存在共享资源的问题，但是servlet响应客户端请求的效率太低，所以已经淘汰。
> 
> -   尽可能使用局部变量（推荐）

  

```java
package com.tuling.servlet3;

import javax.servlet.ServletException;
import javax.servlet.SingleThreadModel;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

public class SafeServlet extends HttpServlet  implements SingleThreadModel {
     //private String message = "";

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        String message = "";
        //假设1、接收参数
        //2、调用业务逻辑 得到登录结果
        message = "登录成功";//登录失败！
        PrintWriter printWriter = resp.getWriter();
        printWriter.println(message);

    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        doGet(req,resp);
    }
}
```