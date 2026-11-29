# 1.关键字和保留字

## 关键字

定义：被Java 语言赋予了特殊含义，用做专门用途的字符串（单词）

特点： 关键字中所有字母都为小写

| 用于定义数据类型的关键字 | class、interface、 enum 、byte 、short 、 int 、long、 float、 double、 char 、boolean、 void |
| --- | --- |
| 用于定义流程控制的关键字 | if 、else 、switch、 case、 default、 while 、do、 for 、break、 continue 、return |
| 用于定义访问权限修饰符的关键字 | private、 protected、 public |
| 用于定义类，函数，变量修饰符的关键字 | abstract 、final 、static 、synchronized |
| 用于定义类与类之间关系的关键字 | extends、 implements |
| 用于定义建立实例及引用实例，判断实例的关键字 | new 、this、 super、 instanceof |
| 用于异常处理的关键字 | try 、catch 、finally、 throw、 throws |
| 用于包的关键字 | package 、import |
| 其他修饰符关键字 | native 、strictfp、 transient 、volatile、 assert |
| 用于定义数据类型值的字面值 | true、 false、 null |

## 保留字

Java保留字：现有Java版本尚未使用，但以后版本可能会作为关键字使

用。自己命名标识符时要避免使用这些保留字

goto 、const

# 2.标识符

标识符 ：是指在程序中，我们自己定义内容。比如类的名字、方法的名字和变量的名字等等，都是标识符。

**定义合法标识符规则**：

标识符就是名称的意思，所有的名字都统称为标识符

Java 中经常要定义类、方法、变量等，在定义的时候需要给它们取名字，这些名字就是标识符

只有字母（区分大小写），下划线 (\_)，美元符号 ($) 和数字组成，长度不受限制

第一个字母不能是数字,不能用数字开头

**不能是关键字**

不能是 true、false、null (尽管三个都不是关键字，而是 **常量标识**)

**Java中的名称命名规范：**

包名：多单词组成时所有字母都小写：xxxyyyzzz

类名、接口名：多单词组成时，所有单词的首字母大写：XxxYyyZzz

变量名、方法名：多单词组成时，第一个单词首字母小写，第二个单词开始每个

单词首字母大写：xxxYyyZzz

常量名：所有字母都大写。多单词时每个单词用下划线连接：XXX\_YYY\_ZZZ

> 注意：见名知意 驼峰命名法 尽量不要用拼音
> 
> a. 驼峰命名法:
> 
> 小驼峰
> 
> 一般用于变量名，方法名
> 
> 首字母小写，之后的每一个单词首字母大写
> 
> getStudentAge setStudentAge
> 
> studentScore studentGender
> 
> 大驼峰
> 
> 一般用于类名，接口名
> 
> 所有单词首字母大写
> 
> FirstJava Demo1 Person UserService StudentDao
> 
> b. 下划线命名法:
> 
> 一般用于Java中的常量
> 
> MAX\_VALUE 最大值
> 
> DEFAULT\_CAPACITY 默认容量

# 3.注释

注释是对代码的解释和说明文字，可以提高程序的可读性，因此在程序中添加必要的注释文字十分重要。Java中的注释分为三种：

单行注释。单行注释的格式是使用//，从//开始至本行结尾的文字将作为注释文字。

 // 这是单行注释文字

事例：

```java
//  这是单行注释
// hello ,world!!!
```

​  

多行注释。多行注释的格式是使用/\* 和 \*/将一段较长的注释括起来。

```plain
/*
 这是多行注释文字
 这是多行注释文字
 这是多行注释文字
 */
 注意：多行注释不能嵌套使用。
```

文档注释。文档注释以/\*\*开始，以\*/结束。

```java
/**
 这里面是文档注释 

*/
```

# 4.变量

## 变量概述

变量：常量是固定不变的数据，那么在程序中可以变化的量称为变量。

Java中要求一个变量每次只能保存一个数据，必须要明确保存的数据类型。

![](assets/第二节_JAVA基础语法-1.png)

整个内存就好像是酒店，当中包含了多个房间。

房间的容量（大小）不同（单人间、两人间...）

每个房间都有一个唯一的门牌号。

每个房间的住客（类型）也不同。

酒店的房间 — 变量

房间的类型 — 数据类型

房间门牌号 — 变量名

房间的住客 — 值

Java语言中数据类型：2大类

基本数据类型

引用数据类型

## 字节

字节是我们常见的计算机中最小存储单元，计算机存储任何的数据，都是以字节的形式存储。

8个bit（二进制位） 0000-0000表示为1个字节，写成1 byte或者1 B。

```java
8 bit = 1 B
1024 B =1 KB
1024 KB =1 MB
1024 MB =1 GB
1024 GB = 1 TB
```

  

## Java基本数据类型

基本数据类型：4类8种

**布尔类型**：boolean，数值只有2个：true，false

**字符类型**：char，2个字节(16位)

**整数类型**：

byte，字节。1字节(8bit)，

short，短整型。2字节(16bit)，

int，整型。(默认类型)。4字节(32bit)

long，长整型。加L或l。8个字节(64bit)

**浮点类型**：

float，单精度。加f或F。4个字节(32bit)

double，双精度。(默认类型)。8个字节(64bit)

基本数据类型是 Java 语言中内置的类型。**整数类型**、**小数类型**、**字符类型**、**布尔类型** 这四类是最基础的类型

| 类型 | 说明 | 最小值 | 最大值 | 默认值 | 空间 |
| --- | --- | --- | --- | --- | --- |
| **byte** | 字节类型 | **-128（-2^7）** | **127（2^7-1）** | 0 | 8 位 |
| **short** | 短整型 | **-32768（-2^15）** | **32767（2^15 - 1）** | 0 | 16 位 |
| **int** | 整型 | **-2^31** | **2^31 - 1** | 0 | 32 位 |
| **long** | 长整型 | **-2^63** | **2^63 -1** | 0L | 64 位 |
| **float** | 单精度 | - | - | 0.0f | 32 位 |
| **double** | 双精度 | - | - | 0.0d | 64 位 |
| **boolean** | 布尔 | - | - | false | 表示一位的信息 |
| **char** | 字符 | **\u0000**（0） | **\uffff**（65,535） | - | 单一的 16 位 Unicode 字符 |

**char 字符型** ，2 个字节 ，用单引号表示 '' ，刚好容纳一个汉字

**注意：** char 里面只能放一个

long类型：建议数据后加L表示。

float类型：建议数据后加F表示。

## 变量定义

变量：计算机内存中的一块存储空间，是存储数据的基本单元。

  

语法：

变量包括三个要素： 数据类型 、 变量名 、 数据值 。

数据类型 变量名 = 数据值;

示例：

```java
package com.tuling.part1;
/*

java的数据类型：

变量的语法格式：
数据类型 变量名 = 赋值;

 */
public class Demo1 {
    public static void main(String[] args) {

        byte b1 = 123;//赋值就是存数据
        short s1 = 200;
        int i1 = 300; //默认int;
        long l1 = 1000L;//long类型后面要写上大写的L或者小写的l

        //访问变量就是取数据
        System.out.println("b1:"+b1);//+是表示字符串的拼接
        System.out.println("s1:"+s1);
        System.out.println("i1:"+i1);
        System.out.println("l1:"+l1);

        b1 = 120;

        System.out.println("-------------------------");
        float f1  =3.14f;//用小写的f或者大写的F标识这是float类型
        double d1 = 3.149;//小数的类型默认为double

        System.out.println("f1:"+f1);
        System.out.println("d1:"+d1);

        System.out.println("-------------------------");
        boolean bb1 = true;
        boolean bb2  =false;
        System.out.println("bb1:"+bb1);
        System.out.println("bb2:"+bb2);

        System.out.println("-------------------------");

        char c1 = 'A';
        char c2 = '中';
        System.out.println("c1:"+c1);
        System.out.println("c2:"+c2);

    }
}

```

**注意：**

Java中每个变量必须先声明，后使用

使用变量名来访问这块区域的数据

变量的作用域：其定义所在的一对{ }内

变量只有在其作用域内才有效

同一个作用域内，不能定义重名的变量

## 字符类型

ASCII(American Standard Code for Information Interchange)，美国标准信息交换码

在计算机内部，所有数据都使用 二进制表示。每一个二进制位（bit）有 0 和 1 两种状态，

因此 8 个二进制位就可以组合出 256 种状态，这被称为一个字节（byte）。一个字节一

共可以用来表示 256 种不同的状态，每一个状态对应一个符号，就是 256 个符号，从

0000000 到 11111111。

ASCII码：上个世纪60年代，美国制定了一套字符编码，对英语字符与二进制位之间的

关系，做了统一规定。这被称为ASCII码。ASCII码一共规定了128个 个字符的编码，比如

空格“SPACE”是32（二进制00100000），大写的字母A是65（二进制01000001）。这

128个符号（包括32个不能打印出来的控制符号），只占用了一个字节的后面7位，最前

面的1位统一规定为0。

GB2312老国标 支持中文简体字和一部分少数民族文字 GBK 新国标 支持中文简体字和少数民族文字 UTF-8 万国码 支持世界上通用文字，也是后期开发中会使用的到的编码 JavaWEB项目 HTML前端页面 数据库软件编码集全部都是对应的UTF-8 BIG5 中文繁体字编码，主要流行于中国香港，中国澳门，中国台湾省，新加坡 ASCII码 美国XXXXX协会制定的一个标准编码

Java中的所有字符都使用Unicode编码，故一个字符可以存储一个字 母，一个汉字，或其他书面语的一个字符。

Unicode中每个字符都对应一个二进制整数，可以使用多种方式赋值。

字符赋值：char c1 = 'A';（通过''描述为字符赋值）

整数赋值：char c2 = 65;（通过十进制数65在字符集中对应的字符赋值）

进制赋值：char c3 = '\\u0041';（通过十六进制数41在字符集中所对应的字符赋值）

示例：

```java
package com.tuling.part1;

/**
 * 字符类型
 */
public class Demo_char {

    public static void main(String[] args) {

        char c1 ='1';
        char c2 = 97;//char类型的数字1对应ascii对应的一个字符，
        System.out.println(c1);
        System.out.println((int)c1);
        System.out.println(c2);

        System.out.println("-------------------");
        //转义字符
        System.out.println("\"hello,world\"");
        System.out.println("\'hello,world\'");

        System.out.println("\"hello,\nworld\"");
        System.out.println("\"hello,\tworld\"");
    }
}

```

## 基本数据类型的转换

## Java允许程序员在一定程度上进行数据类型的转换。

8种基本数据类型：

7种数值类型可以参加转换：byte，short，char，int，long，float，double（boolean不参加）。

### 显式转换

显式转换(强制转换)：取值范围大的转为取值范围小的。

小范围数据类型 变量 = (小范围数据类型 变量)大范围数据类型;

int n = (int)6.7;

语法结构：(要转换的类型)数值

### 隐式转换

隐式转换(自动转换)：取值范围小的转为取值范围大的。

大范围数据类型 变量 = 小范围的数据类型;

double d = 10000;

数据范围从大到小：

double >float>long>int>short>byte

示例：

```java
package org.test.part1;

/**
 * java中的数据类型的转换
 */
public class Demo_Type {
    public static void main(String[] args) {
        byte a = 123;
        short s = a;//隐式的自动类型转换；
        int i = s;

        System.out.println("a:"+a);
        System.out.println("s:"+s);
        System.out.println("i:"+i);

        int i2 = 128;
        byte b2  = (byte)i2;//强制类型转换：会有数据溢出
        int i3 = 129;
        byte b3  = (byte)i3;

        double d1 = 6.7;
        int i4 = (int)d1;
        System.out.println("b2:"+b2);
        System.out.println("b3:"+b3);

        System.out.println("i4:"+i4);

        System.out.println("----------------------");

        //特殊点1：byte,short,char这三种在运算的时候，会自动转成int;
//        byte a1 = 12;
//        byte a2 = 13;
//        byte bb = a1+a2;

        //特殊点2：
        long l1 = 100L;
        long l2 = 100;//int---->long自动类型转换
    }
}

```

# 5.运算符

## 算术运算符

+，-，\*, / , %，++，--

+：加

\-：减

\*：乘

/：取商

%：取余或者取模

![](assets/第二节_JAVA基础语法-2.png)

**自增自减运算**

++：自增1

\--：自减1

i++和++i

变量在独立运算时， 前 ++ 和 后 ++ 没有区别 。

**和其他变量放在一起， 前 ++ 和 后 ++ 就产生了不同。**

i++，给i加1，但是i++的值是i本身。**(先计算，后加1)**

++i，给i加1，但是++i的值是i+1了。**(先加1，后计算)**

示例：

```java
package org.test.part2;

/**
 * 算术运算符
 */
public class Demo2_arithmetic {
    public static void main(String[] args) {

        int i = 10;
        int j  =3;

        int div  =10/3;
        int mod = 10%3;
        System.out.println("div:"+div);
        System.out.println("mod:"+mod);

        int a = 10;
        System.out.println("a:"+a);
        a++;
        System.out.println("a:"+a);//?
        a--;
        System.out.println("a:"+a);//?

        int b = 3;
        ++b;
        System.out.println("b:"+b);
        --b;
        System.out.println("b:"+b);

        System.out.println("----------------------------");

        int c =3;
        int d =3;
        System.out.println(c++);
        System.out.println(++d);

        int x = 3;
        int y = 10;
        int result1 = ++x + y++;
        System.out.println("x:"+x);
        System.out.println("y:"+y);
        System.out.println("result1:"+result1);

         x= 3;
         y = 4;
        int res1 = (x++)*(--y)-(++x)/(--y);

        System.out.println("x:"+x);
        System.out.println("y:"+y);
        System.out.println("res1:"+res1);
    }
}

```

## 赋值运算符

\=，赋值：=右侧的数据，赋值给=左边的变量

+=，-=，\*=,/=,%=

a += b //a =a + b

示例：

```java
package org.test.part3;

/**
 * 赋值运算符
 * =:
 * +=
 * -=
 * *=
 * /=
 * %=
 *
 */
public class Demo4_assign {
    public static void main(String[] args) {

        int i = 10;//相当于把右边的值赋值给左边的变量

        i +=2;//i = i+2; 12
        System.out.println(i);

        i -=4;//i = i-4; 8
        System.out.println(i);

        i *=2;//i = i*2 ; 16
        System.out.println(i);

        i /= 3;//i = i/3;5
        System.out.println(i);
        i %= 1;//i = i%1;0
        System.out.println(i);
        int a = 16;
        a += a++;//a  =a +(a++)

        System.out.println("a="+a);
    }
}

```

## 关系运算符(比较运算符)

用于比较两个数的关系，结果是boolean类型的

\>,<,\>=,<=,==,!=

\==：判断两个数是否相等

\==，和=的区别

\=：赋值运算符

\==：比较数值是否相等

!= :判断两个数是否不相等

示例：

```java
public static void main(String[] args) {
    System.out.println(1==1);//true
    System.out.println(1<2);//true
    System.out.println(3>4);//false
    System.out.println(3<=4);//true
    System.out.println(3>=4);//false
    System.out.println(3!=4);//true
}
```

## 逻辑运算符(重点)

操作数是boolean类型，结果也是boolean类型

&：与操作

规则：操作数都是true，结果才是true，有一个是false就为false。

一假则假，全真才真

|：或操作

规则：操作数都是false，结果才是false，有一个是true，就是true

一真则真，全假才假

^：异或：异表示不同

规则：两个操作数，相同为假，不同为真。

**!：取非，取反**

规则：!T-->F, !F-->T

**&&：短路与**

规则：遇到一个false就直接返回结果为false，后面的不再参加计算了。

**||：短路或**

规则：遇到一个true就直接返回结果为true，后面不再计算了

示例：

```java
package org.test.part3;

/**
 * 逻辑运算符：操作的是布尔值之间的运算
 */
public class Demo3_logic {
    public static void main(String[] args) {
        boolean b1 = true;
        boolean b2 = false;
        boolean b3 = true;

        boolean b4 = false;
        boolean result1 = b1 & b2 & b3;//逻辑与运算，只有有一个false,那么就返回false
        System.out.println(result1);

        boolean result2 = b1 | b2; //逻辑或运算 ，只有一个true ,就返回true;
        boolean result3 = b2 | b4; //两个都是false,才返回false;
        System.out.println(result2);

        System.out.println(result3);
        boolean result6 = b1 ^ b2;
        System.out.println(result6);

        boolean result7 = !(b1 & b2 & b3);
        System.out.println("result7:"+result7);
        int a =3;
        int b =4;

//        boolean result4= (a++<3)&&(b++>4);//短路&&，遇到一个false,就返回false,后面的不再执行
//        System.out.println("a:"+a);
//        System.out.println("b:"+b);

        boolean result5= (a++>2)||(b++>4);//短路||，遇到一个true,就返回true,后面的不再执行
        System.out.println("a:"+a);
        System.out.println("b:"+b);
    }
}

```

  

# 6.流程控制

在一个程序执行的过程中，各条语句的执行顺序对程序的结果是有直接影响的。所以，我们必须清楚每条语句的执行流程。而且，很多时候要通过控制语句的执行顺序来实现我们想要的功能。

  

顺序结构

分支结构(if, switch)

循环结构(for, while, do…while)

## 顺序结构

顺序结构是程序中最简单最基本的流程控制，没有特定的语法结构，按照代码的先后顺序，依次执行，程序中大多数的代码都是这样执行的。

顺序结构执行流程图：

![](assets/第二节_JAVA基础语法-3.png)

## 分支结构

### 分支结构：if语句格式1

```plain
格式：
 if (关系表达式) {
     语句体;  
 }
```

执行流程：

①首先计算关系表达式的值

②如果关系表达式的值为true就执行语句体

③如果关系表达式的值为false就不执行语句体

④继续执行后面的语句内容

![](assets/第二节_JAVA基础语法-4.png)

示例：

```java
public class IfDemo {
    public static void main(String[] args) {
        System.out.println("开始"); 
        //定义两个变量
        int a = 10;
        int b = 20; 
        //需求：判断a和b的值是否相等，如果相等，就在控制台输出：a等于b
        if(a == b) {
            System.out.println("a等于b");
        }   
        //需求：判断a和c的值是否相等，如果相等，就在控制台输出：a等于c
        int c = 10;
        if(a == c) {
            System.out.println("a等于c");
        }   
        System.out.println("结束");
    }
}
```

### 分支结构：if语句格式2

```java
格式：
if (关系表达式) {
    语句体1; 
} else {
    语句体2; 
}
```

执行流程：

①首先计算关系表达式的值

②如果关系表达式的值为true就执行语句体1

③如果关系表达式的值为false就执行语句体2

④继续执行后面的语句内容

![](assets/第二节_JAVA基础语法-5.png)

示例：

```java
public class IfDemo02 {
    public static void main(String[] args) {
        System.out.println("开始");   
        //定义两个变量
        int a = 10;
        int b = 20;
        b = 5;  
        //需求：判断a是否大于b，如果是，在控制台输出：a的值大于b，否则，在控制台输出：a的值不大于b
        if(a > b) {
            System.out.println("a的值大于b");
        } else {
            System.out.println("a的值不大于b");
        }   
        System.out.println("结束");
    }
}
```

if语句案例：奇偶数

需求：任意给出一个整数，请用程序实现判断该整数是奇数还是偶数，并在控制台输出该整数是奇数还是偶数。

分析：

①为了体现任意给出一个整数，采用键盘录入一个数据

②判断整数是偶数还是奇数要分两种情况进行判断，使用if..else结构

③判断是否偶数需要使用取余运算符实现该功能 number % 2 == 0

④根据判定情况，在控制台输出对应的内容

```java
import java.util.Scanner;
public class IfTest01 {
    public static void main(String[] args) {
        //为了体现任意给出一个整数，采用键盘录入一个数据。(导包，创建对象，接收数据)
        Scanner sc = new Scanner(System.in);    
        System.out.println("请输入一个整数：");
        int number = sc.nextInt();  
        //判断整数是偶数还是奇数要分两种情况进行判断，使用if..else结构    
        //判断是否偶数需要使用取余运算符实现该功能 number % 2 == 0
        //根据判定情况，在控制台输出对应的内容
        if(number%2 == 0) {
            System.out.println(number + "是偶数");
        } else {
            System.out.println(number + "是奇数");
        } 
    }
}
```

### 分支结构：if语句格式3

```java
格式：
if (关系表达式1) {
    语句体1; 
} else if (关系表达式2) {
    语句体2; 
} 
    …
else {
    语句体n+1;
}
```

执行流程：

①首先计算关系表达式1的值

②如果值为true就执行语句体1；如果值为false就计算关系表达式2的值

③如果值为true就执行语句体2；如果值为false就计算关系表达式3的值

④…

⑤如果没有任何关系表达式为true，就执行语句体n+1。

![](assets/第二节_JAVA基础语法-6.png)

示例：键盘录入一个星期数(1,2,...7)，输出对应的星期一，星期二，...星期日

```java
import java.util.Scanner;
public class IfDemo03 {
    public static void main(String[] args) {
        System.out.println("开始");
        // 需求：键盘录入一个星期数(1,2,...7)，输出对应的星期一，星期二，...星期日
        Scanner sc = new Scanner(System.in);
        System.out.println("请输入一个星期数(1-7)：");
        int week = sc.nextInt();
        if(week == 1) {
            System.out.println("星期一");
        } else if(week == 2) {
            System.out.println("星期二");
        } else if(week == 3) {
            System.out.println("星期三");
        } else if(week == 4) {
            System.out.println("星期四");
        } else if(week == 5) {
            System.out.println("星期五");
        } else if(week == 6) {
            System.out.println("星期六");
        } else {
            System.out.println("星期日");
        } 
        System.out.println("结束");
    }
}
```

if语句格式3案例：

需求：小明快要期末考试了，小明爸爸对他说，会根据他不同的考试成绩，送他不同的礼物，假如你可以控制小明的得分，请用程序实现小明到底该获得什么样的礼物，并在控制台输出。

分析：

①小明的考试成绩未知，可以使用键盘录入的方式获取值

②由于奖励种类较多，属于多种判断，采用if...else...if格式实现

③为每种判断设置对应的条件

④为每种判断设置对应的奖励

### 分支结构：switch语句

-   格式
-   执行流程：

-   首先计算出表达式的值
-   其次，和case依次比较，一旦有对应的值，就会执行相应的语句，在执行的过程中，遇到break就会结 束。
-   最后，如果所有的case都和表达式的值不匹配，就会执行default语句体部分，然后程序结束掉。

```java
switch (表达式) {
    case 1:
        语句体1;
        break;
    case 2:
        语句体2;
        break;
        ...
    default:
        语句体n+1;
        break;
}
```

  

**switch语句练习-春夏秋冬（应用）**

-   需求：一年有12个月，分属于春夏秋冬4个季节，键盘录入一个月份，请用程序实现判断该月份属于哪个季节，并输出。
-   运行结果：

```java
春：3、4、5
夏：6、7、8
秋：9、10、11
冬：1、2、12
```

-   示例代码：

```java
public class Demo1 {
    public static void main(String[] args) {
        //键盘录入月份数据，使用变量接收
        Scanner sc = new Scanner(System.in);
        System.out.println("请输入一个月份：");
        int month = sc.nextInt();
        //case穿透
        switch(month) {
            case 1:
            case 2:
            case 12:
                System.out.println("冬季");
                break;
            case 3:
            case 4:
            case 5:
                System.out.println("春季");
                break;
            case 6:
            case 7:
            case 8:
                System.out.println("夏季");
                break;
            case 9:
            case 10:
            case 11:
                System.out.println("秋季");
                break;
            default:
                System.out.println("你输入的月份有误");
        }
    }
}
```

-   注意：如果switch中得case，没有对应break的话，则会出现case穿透的现象。

## 循环结构

### for循环结构

-   循环：循环语句可以在满足循环条件的情况下，反复执行某一段代码，这段被重复执行的代码被称为循环体语句，当反复 执行这个循环体时，需要在合适的时候把循环判断条件修改为false，从而结束循环，否则循环将一直执行下去，形 成死循环。
-   for循环格式：

```java
for (初始化语句;条件判断语句;条件控制语句) {
    循环体语句;
}
```

-   格式解释：

-   初始化语句： 用于表示循环开启时的起始状态，简单说就是循环开始的时候什么样
-   条件判断语句：用于表示循环反复执行的条件，简单说就是判断循环是否能一直执行下去
-   循环体语句： 用于表示循环反复执行的内容，简单说就是循环反复执行的事情
-   条件控制语句：用于表示循环执行中每次变化的内容，简单说就是控制循环是否能执行下去

-   执行流程：①执行初始化语句②执行条件判断语句，看其结果是true还是false如果是false，循环结束如果是true，继续执行③执行循环体语句④执行条件控制语句⑤回到②继续

#### **for循环练习-输出数据（应用）**

-   需求：在控制台输出1-5和5-1的数据
-   示例代码：

```java
public class ForTest01 {
    public static void main(String[] args) {
        //需求：输出数据1-5
        for(int i=1; i<=5; i++) {
            System.out.println(i);
        }
        System.out.println("--------");
        //需求：输出数据5-1
        for(int i=5; i>=1; i--) {
            System.out.println(i);
        }
    }
}
```

#### **for循环练习-求和（应用）**

-   需求：求1-5之间的数据和，并把求和结果在控制台输出
-   示例代码：

```java
public class ForTest02 {
    public static void main(String[] args) {
        //求和的最终结果必须保存起来，需要定义一个变量，用于保存求和的结果，初始值为0
        int sum = 0;
        //从1开始到5结束的数据，使用循环结构完成
        for(int i=1; i<=5; i++) {
            //将反复进行的事情写入循环结构内部
            // 此处反复进行的事情是将数据 i 加到用于保存最终求和的变量 sum 中
            sum += i;
            /*
sum += i; sum = sum + i;
第一次：sum = sum + i = 0 + 1 = 1;
第二次：sum = sum + i = 1 + 2 = 3;
第三次：sum = sum + i = 3 + 3 = 6;
第四次：sum = sum + i = 6 + 4 = 10;
第五次：sum = sum + i = 10 + 5 = 15;
*/
        }
        //当循环执行完毕时，将最终数据打印出来
        System.out.println("1-5之间的数据和是：" + sum);
    }
}
```

-   本题要点：

-   今后遇到的需求中，如果带有求和二字，请立即联想到求和变量
-   求和变量的定义位置，必须在循环外部，如果在循环内部则计算出的数据将是错误的

#### **for循环练习-求偶数和（应用）**

-   需求：求1-100之间的偶数和，并把求和结果在控制台输出 }
-   示例代码：

```java
public class ForTest03 {
    public static void main(String[] args) {
        //求和的最终结果必须保存起来，需要定义一个变量，用于保存求和的结果，初始值为0
        int sum = 0;
        //对1-100的数据求和与1-5的数据求和几乎完全一样，仅仅是结束条件不同
        for(int i=1; i<=100; i++) {
            //对1-100的偶数求和，需要对求和操作添加限制条件，判断是否是偶数
            if(i%2 == 0) {
                sum += i;
            }
        }
        //当循环执行完毕时，将最终数据打印出来
        System.out.println("1-100之间的偶数和是：" + sum);
    }
}
```

#### **for循环练习-水仙花（应用）**

-   需求：在控制台输出所有的“水仙花数”
-   解释：什么是水仙花数？

-   水仙花数，指的是一个三位数，个位、十位、百位的数字立方和等于原数

-   例如153 3\*3\*3 + 5\*5\*5 + 1\*1\*1 = 153

-   思路：

1.  获取所有的三位数，准备进行筛选，最小的三位数为100，最大的三位数为999，使用for循环获取
2.  获取每一个三位数的个位，十位，百位，做if语句判断是否是水仙花数

-   示例代码

```java
public class ForTest04 {
    public static void main(String[] args) {
        //输出所有的水仙花数必然要使用到循环，遍历所有的三位数，三位数从100开始，到999结束
        for(int i=100; i<1000; i++) {
            //在计算之前获取三位数中每个位上的值
            int ge = i%10;
            int shi = i/10%10;
            int bai = i/10/10%10;

            //判定条件是将三位数中的每个数值取出来，计算立方和后与原始数字比较是否相等
            if(ge*ge*ge + shi*shi*shi + bai*bai*bai == i) {
                //输出满足条件的数字就是水仙花数
                System.out.println(i);
            }
        }
    }
}
```

#### for循环练习-统计水仙花数个数（应用）**​**

-   需求：统计“水仙花数”一共有多少个，并在控制台输出个数
-   示例代码：

```java
public class ForTest05 {
    public static void main(String[] args) {
        //定义变量count，用于保存“水仙花数”的数量，初始值为0
        int count = 0;
        //输出所有的水仙花数必然要使用到循环，遍历所有的三位数，三位数从100开始，到999结束
        for(int i=100; i<1000; i++) {
            //在计算之前获取三位数中每个位上的值
            int ge = i%10;
            int shi = i/10%10;
            int bai = i/10/10%10;
            //在判定水仙花数的过程中，满足条件不再输出，更改为修改count的值，使count+1
            if(ge*ge*ge + shi*shi*shi + bai*bai*bai == i) {
                count++;
            }
        }
        //打印输出最终结果
        System.out.println("水仙花共有：" + count + "个");
    }
}
```

-   本题要点：

-   今后如果需求带有统计xxx，请先想到计数器变量
-   计数器变量定义的位置，必须在循环外部

### while循环

#### **while结构（掌握）**

-   while循环完整格式：
-   while循环执行流程：①执行初始化语句②执行条件判断语句，看其结果是true还是false如果是false，循环结束如果是true，继续执行③执行循环体语句④执行条件控制语句⑤回到②继续
-   示例代码：

```java
初始化语句;
while (条件判断语句) {
    循环体语句;
    条件控制语句;
}
```

  

```java
public class WhileDemo {
    public static void main(String[] args) {
        //需求：在控制台输出5次"HelloWorld"
        //for循环实现
        for(int i=1; i<=5; i++) {
            System.out.println("HelloWorld");
        }
        System.out.println("--------");
        //while循环实现
        int j = 1;
        while(j<=5) {
            System.out.println("HelloWorld");
            j++;
        }
    }
}
```

#### while循环练习-珠穆朗玛峰（应用）

-   需求：世界最高山峰是珠穆朗玛峰(8844.43米=8844430毫米)，假如我有一张足够大的纸，它的厚度是0.1毫米。请问，我折叠多少次，可以折成珠穆朗玛峰的高度?
-   示例代码：

```java
public class WhileTest {
    public static void main(String[] args) {
        //定义一个计数器，初始值为0
        int count = 0;
        //定义纸张厚度
        double paper = 0.1;
        //定义珠穆朗玛峰的高度
        int zf = 8844430;
        //因为要反复折叠，所以要使用循环，但是不知道折叠多少次，这种情况下更适合使用while循环
        //折叠的过程中当纸张厚度大于珠峰就停止了，因此继续执行的要求是纸张厚度小于珠峰高度
        while(paper <= zf) {
            //循环的执行过程中每次纸张折叠，纸张的厚度要加倍
            paper *= 2;
            //在循环中执行累加，对应折叠了多少次
            count++;
        }
        //打印计数器的值
        System.out.println("需要折叠：" + count + "次");
    }
}
```

### do-while循环

#### do...while循环结构（掌握）

-   完整格式：
-   执行流程：① 执行初始化语句② 执行循环体语句③ 执行条件控制语句④ 执行条件判断语句，看其结果是true还是false如果是false，循环结束如果是true，继续执行⑤ 回到②继续
-   示例代码：

```java
初始化语句;
do {
    循环体语句;
    条件控制语句;
}while(条件判断语句);
```

  

```java
public class DoWhileDemo {
    public static void main(String[] args) {
        //需求：在控制台输出5次"HelloWorld"
        //for循环实现
        for(int i=1; i<=5; i++) {
            System.out.println("HelloWorld");
        }
        System.out.println("--------");
        //do...while循环实现
        int j = 1;
        do {
            System.out.println("HelloWorld");
            j++;
        }while(j<=5);
    }
}
```

### 三种循环的区别（理解）

-   三种循环的区别

-   for循环和while循环先判断条件是否成立，然后决定是否执行循环体（先判断后执行）
-   do...while循环先执行一次循环体，然后判断条件是否成立，是否继续执行循环体（先执行后判断）

-   for循环和while的区别

-   条件控制语句所控制的自增变量，因为归属for循环的语法结构中，在for循环结束后，就不能再次被访问到了
-   条件控制语句所控制的自增变量，对于while循环来说不归属其语法结构中，在while循环结束后，该变量还可以继续使用

-   死循环（无限循环）的三种格式

1.  for(;;){}
2.  while(true){}
3.  do {} while(true);

### 跳转控制语句（掌握）

-   跳转控制语句（break）

-   跳出循环，结束循环

-   跳转控制语句（continue）

-   跳过本次循环，继续下次循环

-   注意： continue只能在循环中进行使用！

break示例：

```java
**
 * 循环当中的break;
 */
public class Demo_break {
    public static void main(String[] args) {

        for(int i = 1;i<=10;i++){

            for(int j=1;j<=10;j++){

                if(j==5){
                    break;
                }
                System.out.println("j:"+j);

            }

            /*
            i=1

            i=2

            i=3

            i=4

            i=5

             */
//            if(i==5){
//                break;//i==5的时候，跳出循环；
//            }

            System.out.println(i);
        }

    }
}
```

continue示例：

```java
public class Demo_continue {
    public static void main(String[] args) {

        for(int i=1;i<=5;i++){

            for(int j=1;j<=5;j++){
                if(j==2){
                    continue;//只用于结束某一次循环
                }
                System.out.println("j:"+j);
            }

            System.out.println(i);
        }

    }
}

```

return示例：

```java
public class Demo_return {

    public static void main(String[] args) {

        for(int i=1;i<=5;i++){

            if(i==2){
                return;//
            }

            System.out.println(i);
        }
    }
}

```

### 循环嵌套（理解）

-   循环嵌套概述：在循环中，继续定义循环
-   示例代码：
-   理解：

-   请反复理解这句话（整个内循环，就是外循环的一个循环体，内部循环体没有执行完毕，外循环是不会继续向下执行的）

-   结论：

-   外循环执行一次，内循环执行一圈

```java
public static void main(String[] args) {
    //外循环控制小时的范围，内循环控制分钟的范围
    for (int hour = 0; hour < 24; hour++) {
        for (int minute = 0; minute < 60; minute++) {
            System.out.println(hour + "时" + minute + "分");
        }
        System.out.println("--------");
    }
}
```

  

## Random

#### Random产生随机数（掌握）

-   概述：

-   Random类似Scanner，也是Java提供好的API，内部提供了产生随机数的功能

-   API后续课程详细讲解，现在可以简单理解为Java已经写好的代码

-   使用步骤：

1.  导入包import java.util.Random;
2.  创建对象Random r = new Random();
3.  产生随机数int num = r.nextInt(10);解释： 10代表的是一个范围，如果括号写10，产生的随机数就是0-9，括号写20，参数的随机数则是0-19

-   示例代码：

```java
import java.util.Random;
public class RandomDemo {
    public static void main(String[] args) {
        //创建对象
        Random r = new Random();
        //用循环获取10个随机数
        for(int i=0; i<10; i++) {
            //获取随机数
            int number = r.nextInt(10);
            System.out.println("number:" + number);
        }
        //需求：获取一个1-100之间的随机数
        int x = r.nextInt(100) + 1;
        System.out.println(x);
    }
}
```

#### Random练习-猜数字（应用）

-   需求：程序自动生成一个1-100之间的数字，使用程序实现猜出这个数字是多少？当猜错的时候根据不同情况给出相应的提示A. 如果猜的数字比真实数字大，提示你猜的数据大了B. 如果猜的数字比真实数字小，提示你猜的数据小了C. 如果猜的数字与真实数字相等，提示恭喜你猜中了
-   示例代码：

```java
import java.util.Random;
import java.util.Scanner;

public class RandomTest {
    public static void main(String[] args) {
        //要完成猜数字的游戏，首先需要有一个要猜的数字，使用随机数生成该数字，范围1到100
        Random r = new Random();
        int number = r.nextInt(100) + 1;

        while(true) {
            //使用程序实现猜数字，每次均要输入猜测的数字值，需要使用键盘录入实现
            Scanner sc = new Scanner(System.in);

            System.out.println("请输入你要猜的数字：");
            int guessNumber = sc.nextInt();

            //比较输入的数字和系统产生的数据，需要使用分支语句。
            //这里使用if..else..if..格式，根据不同情况进行猜测结果显示
            if(guessNumber > number) {
                System.out.println("你猜的数字" + guessNumber + "大了");
            } else if(guessNumber < number) {
                System.out.println("你猜的数字" + guessNumber + "小了");
            } else {
                System.out.println("恭喜你猜中了");
                break;
            }
        }

    }
}
```