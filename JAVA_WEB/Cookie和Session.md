### 一、状态管理

---

#### 1.1 现有问题

> -   HTTP协议是无状态的，不能保存每次提交的信息
> -   如果用户发来一个新的请求，服务器无法知道它是否与上次的请求有联系。
> -   对于那些需要多次提交数据才能完成的Web操作，比如登录来说，就成问题了。

  

#### 1.2 概念

> 会话：一次会话中包含多次请求和响应。(可以理解为生活中的谈话) 。一次会话：浏览器第一次给服务器资源发送请求，会话建立，直到有一方断开为止
> 
> 功能：在一次会话的范围内的多次请求间，共享数据
> 
> 将浏览器与web服务器之间多次交互当作一个整体来处理，并且将多次交互所涉及的数据（即状态）保存下来。

  

#### 1.3 状态管理分类

> -   客户端状态管理技术：将状态保存在客户端。代表性的是Cookie技术。
> -   服务器状态管理技术：将状态保存在服务器端。代表性的是session技术（服务器传递sessionID时需要使用Cookie的方式）

  

### 二、Cookie的使用

---

#### 2.1 什么是Cookie

> -   Cookie是在浏览器访问Web服务器的某个资源时，由Web服务器在HTTP响应消息头中附带传送给浏览器的一小段数据。
> -   一旦Web浏览器保存了某个Cookie，那么它在以后每次访问该Web服务器时，都应在HTTP请求头中将这个Cookie回传给Web服务器。
> -   一个Cookie主要由标识该信息的名称（name）和值（value）组成。

![cookie工作原理.png](assets/Cookie和Session-1.png)

#### 2.2 创建Cookie

```java
		//创建Cookie
		Cookie ck=new Cookie("code", code);
		ck.setPath("/webs");//设置Cookie的路径
		ck.setMaxAge(-1);//内存存储，取值有三种：>0有效期，单位秒；=0失效；<0内存存储,浏览器关闭 默认-1
		response.addCookie(ck);//添加到response对象中，响应时发送给客户端
        //注意：有效路径: 当前访问资源的上一级目录，不带主机名
```

  

-   chrome浏览器查看cookie信息：chrome://settings/content/cookies

  

#### 2.3 获取Cookie

```java
//获取所有的Cookie
Cookie[] cks=request.getCookies();
		//遍历Cookie
		for(Cookie ck:cks){
          //检索出自己的Cookie
			if(ck.getName().equals("code"))
			{
              //记录Cookie的值
				code=ck.getValue();
				break;
			}
		}
```

  

#### 2.4 修改Cookie

> 只需要保证Cookie的名和路径一致即可修改

  

```java
	//修改Cookie
    Cookie ck=new Cookie("code", code);
	/*
	cookie共享问题(了解)
    1. 假设在一个tomcat服务器中，部署了多个web项目，那么在这些web项目中cookie能不能共享？
        * 默认情况下cookie不能共享
        * setPath(String path):设置cookie的获取范围。默认情况下，设置当前的虚拟目录
        * 如果要共享，则可以将path设置为"/"

    2. 不同的tomcat服务器间cookie共享问题？
        *  setDomain(String path):如果设置一级域名相同，那么多个服务器之间cookie可以共享
        *  setDomain(".baidu.com"),那么tieba.baidu.com和news.baidu.com中cookie可以共享
	*/
    ck.setPath("/webs");//设置Cookie的路径
    ck.setMaxAge(-1);//内存存储，取值有三种：>0有效期，单位秒；=0失效；<0内存存储，浏览器关闭
    response.addCookie(ck);//让浏览器添加Cookie
```

  

-   注意：如果改变cookie的name和有效路径会新建cookie, 而改变cookie值、有效期会覆盖原有cookie

  

#### 2.5 快速入门

-   使用步骤：

1.  创建Cookie对象，绑定数据

-   new Cookie(String name, String value)

2.  发送Cookie对象

-   response.addCookie(Cookie cookie)

3.  获取Cookie，拿到数据

-   Cookie[]  request.getCookies()

> 示例1：

  

```java
@WebServlet("/cookieDemo1")
public class CookieDemo1 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        //1,创建Cookie对象
        Cookie cookie = new Cookie("msg","hello");

        //2,通过response发送Cookie对象
        response.addCookie(cookie);
    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        this.doPost(request, response);
    }
}
```

  

> 示例2：

```java
package com.qf.cookie;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.Cookie;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/cookieDemo2")
public class CookieDemo2 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        System.out.println("=========================");
        System.out.println("打印一下Cookie信息");
        //3，获取Cookie信息
        Cookie[] cookies = request.getCookies();
        if(cookies!=null){
            for(Cookie cookie:cookies){
                String name = cookie.getName();
                String value = cookie.getValue();
                System.out.println(name+":"+value);
            }
        }

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        this.doPost(request, response);
    }
}
```

  

> 示例3：

```java
@WebServlet("/cookieDemo4")
public class CookieDemo4 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        //
        Cookie cookie = new Cookie("msg","setMaxAge");

        //设置一下过期时间
        cookie.setMaxAge(30);//单位是:seconds

        response.addCookie(cookie);
    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        this.doPost(request, response);
    }
}
```

  

#### 2.6 实现原理

-   基于响应头set-cookie和请求头cookie实现  
    **演示cookie原理**

![image.png](assets/Cookie和Session-2.png)

#### 2.7 Cookie编码与解码

> Cookie默认不支持中文，只能包含ASCII字符，所以Cookie需要对Unicode字符进行编码，否则会出现乱码。
> 
> -   编码可以使用java.net.URLEncoder类的encode(String str,String encoding)方法
> -   解码使用java.net.URLDecoder类的decode(String str,String encoding)方法

  

> -   在tomcat 8 之前 cookie中不能直接存储中文数据。
> -   需要将中文数据转码---一般采用URL编码
> -   在tomcat 8 之后，cookie支持中文数据。特殊字符还是不支持，建议使用URL编码存储，URL解码解析

##### 2.7.1 创建带中文Cookie

```java
 // 使用中文的 Cookie. name 与 value 都使用 UTF-8 编码. 
    Cookie cookie = new Cookie(
        URLEncoder.encode("姓名", "UTF-8"), 
        URLEncoder.encode("邢捕头", "UTF-8"));
    // 发送到客户端   
    response.addCookie(cookie);
```

  

##### 2.7.2 读取带中文Cookie

```java
    if(request.getCookies() != null){
        for(Cookie cc : request.getCookies()){
            String cookieName = URLDecoder.decode(cc.getName(), "UTF-8");
            String cookieValue = URLDecoder.decode(cc.getValue(), "UTF-8");
            out.println(cookieName + "=");
            out.println(cookieValue + "; <br/>");
        }
    }
    else{
        out.println("Cookie 已经写入客户端. 请刷新页面. ");
    }
```

  

#### 2.8 Cookie优点和缺点

##### 2.8.1 优点

> -   可配置到期规则。
> -   简单性：Cookie 是一种基于文本的轻量结构，包含简单的键值对。
> -   数据持久性：Cookie默认在过期之前是可以一直存在客户端浏览器上的。

  

##### 2.8.2 缺点

> -   大小受到限制：大多数浏览器对 Cookie 的大小有 4K、8K字节的限制。
> -   用户配置为禁用：有些用户禁用了浏览器或客户端设备接收 Cookie 的能力，因此限制了这一功能。、
> -   潜在的安全风险：Cookie 可能会被篡改。会对安全性造成潜在风险或者导致依赖于Cookie 的应用程序失败。

  

### 三、Session对象【`重点`】

---

#### 3.1 Session概述

> -   Session用于记录用户的状态。Session指的是在一段时间内，单个客户端与Web服务器的一连串相关的交互过程。
> -   在一个Session中，客户可能会多次请求访问同一个资源，也有可能请求访问各种不同的服务器资源。

  

#### 3.2 Session原理

> -   服务器会为每一次会话分配一个Session对象
> -   同一个浏览器发起的多次请求，同属于一次会话(Session)
> -   首次使用到Session时，服务器会自动创建Session，并创建Cookie存储SessionId发送回客户端

-   注意：session是由服务端创建的。
-   Session的实现是依赖于Cookie的。  
    **演示Session原理**

  

#### 3.3 Session使用

> -   Session作用域：拥有存储数据的空间，作用范围是一次会话有效
> 
> -   一次会话是使用同一浏览器发送的多次请求。一旦浏览器关闭，则结束会话
> -   可以将数据存入Session中，在一次会话的任意位置进行获取
> -   可传递任何数据(基本数据类型、对象、集合、数组)

  

##### 3.3.1 获取Session

> session是服务器端自动创建的，通过request对象获取

```java
        //获取Session对象
		HttpSession session=request.getSession();
		System.out.println("Id："+session.getId());//唯一标记，
```

  

##### 3.3.2 Session保存数据

> setAttribute(属性名,Object)保存数据到session中

```java
	session.setAttribute("key",value);//以键值对形式存储在session作用域中。
```

  

##### 3.3.3 Session获取数据

> getAttribute(属性名);获取session中数据

```java
	session.getAttribute("key");//通过String类型的key访问Object类型的value
```

  

##### 3.3.4 Session移除数据

> removeAttribute(属性名);从session中删除数据

```java
	session.removeAttribute("key");//通过键移除session作用域中的值
```

  

#### 3.4 Session与Request应用区别

> -   request是一次请求有效，请求改变，则request改变
> -   session是一次会话有效，浏览器改变，则session改变

  

##### 3.4.1 Session应用

```java
package com.tuling.sessions;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;
import java.io.IOException;

@WebServlet(name = "SessionServlet",value = "/ss")
public class SessionServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        //1.通过request对象获取Session对象
        HttpSession session = request.getSession();

        //2.使用session保存数据
        session.setAttribute("username","gavin");
        request.setAttribute("password","123456");

        response.sendRedirect("/WebProject_war_exploded/getValue");
        System.out.println(session.getId());
    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        doPost(request,response);
    }
}
```

  

##### 3.4.2 GetValueServlet.java

```java
package com.tuling.sessions;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;
import java.io.IOException;

@WebServlet(name = "GetValueServlet",value = "/getValue")
public class GetValueServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        //1.通过request获取session对象
        HttpSession session = request.getSession();

        String password = (String)request.getAttribute("password");
        String s = (String) session.getAttribute("username");

        System.out.println("从session中获得了："+s);
        System.out.println("从reqeust中获得了："+password);

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        doPost(request,response);
    }
}
```

  

#### 3.5 Session的生命周期

> -   开始：第一次使用到Session的请求产生，则创建Session
> -   结束：
> 
> -   浏览器关闭，则失效
> -   Session超时，则失效
> 
> -   session.setMaxInactiveInterval(seconds);//设置最大有效时间(单位：秒)
> -   session默认失效时间 30分钟  
>     选择性配置修改  
>       
>     30
> 
> -   手工销毁，则失效
> 
> -   session.invalidate();//登录退出、注销

  

##### 3.5.1 Session失效

```java
	session.setMaxInactiveInterval(60*60);//设置session最大有效期为一小时

	session.invalidate();//手工销毁
```

####   

  

### 四、ServletContext对象【`重点`】

---

#### 4.1 ServletContext概述

> -   全局对象，也拥有作用域，对应一个Tomcat中的Web应用
> -   当Web服务器启动时，会为每一个Web应用程序创建一块共享的存储区域（ServletContext）。
> -   ServletContext在Web服务器启动时创建，服务器关闭时销毁。

  

#### 4.2 获取ServletContext对象

> -   GenericServlet提供了getServletContext()方法。（推荐） this.getServletContext();
> -   HttpServletRequest提供了getServletContext()方法。(推荐)
> -   HttpSession提供了getServletContext()方法。

  

#### 4.3 ServletContext作用

##### 4.3.1 获取项目真实路径

> 获取当前项目在服务器发布的真实路径

```java
String realpath=servletContext.getRealPath("/");
```

  

##### 4.3.2 获取项目上下文路径

> 获取当前项目上下文路径（应用程序名称）

```java
System.out.println(servletContext.getContextPath());//上下文路径（应用程序名称）
System.out.println(request.getContextPath());
```

  

##### 4.3.3 全局容器

> ServletContext拥有作用域，可以存储数据到全局容器中
> 
> -   存储数据：servletContext.setAttribute("name",value);
> -   获取数据：servletContext.getAttribute("name");
> -   移除数据：servletContext.removeAttribute("name");

  

#### 4.4 ServletContext特点

> -   唯一性: 一个应用对应一个ServletContext。
> -   生命周期: 只要容器不关闭或者应用不卸载，ServletContext就一直存在。

  

#### 4.5 ServletContext应用场景

> ServletContext统计当前项目访问次数

  

```java
package com.tuling.servlet;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class Servlet3
 */
@WebServlet("/servlet3")
public class Servlet3 extends HttpServlet {
	
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setCharacterEncoding("utf-8");
		response.setContentType("text/html;charset=utf-8");
		
		ServletContext application = request.getServletContext();
		Integer count=(Integer) application.getAttribute("count");
		if(count==null) {
			count=1;
			application.setAttribute("count", count);
		}else {
			count++;
			application.setAttribute("count", count);
		}
		
		PrintWriter out=response.getWriter();
		out.write("servlet共访问次数："+count);
		
	}

	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		doGet(request, response);
	}

}
```

  

#### 4.6 作用域总结

> -   HttpServletRequest：一次请求，请求响应之前有效
> -   HttpSession：一次会话开始，浏览器不关闭或不超时之前有效
> -   ServletContext：服务器启动开始，服务器停止之前有效