## 一、Request对象

> 在Servlet中用来处理客户端请求需要用doGet或doPost方法的request对象

![request对象.png](assets/Request和Response-1.png)

  

  

**request对象和response对象的原理**

1.  request和response对象是由服务器创建的。我们来使用它们
2.  request对象是来获取请求消息，response对象是来设置响应消息

  

**request对象继承体系结构**

  

```java
ServletRequest		--	接口
 |	继承
 HttpServletRequest	-- 接口
 |	实现
 org.apache.catalina.connector.RequestFacade 类(tomcat)
```

  

### 1.1 HTTP请求报文

  

> 当浏览器向Web服务器发出请求时，它向服务器传递了一个数据块，也就是请求信息（请求报文），HTTP请求信息由4部分组成：  
> 1、请求行 请求方法/地址 URI协议/版本  
> 2、请求头(Request Header)  
> 3、空行  
> 4、请求正文

![请求报文.png](assets/Request和Response-2.png)

##### 1.1.1 get和post区别

> get请求
> 
> -   get提交的数据会放在URL之后，以?分割URL和传输数据，参数之间以&相连
> -   get方式明文传递，数据量小，不安全
> -   效率高，浏览器默认请求方式为GET请求
> -   对应的Servlet的方法是doGet
> 
> post请求
> 
> -   post方法是把提交的数据放在HTTP包的Body中
> -   密文传递数据，数据量大，安全
> -   效率相对没有GET高
> -   对应的Servlet的方法是doPost

  

##### 1.1.2 常见的请求头

> 下面是一些最常见的请求头：
> 
> Accept：浏览器可接受的MIME类型。  
> Accept - Charset：浏览器可接受的字符集。  
> Accept - Encoding：浏览器能够进行解码的数据编码方式，比如gzip。Servlet能够向支持gzip的浏览器返回经gzip编码的HTML页面。许多情形下这可以减少5到10倍的下载时间。  
> Accept - Language：浏览器所希望的语言种类，当服务器能够提供一种以上的语言版本时要用到。  
> Authorization：授权信息，通常出现在对服务器发送的WWW - Authenticate头的应答中。  
> Connection：表示是否需要持久连接。如果Servlet看到这里的值为“Keep - Alive”，或者看到请求使用的是HTTP 1.1（HTTP 1.1默认进行持久连接），它就可以利用持久连接的优点，当页面包含多个元素时（例如Applet，图片），显著地减少下载所需要的时间。要实现这一点，Servlet需要在应答中发送一个Content - Length头，最简单的实现方法是：先把内容写入ByteArrayOutputStream，然后在正式写出内容之前计算它的大小。  
> Content - Length：表示请求消息正文的长度。  
> Cookie：这是最重要的请求头信息之一，参见后面《Cookie处理》一章中的讨论。  
> From：请求发送者的email地址，由一些特殊的Web客户程序使用，浏览器不会用到它。  
> Host：初始URL中的主机和端口。  
> If - Modified - Since：只有当所请求的内容在指定的日期之后又经过修改才返回它，否则返回304“Not Modified”应答。  
> Pragma：指定“no - cache”值表示服务器必须返回一个刷新后的文档，即使它是代理服务器而且已经有了页面的本地拷贝。  
> Referer：包含一个URL，用户从该URL代表的页面出发访问当前请求的页面。  
> User - Agent：浏览器类型，如果Servlet返回的内容与浏览器类型有关则该值非常有用。  
> UA - Pixels，UA - Color，UA - OS，UA - CPU：由某些版本的IE浏览器所发送的非标准的请求头，表示屏幕大小、颜色深度、操作系统和CPU类型。  
> [https://blog.csdn.net/kfanning/article/details/6062118/](https://blog.csdn.net/kfanning/article/details/6062118/)

  

### 1.2 request功能

获取请求消息数据：

#### 1.2.1 获取请求行数据

-   `GET /day21/demo1?name=zhangsan` 
-   方法：

1.  获取请求方式 ：GET

-   `String getMethod()`

2.  **获取虚拟目录**：`/day21`

-   `String getContextPath()`

3.  获取Servlet路径: `/demo1`

-   `String getServletPath()`

4.  获取get方式请求参数：`name=zhangsan`

-   `String getQueryString()`

5.  **获取请求URI**：`/day21/demo1`

-   `String getRequestURI(): /day21/demo1`
-   `StringBuffer getRequestURL() :http://localhost/day21/demo1`
-   URL:统一资源定位符 ：`http://localhost/day21/demo1` 中华人民共和国
-   URI：统一资源标识符 :`/day21/demo1` 共和国

6.  获取协议及版本：HTTP/1.1

-   `String getProtocol()`

7.  获取客户机的IP地址：

-   `String getRemoteAddr()`

  

```java
@WebServlet("/requestDemo1")
public class RequestDemo1 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
            /*
            1. 获取请求方式 ：GET
            - String getMethod()

            2. 获取虚拟目录：/day21

            - String getContextPath()

            3. 获取Servlet路径: /demo1

            - String getServletPath()

            4. 获取get方式请求参数：name=zhangsan

            - String getQueryString()

            5. 获取请求URI：/day21/demo1

            - String getRequestURI():		/day21/demo1
            - StringBuffer getRequestURL()  :http://localhost/day21/demo1
            - URL:统一资源定位符 ：http://localhost/day21/demo1	中华人民共和国
            - URI：统一资源标识符 :/day21/demo1					共和国

            6. 获取协议及版本：HTTP/1.1

            - String getProtocol()

            7. 获取客户机的IP地址：

            - String getRemoteAddr()

             */
        // 1. 获取请求方式 ：GET
        String method = request.getMethod();
        System.out.println("method:"+method);

        // 2. 获取虚拟目录：/day21
        String contextPath = request.getContextPath();
        System.out.println("contextPath:"+contextPath);
        //3. 获取Servlet路径: /demo1
        String servletPath = request.getServletPath();
        System.out.println("servletPath:"+servletPath);
        //4. 获取get方式请求参数：name=zhangsan
        String queryString = request.getQueryString();
        System.out.println("queryString:"+queryString);
        //5. 获取请求URI：/day21/demo1
        String requestURI = request.getRequestURI();
        System.out.println("requestURI:"+requestURI);
        //
        StringBuffer requestURL = request.getRequestURL();
        System.out.println("requestURL:"+requestURL);
        //6. 获取协议及版本：HTTP/1.1
        String protocol = request.getProtocol();
        System.out.println("protocol:"+protocol);
        //7. 获取客户机的IP地址：
        String remoteAddr = request.getRemoteAddr();
        System.out.println("remoteAddr:"+remoteAddr);

    }
}
```

  

#### 1.2.2 获取请求头数据

-   方法：
-   `String getHeader(String name)`:通过请求头的名称获取请求头的值
-   `Enumeration<String> getHeaderNames()`:获取所有的请求头名称

  

```java
@WebServlet("/requestDemo2")
public class RequestDemo2 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
            /*
            - String getHeader(String name):通过请求头的名称获取请求头的值
            - Enumeration<String> getHeaderNames():获取所有的请求头名称

             */

        //Enumeration<String> getHeaderNames():获取所有的请求头名称
        Enumeration<String> headerNames = request.getHeaderNames();
        while(headerNames.hasMoreElements()){
            String name = headerNames.nextElement();
            String header = request.getHeader(name);
            System.out.println(name+"---->"+header);
        }
        System.out.println("------------------------------");

    }
}
```

  

```java
@WebServlet("/requestDemo3")
public class RequestDemo3 extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        String agent = req.getHeader("user-agent");
        if(agent.contains("Chrome")){
            System.out.println("访问的是谷歌浏览器。。。。");
        }else if(agent.contains("Firefox")){
            System.out.println("访问的是火狐浏览器。。。。");
        }

        System.out.println("---------------------");

    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

    }
}
```

  

#### 1.2.3 获取请求体数据【了解】

-   请求体：只有POST请求方式，才有请求体，在请求体中封装了POST请求的请求参数
-   步骤：

  

1.  获取流对象

-   `BufferedReader getReader()`：获取字符输入流，只能操作字符数据
-   `ServletInputStream getInputStream()`：获取字节输入流，可以操作所有类型数据

  

2.  再从流对象中拿数据

```java
 @WebServlet("/requestDemo")
public class RequestDemo extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        //1，获取字符输入流
        BufferedReader br = req.getReader();
        //2,读取字符流的内容
        String line=null;
        while((line=br.readLine())!=null){
            System.out.println(line);
        }
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        this.doGet(req,resp);
    }
}
```

  

#### 1.2.4 通用方法（重点）

##### 获取请求参数

1.  获取请求参数通用方式：不论get还是post请求方式都可以使用下列方法来获取请求参数

1.  `String getParameter(String name)`:根据参数名称获取参数值    `username=zs&password=123`
2.  `String[] getParameterValues(String name)`:根据参数名称获取参数值的数组  `hobby=xx&hobby=game`
3.  `Enumeration<String> getParameterNames()`:获取所有请求的参数名称
4.  `Map<String,String[]> getParameterMap()`:获取所有参数的map集合

  

```java
@WebServlet("/requestDemo4")
public class RequestDemo4 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        /*
        1. String getParameter(String name):根据参数名称获取参数值    username=zs&password=123
        2. String[] getParameterValues(String name):根据参数名称获取参数值的数组  hobby=xx&hobby=game
        3. Enumeration<String> getParameterNames():获取所有请求的参数名称
        4. Map<String,String[]> getParameterMap():获取所有参数的map集合

         */
        // 1. String getParameter(String name):根据参数名称获取参数值    username=zs&password=123
        String username = request.getParameter("username");
        System.out.println("通过post方式提交，获取参数：");
        System.out.println("username:"+username);
        System.out.println("-----------------------");
        // 2. String[] getParameterValues(String name):根据参数名称获取参数值的数组  hobby=xx&hobby=game
        String[] hobbies = request.getParameterValues("hobby");
        for(String hobby:hobbies){
            System.out.println(hobby);
        }
        System.out.println("-----------------------");
        //3. Enumeration<String> getParameterNames():获取所有请求的参数名称
        Enumeration<String> parameterNames = request.getParameterNames();
        while (parameterNames.hasMoreElements()){
            String name = parameterNames.nextElement();
            String value = request.getParameter(name);
            System.out.println(name+"---->"+value);
        }
        System.out.println("-----------------------");
        //4. Map<String,String[]> getParameterMap():获取所有参数的map集合
        Map<String, String[]> parameterMap = request.getParameterMap();
        //获取所有的参数名
        Set<String> keySet = parameterMap.keySet();
        for(String name:keySet){
            String[] values = parameterMap.get(name);
            for(String value:values){
                System.out.println(name+":"+value);
            }
        }

        System.out.println("-----------------------");
        System.out.println("测试一下。。。");
        System.out.println("测试一下。。。");

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        //
//        String username = request.getParameter("username");
//        System.out.println("通过get方式提交，获取参数：");
//        System.out.println("username:"+username);

        this.doPost(request,response);
    }
}
```

  

##### 请求转发

2\. 请求转发：一种在服务器内部的资源跳转方式

1.  步骤：

1.  通过request对象获取请求转发器对象：`RequestDispatcher getRequestDispatcher(String path)`
2.  使用`RequestDispatcher`对象来进行转发：`forward(ServletRequest request, ServletResponse response)`

2.  特点：

1.  浏览器地址栏路径不发生变化
2.  只能转发到当前服务器内部资源中。
3.  **转发是一次请求**

```java

@WebServlet("/requestDemo5")
public class RequestDemo5 extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        System.out.println("这是/requestDemo5。。。");
         String username = req.getParameter("username");
        System.out.println("username:"+username);

        //将数据存储在request域中
        req.setAttribute("msg","hello,moto");
        System.out.println("接下来转发的请求。。。。");
        RequestDispatcher requestDispatcher = req.getRequestDispatcher("/requestDemo6");
        requestDispatcher.forward(req,resp);
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        this.doGet(req,resp);
    }
}
```

  

```java
@WebServlet("/requestDemo6")
public class RequestDemo6 extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        System.out.println("这是/requestDemo6。。。。");
        //可以获取到同一个请求参数
        String username = req.getParameter("username");
        System.out.println("username:"+username);

        //获取到request域中的数据
        Object msg = req.getAttribute("msg");
        System.out.println("msg:"+msg);
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        super.doPost(req, resp);
    }
}
```

  

###### 共享数据

-   域对象：一个有作用范围的对象，可以在范围内共享数据
-   request域：代表一次请求的范围，一般用于请求转发的多个资源中共享数据
-   方法：

  

1.  `void setAttribute(String name,Object obj)`:存储数据
2.  `Object getAttitude(String name)`:通过键获取值
3.  `void removeAttribute(String name)`:通过键移除键值对

  

##### 获取`ServletContext`

`ServletContext getServletContext()`

### 1.3 乱码问题

> 产生乱码是因为服务器和客户端沟通的编码不一致造成的，因此解决的办法是：在客户端和服务器之间设置一个统一的编码，之后就按照此编码进行数据的传输和接收

  

##### 1.3.1 get中文乱码

> 在Tomcat7及以下版本，客户端以UTF-8的编码传输数据到服务器端，而服务器端的request对象使用的是ISO8859-1这个字符编码来接收数据，服务器和客户端沟通的编码不一致因此才会产生中文乱码的。
> 
> -   解决办法：在接收到数据后，先获取request对象以ISO8859-1字符编码接收到的原始数据的字节数组，然后通过字节数组以指定的编码构建字符串，解决乱码问题。
> -   Tomcat8的版本中get方式不会出现乱码了，因为服务器对url的编码格式可以进行自动转换。

  

```java
/**
 * Servlet implementation class HelloServlet
 * 演示Servlet的GET请求,中文乱码的问题
 * 
 */
@WebServlet("/GETServlet")
public class GetServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		//获取表单提交的姓名
		String name=request.getParameter("name");
		name=new String(name.getBytes("ISO8859-1"),"UTF-8");
		//获取年龄
		String age=request.getParameter("age");
		//服务端输出打印
		System.out.println(request.getRemoteAddr()+"发来信息：姓名："+name+"---->年龄："+age);
	}
	
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
	}
}
```

  

##### 1.3.2 post中文乱码

> 由于客户端是以UTF-8字符编码将表单数据传输到服务器端的，因此服务器也需要设置以UTF-8字符编码进行接收。
> 
> -   解决方案：使用从ServletRequest接口继承而来的setCharacterEncoding(charset)方法进行统一的编码设置。

  

```java
/**
 * Servlet implementation class HelloServlet
 * 演示Servlet的GET请求,中文乱码的问题
 * 
 */
@WebServlet("/GETServlet")
public class GetServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;
    
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		//设置请求参数的编码格式--对GET无效
        request.setCharacterEncoding("UTF-8");
		//获取表单提交的信息
		String name=request.getParameter("msg");
		//服务端输出打印
		System.out.println(request.getRemoteAddr()+"发来信息："+msg);
	}
}
```

  

## 二、Response对象

> response对象用于响应客户请求并向客户端输出信息。

![response对象.png](assets/Request和Response-3.png)

### 2.1 HTTP响应报文

> HTTP响应报文与HTTP请求报文相似，HTTP响应也由4个部分组成：  
> 1、状态行  
> 2、响应头(Response Header)  
> 3、空行  
> 4、响应正文

![响应报文.png](assets/Request和Response-4.png)

##### 2.1.1 常见状态码

| 状态代码 | 状态描述 | 说明 |
| --- | --- | --- |
| 200 | OK | 客户端请求成功 |
| 302 | Found | 临时重定向 |
| 403 | Forbidden | 服务器收到请求，但是拒绝提供服务。服务器通常会在响应正文中给出不提供服务的原因 |
| 404 | Not Found | 请求的资源不存在，例如，输入了错误的URL。 |
| 500 | Internal Server Error | 服务器发生不可预期的错误，导致无法完成客户端的请求。 |

  

> 示例：

```java
@WebServlet("/responseDemo1")
public class ResponseDemo1 extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        int i = 10/0;
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

    }
}
```

  

### 2.2 功能：设置响应消息

1.  设置响应行

1.  格式：HTTP/1.1 200 ok
2.  设置状态码：setStatus(int sc)

2.  设置响应头：setHeader(String name, String value)
3.  设置响应体：  
    \* 使用步骤：  
    1\. 获取输出流  
    \* 字符输出流：PrintWriter getWriter()  
    \* 字节输出流：ServletOutputStream getOutputStream()

```plain
 2. 使用输出流，将数据输出到客户端浏览器
 
 * 案例：验证码
```

  

  

#### 2.2.1 完成重定向

  

-   重定向：资源跳转的方式  
    \* 代码实现：  
    //1. 设置状态码为302  
    response.setStatus(302);  
    [//2.设置响应头location](//2.xn--location-ot2ng66ap0on79gzp7a)  
    response.setHeader("location","/day22/responseDemo2");  
    //简单的重定向方法  
    response.sendRedirect("/day22/responseDemo2");
-   重定向的特点:redirect

  

1.  地址栏发生变化
2.  重定向可以访问其他站点(服务器)的资源
3.  重定向是两次请求。不能使用request对象来共享数据

  

```java
@WebServlet("/responseDemo2")
public class ResponseDemo2 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        System.out.println("responseDemo2...........");

        //重定向步骤
//        //1,设置状态码302
//        response.setStatus(302);
//        //设置响应头
//        response.setHeader("location","/responseDemo3");

        response.sendRedirect("/responseDemo3");

        //重定向可以访问其他站点的资源
        //response.sendRedirect("https://www.baidu.com");

        //request域设置数据
        request.setAttribute("msg","this is request resource");

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        this.doPost(request,response);
    }
}
```

  

```java
@WebServlet("/responseDemo3")
public class ResponseDemo3 extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
//        System.out.println("/responseDemo3.....");

        System.out.println("this is sendRedirect方法===/responseDemo3.....");

        Object msg = request.getAttribute("msg");
        System.out.println("msg:"+msg);

    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        this.doPost(request,response);
    }
}
```

  

#### 2.2.2  服务器输出字符数据到浏览器

-   步骤：

1.  获取字符输出流
2.  输出数据

```java
@WebServlet("/responseDemo5")
public class ResponseDemo5_ContentType extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        //resp.setCharacterEncoding("GBK");//获取流之前，设置流的默认编码是GBK
        //告诉浏览器服务器发送的消息体的数据的编码
        //resp.setHeader("content-type","text/html;charset=utf-8");
        //简化形式
        resp.setContentType("text/html;charset=utf-8");
        
        PrintWriter writer = resp.getWriter();
//        writer.println("hello,response!!");
        //乱码的原因是：
        //默认的响应的编码是iso-8859-1,浏览器默认的解析编码是GBK
        writer.println("你好,response!!");
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

    }
}
```

  

#### 2.2.3  服务器输出字节数据到浏览器

-   步骤：

1.  获取字节输出流  
    //字节流输出  
    `ServletOutputStream outputStream = resp.getOutputStream();`
2.  输出数据  
    `outputStream.write("你好".getBytes("utf-8"));`

##### 2.2.4  解决输出中文乱码

> -   设置服务器端响应的编码格式
> -   设置客户端响应内容的头内容的文件类型及编码格式

```java
response.setCharacterEncoding("utf-8");//设置响应编码格式为utf-8
response.setHeader("Content-type","text/html;charset=UTF-8");
```

  

-   不推荐

  

> 同时设置服务端的编码格式和客户端响应的文件类型及响应时的编码格式

```java
response.setContentType("text/html;charset=UTF-8");
```

  

-   推荐

## 三、 转发与重定向

---

### 3.1 转发

> 转发的作用在服务器端，将请求发送给服务器上的其他资源，以共同完成一次请求的处理。

  

##### 3.1.1 页面跳转

> 在调用业务逻辑的Servlet中，编写以下代码
> 
> -   request.getRequestDispatcher("/目标URL-pattern").forward(request, response);

![forward.png](assets/Request和Response-5.png)

  

-   使用forward跳转时，是在服务器内部跳转，地址栏不发生变化，属于同一次请求

  

##### 3.1.2 数据传递

> forward表示一次请求，是在服务器内部跳转，可以共享同一次request作用域中的数据
> 
> -   request作用域：拥有存储数据的空间，作用范围是一次请求有效(一次请求可以经过多次转发)
> 
> -   可以将数据存入request后，在一次请求过程中的任何位置进行获取
> -   可传递任何数据(基本数据类型、对象、数组、集合等)
> 
> -   存数据：request.setAttribute(key,value);
> 
> -   以键值对形式存储在request作用域中。key为String类型，value为Object类型
> 
> -   取数据：request.getAttribute(key);
> 
> -   通过String类型的key访问Object类型的value

  

##### 3.1.3 转发特点

  

> -   转发是服务器行为
> -   转发是浏览器只做了一次访问请求
> -   转发浏览器地址不变
> -   转发两次跳转之间传输的信息不会丢失，所以可以通过request进行数据的传递、
> -   转发只能将请求转发给同一个Web应用中的组件

  

### 3.2 重定向

> 重定向作用在客户端，客户端将请求发送给服务器后，服务器响应给客户端一个新的请求地址，客户端重新发送新请求。

  

##### 3.2.1 页面跳转

> 在调用业务逻辑的Servlet中，编写以下代码
> 
> -   response.sendRedirect("目标URI");

  

-   URI:统一资源标识符(Uniform Resource Identifier)，用来表示服务器中定位一个资源，资源在web项目中的路径(/project/source)

![redirect.png](assets/Request和Response-6.png)

  

-   使用redirect跳转时，是在客户端跳转，地址栏发生变化，属于多次请求

  

##### 3.2.2 数据传递

> sendRedirect跳转时，地址栏改变，代表客户端重新发送的请求。属于两次请求
> 
> -   response没有作用域，两次request请求中的数据无法共享
> -   传递数据：通过URI的拼接进行数据传递("/WebProject/b?username=tom");
> -   获取数据：request.getParameter("username");

  

##### 3.2.3 重定向特点

> -   重定向是客户端行为。
> -   重定向是浏览器做了至少两次的访问请求。
> -   重定向浏览器地址改变。
> -   重定向两次跳转之间传输的信息会丢失（request范围）。
> -   重定向可以指向任何的资源，包括当前应用程序中的其他资源、同一个站点上的其他应用程序中的资源、其他站点的资源。

  

### 3.3 转发、重定向总结

> 当两个Servlet需要传递数据时，选择forward转发。不建议使用sendRedirect进行传递