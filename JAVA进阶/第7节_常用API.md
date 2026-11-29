# 1.1API概述

  

-   什么是API  
    API (Application Programming Interface) ：应用程序编程接口
-   java中的API  
    指的就是 JDK 中提供的各种功能的 Java类，这些类将底层的实现封装了起来，我们不需要关心这些类是如何实现的，只需要学习这些类如何使用即可，我们可以通过帮助文档来学习这些API如何使用。

  

### 1.2如何使用API帮助文档

  

-   打开帮助文档

  

![01.png](assets/第7节_常用API-1.png)

  

-   找到索引选项卡中的输入框

  

![02.png](assets/第7节_常用API-2.png)

  

-   在输入框中输入Random

  

![03.png](assets/第7节_常用API-3.png)

  

-   看类在哪个包下

  

![04.png](assets/第7节_常用API-4.png)

  

-   看类的描述

  

![05.png](assets/第7节_常用API-5.png)

  

-   看构造方法

  

![06.png](assets/第7节_常用API-6.png)

  

-   看成员方法

  

![07.png](assets/第7节_常用API-7.png)

  

# 2.String类

### 2.1String类概述

  

String 类代表字符串，Java 程序中的所有字符串文字（例如“abc”）都被实现为此类的实例。也就是说，Java 程序中所有的双引号字符串，都是 String 类的对象。String 类在 java.lang 包下，所以使用的时候不需要导包！

### 2.2String类的特点

  

-   字符串不可变，它们的值在创建后不能被更改
-   虽然 String 的值是不可变的，但是它们可以被共享
-   字符串效果上相当于字符数组( char[] )，但是底层原理是字节数组( byte[] )

### 2.3String类的构造方法

  

-   常用的构造方法

| 方法名 | 说明 |
| --- | --- |
| public   String() | 创建一个空白字符串对象，不含有任何内容 |
| public   String(char[] chs) | 根据字符数组的内容，来创建字符串对象 |
| public   String(byte[] bys) | 根据字节数组的内容，来创建字符串对象 |
| String s =   “abc”; | 直接赋值的方式创建字符串对象，内容就是abc |

-   示例代码

```java
public class StringDemo01 {
    public static void main(String[] args) {
        //public String()：创建一个空白字符串对象，不含有任何内容
        String s1 = new String();
        System.out.println("s1:" + s1);

        //public String(char[] chs)：根据字符数组的内容，来创建字符串对象
        char[] chs = {'a', 'b', 'c'};
        String s2 = new String(chs);
        System.out.println("s2:" + s2);

        //public String(byte[] bys)：根据字节数组的内容，来创建字符串对象
        byte[] bys = {97, 98, 99};
        String s3 = new String(bys);
        System.out.println("s3:" + s3);

        //String s = “abc”;	直接赋值的方式创建字符串对象，内容就是abc
        String s4 = "abc";
        System.out.println("s4:" + s4);
    }
}
```

  

### 2.4创建字符串对象两种方式的区别

  

-   通过构造方法创建  
    通过 new 创建的字符串对象，每一次 new 都会申请一个内存空间，虽然内容相同，但是地址值不同
-   直接赋值方式创建  
    以“”方式给出的字符串，只要字符序列相同(顺序和大小写)，无论在程序代码中出现几次，JVM 都只会建立一个 String 对象，并在字符串池中维护

  

### 2.5字符串的比较

  

#### 2.5.1==号的作用

  

-   比较基本数据类型：比较的是具体的值
-   比较引用数据类型：比较的是对象地址值

  

#### 2.5.2equals方法的作用

  

-   方法介绍

```java
public boolean equals(String s)     比较两个字符串内容是否相同、区分大小写
```

-   示例代码

```java
public class StringDemo02 {
    public static void main(String[] args) {
        //构造方法的方式得到对象
        char[] chs = {'a', 'b', 'c'};
        String s1 = new String(chs);
        String s2 = new String(chs);

        //直接赋值的方式得到对象
        String s3 = "abc";
        String s4 = "abc";

        //比较字符串对象地址是否相同
        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s3 == s4);
        System.out.println("--------");

        //比较字符串内容是否相同
        System.out.println(s1.equals(s2));
        System.out.println(s1.equals(s3));
        System.out.println(s3.equals(s4));
    }
}
```

### 2.6帮助文档查看String常用方法

| 方法名 | 说明 |
| --- | --- |
| public boolean   equals(Object anObject) | 比较字符串的内容，严格区分大小写(用户名和密码) |
| public char charAt(int   index) | 返回指定索引处的 char 值 |
| public int   length() | 返回此字符串的长度 |

# 3\. **StringBuilder类**

## 3.1 **StringBuilder概述与作用**

​StringBuilder是一个可变的字符串类，我们可以把它看成是一个对象容器。

**作用**：提高字符串的操作效率，如拼接、修改等。

​  

## 3.2 **StringBuilder常用方法**

| public StringBuilder append(任意类型) | 添加数据并返回StringBuilder对象本身 |
| --- | --- |
| public StringBuilder reverse() | 将对象的内容反转 |
| public int length() | 返回对象内容长度 |
| public String toString() | 通过toString()就可以实现把StringBuilder转换为String |

  

#   

# 4.Lambda表达式

## 4.1Lambda表达式概述

Lambda表达式是JDK 8开始后的一种新语法形式。

**作用：简化匿名内部类的代码写法。**

**Lambda表达式的简化格式：**

(匿名内部类被重写方法的形参列表) -> {  
被重写方法的方法体代码。  
}

注：-> 是语法形式，无实际含义

**注意：Lambda表达式只能简化函数式接口的匿名内部类的写法形式**

**什么是函数式接口？**

首先必须是接口、其次接口中有且仅有一个抽象方法的形式。

示例：

```java
public class LambdaDemo1 {
    
    public static void main(String[] args) { 
        goSwimming( new Swimming() {     
    @Override            
    public void swim() {             
        System.out.println("铁汁, 我们去游泳吧~");
    	}     
     } );  
}  
    
    public static void goSwimming(Swimming swimming) {
        swimming.swim(); 
    }

}

public class LambdaDemo1 {
    public static void main(String[] args) {
        goSwimming( () -> {
    	System.out.println("铁汁, 我们去游泳吧~") } );
    }
	public static void goSwimming(Swimming swimming) {
                swimming.swim();
    }
}
```

​  

```java
public static void main(String[] args) {
    Integer[] ages = {66, 33, 22, 55, 88};
    Arrays.sort(ages, new Comparator<Integer>(){
        @Override
        public int compare(Integer o1, Integer o2) {
            return o2 - o1;
        }    
    });
    System.out.println("内容:" + Arrays.toString(ages));
}

Arrays.sort(ages, (Integer o1, Integer o2) -> {
    return o2 - o1;
});

```

## 4.2 Lambda表达式省略语法

参数类型可以省略不写。

​如果只有一个参数，参数类型可以省略，同时()也可以省略。

​如果Lambda表达式的方法体代码只有一行代码。可以省略大括号不写,同时要省略分号！

如果Lambda表达式的方法体代码只有一行代码。可以省略大括号不写。此时，如果这行代码是return语句，必须省略return不写，同时也必须省略";"不写

示例：

```java
public class LambdaDemo3 {
    public static void main(String[] args) {
        Integer[] ages1 = {34, 12, 42, 23};

	 Arrays.sort(ages1, new Comparator<Integer>() {
           @Override
           public int compare(Integer o1, Integer o2) {
               return o2 - o1; //  降序
           }
       });

       Arrays.sort(ages1, (Integer o1, Integer o2) -> {
               return o2 - o1; //  降序
       });

       Arrays.sort(ages1, ( o1,  o2) -> {
           return o2 - o1; //  降序
       });

	Arrays.sort(ages1, ( o1,  o2 ) ->  o2 - o1 );

	       btn.addActionListener(new ActionListener() {
           @Override
           public void actionPerformed(ActionEvent e) {
               System.out.println("有人点我，点我，点我！！");
           }

    	       btn.addActionListener((ActionEvent e) -> {
               System.out.println("有人点我，点我，点我！！");
       });

       btn.addActionListener(( e) -> {
           System.out.println("有人点我，点我，点我！！");
       });

       btn.addActionListener( e -> {
           System.out.println("有人点我，点我，点我！！");
       });

        btn.addActionListener( e -> System.out.println("有人点我，点我，点我！！") );

        
    }
}

```

# 5.Stream流

## 5.1 Stream流概述

在Java 8中，得益于Lambda所带来的函数式编程， 引入了一个全新的Stream流概念。

**目的：用于简化集合和数组操作的API。**

**​**  

## 5.2 Stream流思想

![image.png](assets/第7节_常用API-8.png)

1.先得到集合或者数组的Stream流（想像成一根传送带）

2.将元素放上去

3.使用Stream 流的API进行操作元素

代码示例：

```java
public class StreamTest {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        Collections.addAll(names, "张三丰","张无忌","周芷若","赵敏","张强");
        System.out.println(names);
//
//        // 1、从集合中找出姓张的放到新集合
//        List<String> zhangList = new ArrayList<>();
//        for (String name : names) {
//            if(name.startsWith("张")){
//                zhangList.add(name);
//            }
//        }
//        System.out.println(zhangList);
//
//        // 2、找名称长度是3的姓名
//        List<String> zhangThreeList = new ArrayList<>();
//        for (String name : zhangList) {
//            if(name.length() == 3){
//                zhangThreeList.add(name);
//            }
//        }
//        System.out.println(zhangThreeList);

        // 3、使用Stream实现的
        names.stream().filter(s -> s.startsWith("张")).filter(s -> s.length() == 3).forEach(s -> System.out.println(s));
    }
}

```

## 5.3 Stream流三类方法

**1.获取Stream流**

创建一条流水线，将数据放到流水线上准备操作

**2.中间方法**

流水线上的操作，一次操作完毕，可以继续进行其他操作

**3.终结方法**

一个Stream流只能有一个终结方法，是流水线上的最后一个操作

​  

**Stream操作集合或者数组的第一步是先得到Stream流，然后才能使用流的功能。**

**集合获取Stream流的方式**

可以使用Collection接口中的默认方法stream()生成流：

| ******名称** | ******说明** |
| --- | --- |
| default Stream<E> stream() | 获取当前集合对象的Stream流 |

**数组获取Stream流的方式：**

| **名称** | **说明** |
| --- | --- |
| public static <T> Stream<T> stream(T[] array) | 获取当前数组的Stream流 |
| public static<T> Stream<T> of(T... values) | 获取当前数组/可变数据的Stream流 |

代码示例：

```java
public class StreamDemo02 {
    public static void main(String[] args) {
        /** --------------------Collection集合获取流-------------------------------   */
        Collection<String> list = new ArrayList<>();
        Stream<String> s =  list.stream();

        /** --------------------Map集合获取流-------------------------------   */
        Map<String, Integer> maps = new HashMap<>();
        // 键流
        Stream<String> keyStream = maps.keySet().stream();
        // 值流
        Stream<Integer> valueStream = maps.values().stream();
        // 键值对流（拿整体）
        Stream<Map.Entry<String,Integer>> keyAndValueStream =  maps.entrySet().stream();

        /** ---------------------数组获取流------------------------------   */
        String[] names = {"赵敏","小昭","灭绝","周芷若"};
        Stream<String> nameStream = Arrays.stream(names);
        Stream<String> nameStream2 = Stream.of(names);
    }
}

```

## 5.4 Stream流常用API

**Stream流的常用API(中间操作方法)**

| **名称** | **说明** |
| --- | --- |
| Stream<T> filter(Predicate<? super T> predicate) | 用于对流中的数据进行**过滤。** |
| Stream<T> limit(long maxSize) | 获取前几个元素 |
| Stream<T> skip(long n) | 跳过前几个元素 |
| Stream<T> distinct() | 去除流中重复的元素。依赖(hashCode和equals方法) |
| static <T> Stream<T> concat(Stream a, Stream b) | **合并**a和b两个流为一个流 |

**注意：**

​中间方法也称为非终结方法，调用完成后返回新的Stream流可以继续使用，支持链式编程。

​在Stream流中无法直接修改集合、数组中的数据。

​  

**Stream流常见的终结操作方法**

| **名称** | **说明** |
| --- | --- |
| void forEach(Consumer action) | 对此流的每个元素执行遍历操作 |
| long count() | 返回此流中的元素数 |

**注意：终结操作方法，调用完成后流就无法继续使用了，原因是不会返回Stream了。**

  

  

代码示例：

```java
/**
     Stream流的常用API
         forEach : 逐一处理(遍历)
         count：统计个数
            -- long count();
         filter : 过滤元素
            -- Stream<T> filter(Predicate<? super T> predicate)
         limit : 取前几个元素
         skip : 跳过前几个
         map : 加工方法
         concat : 合并流。
 */
public class StreamDemo03 {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("张无忌");
        list.add("周芷若");
        list.add("赵敏");
        list.add("张强");
        list.add("张三丰");
        list.add("张三丰");

        // Stream<T> filter(Predicate<? super T> predicate)
        list.stream().filter(s -> s.startsWith("张")).forEach(s -> System.out.println(s));

        long size = list.stream().filter(s -> s.length() == 3).count();
        System.out.println(size);

       // list.stream().filter(s -> s.startsWith("张")).limit(2).forEach(s -> System.out.println(s));
        list.stream().filter(s -> s.startsWith("张")).limit(2).forEach(System.out::println);

        list.stream().filter(s -> s.startsWith("张")).skip(2).forEach(System.out::println);

        // map加工方法: 第一个参数原材料  -> 第二个参数是加工后的结果。
        // 给集合元素的前面都加上一个：对象：
        list.stream().map(s -> "对象：" + s).forEach(a -> System.out.println(a));

        // 需求：把所有的名称 都加工成一个学生对象。
         list.stream().map(s -> new Student(s)).forEach(s -> System.out.println(s));
//        list.stream().map(Student::new).forEach(System.out::println); // 构造器引用  方法引用

        // 合并流。
        Stream<String> s1 = list.stream().filter(s -> s.startsWith("张"));
        Stream<String> s2 = Stream.of("java1", "java2");
        // public static <T> Stream<T> concat(Stream<? extends T> a, Stream<? extends T> b)
        Stream<String> s3 = Stream.concat(s1 , s2);
        s3.distinct().forEach(s -> System.out.println(s));
    }
}

```

## 5.6 Stream流的收集操作

**收集Stream流的含义**：就是把Stream流操作后的结果数据转回到集合或者数组中去。

​Stream流：方便操作集合/数组的**手段。**

集合/数组：才是开发中的**目的。**

**​**  

**Stream流的收集方法**

| **名称** | **说明** |
| --- | --- |
| R collect(Collector collector) | 开始收集Stream流，指定收集器 |

  

**Collectors工具类提供了具体的收集方式**

| **名称** | **说明** |
| --- | --- |
| public static <T> Collector toList() | 把元素收集到List集合中 |
| public static <T> Collector toSet() | 把元素收集到Set集合中 |
| public static Collector toMap(Function keyMapper , Function valueMapper) | 把元素收集到Map集合中 |

代码示例：

```java
public class StreamDemo05 {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("张无忌");
        list.add("周芷若");
        list.add("赵敏");
        list.add("张强");
        list.add("张三丰");
        list.add("张三丰");

        Stream<String> s1 = list.stream().filter(s -> s.startsWith("张"));
        List<String> zhangList = s1.collect(Collectors.toList()); // 可变集合
        zhangList.add("java1");
        System.out.println(zhangList);

//       List<String> list1 = s1.toList(); // 得到不可变集合
//       list1.add("java");
//       System.out.println(list1);

        // 注意注意注意：“流只能使用一次”
        Stream<String> s2 = list.stream().filter(s -> s.startsWith("张"));
        Set<String> zhangSet = s2.collect(Collectors.toSet());
        System.out.println(zhangSet);

        Stream<String> s3 = list.stream().filter(s -> s.startsWith("张"));
//         Object[] arrs = s3.toArray();
        String[] arrs = s3.toArray(String[]::new); // 可以不管，拓展一下思维！！
        System.out.println("Arrays数组内容：" + Arrays.toString(arrs));

    }
}

```