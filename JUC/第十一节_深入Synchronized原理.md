# **1\. Java共享内存模型带来的线程安全问题分析**

思考： 两个线程对初始值为 0 的静态变量一个做自增，一个做自减，各做 5000 次，结果是 0 吗？

```java
public class SyncDemo {
   
    private static int counter = 0;

    public static void increment() {
        counter++;
    }

    public static void decrement() {
        counter--;
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 5000; i++) {
                increment();
            }
        }, "t1");
        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 5000; i++) {
                decrement();
            }
        }, "t2");
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        
        log.info("{}", counter);
    }
}
```

## **1.1 问题分析**

以上的结果可能是正数、负数、零。为什么呢？因为 Java 中对静态变量的自增，自减并不是原子操作。

我们可以查看 i++和 i--（i 为静态变量）的 JVM 字节码指令 （ 可以在idea中安装一个jclasslib插件）

**i++的JVM 字节码指令**

```java
getstatic i // 获取静态变量i的值 
iconst_1 // 将int常量1压入操作数栈
iadd // 自增 
putstatic i // 将修改后的值存入静态变量i
```

**i--的JVM 字节码指令**

```java
getstatic i // 获取静态变量i的值 
iconst_1 // 将int常量1压入操作数栈
isub // 自减 
putstatic i // 将修改后的值存入静态变量i
```

如果是单线程以上 8 行代码是顺序执行（不会交错）没有问题。

但多线程下这 8 行代码可能交错运行：

![image.png](assets/第十一节_深入Synchronized原理-1.png)

**临界区**

-   一个程序运行多个线程本身是没有问题的
-   问题出在多个线程访问共享资源

-   多个线程读共享资源其实也没有问题
-   在多个线程对共享资源读写操作时发生指令交错，就会出现问题

一段代码块内如果存在对共享资源的多线程读写操作，称这段代码块为临界区，其共享资源为临界资源。

多个线程在临界区内执行，由于代码的执行序列不同而导致结果无法预测，称之为发生了竞态条件。

```java
//临界资源
private static int counter = 0;

public static void increment() { //临界区
    counter++;
}

public static void decrement() {//临界区
    counter--;
}
```

## **1.2 解决方案**

为了避免临界区的竞态条件发生，有多种手段可以达到目的：

-   阻塞式的解决方案：synchronized，Lock
-   非阻塞式的解决方案：原子变量 Atomic

**注意：**

虽然 java 中互斥和同步都可以采用 synchronized 关键字来完成，但它们还是有区别的：

互斥是保证临界区的竞态条件发生，同一时刻只能有一个线程执行临界区代码

同步是由于线程执行的先后、顺序不同、需要一个线程等待其它线程运行到某个点

# **2\. synchronized的使用**

synchronized 同步块是 Java 提供的一种原子性内置锁，Java 中的每个对象都可以把它当作一个同步锁来使用，这些 Java 内置的使用者看不到的锁被称为内置锁，也叫作监视器锁。

## **2.1 加锁方式**

![image.png](assets/第十一节_深入Synchronized原理-2.png)

**2.2 使用synchronized解决之前的共享问题**

**方式一**

```java
public static synchronized void increment() {
    counter++;
}

public static synchronized void decrement() {
    counter--;
}
```

**方式二**

```java
private static String lock = "";

public static void increment() {
    synchronized (lock){
        counter++;
    }
}

public static void decrement() {
    synchronized (lock) {
        counter--;
    }
}
```

**synchronized 实际是用对象锁保证了临界区内代码的原子性**

![image.png](assets/第十一节_深入Synchronized原理-3.png)

  

# **3\. synchronized底层实现原理分析**

synchronized是JVM内置锁，基于**Monitor**机制实现，依赖底层操作系统的互斥原语Mutex（互斥量），它是一个重量级锁，性能较低。当然，JVM内置锁在1.5之后版本做了重大的优化，如锁粗化（Lock Coarsening）、锁消除（Lock Elimination）、轻量级锁（Lightweight Locking）、偏向锁（Biased Locking）、自适应自旋（Adaptive Spinning）等技术来减少锁操作的开销，内置锁的并发性能已经基本与Lock持平。

-   重量级锁就是独占锁，多线程之间竞争激烈，多次cas都加锁才成功或者失败只能阻塞。
-   轻量级锁也是一种优化，当前两个线程之间交替执行（没有竞争），获取锁的方式就是一次cas就能加锁成功。
-   偏向锁是一种优化，当前不存在线程竞争。

## **3.1 重量级锁实现之Monitor（管程/监视器）机制详解**

**​**  

Monitor，直译为“监视器”，而操作系统领域一般翻译为“管程”。管程是指管理共享变量以及对共享变量操作的过程，让它们支持并发。在Java 1.5之前，Java语言提供的唯一并发语言就是管程，Java 1.5之后提供的SDK并发包也是以管程为基础的。除了Java之外，C/C++、C#等高级语言也都是支持管程的。synchronized关键字和wait()、notify()、notifyAll()这三个方法是Java中实现管程技术的组成部分。

​  

Monitor可以理解为一种同步工具，也可理解为一种同步机制，常常被描述为一个Java对象。**Java对象是天生的Monitor，每一个Java对象都有成为Monitor的潜质，因为在Java的设计中 ，每一个Java对象自打娘胎里出来就带了一把看不见的锁，它叫做内部锁或者Monitor锁。**

**​**  

**​**  

![027bd7d1be3cb9da8065ce400fdb95d5.png](assets/第十一节_深入Synchronized原理-4.png)

**Monitor的本质是依赖于底层操作系统的Mutex Lock实现，操作系统实现线程之间的切换需要从用户态到内核态的转换，成本非常高。**

​  

Mutex Lock Monitor是在jvm底层实现的，底层代码是c++。本质是依赖于底层操作系统的Mutex Lock实现，操作系统实现线程之间的切换需要从用户态到内核态的转换，状态转换需要耗费很多的处理器时间成本非常高。所以synchronized是Java语言中的一个重量级操作。 Monitor与java对象以及线程是如何关联

1.如果一个java对象被某个线程锁住，则该java对象的Mark Word字段中LockWord指向monitor的起始地址2.Monitor的Owner字段会存放拥有相关联对象锁的线程id Mutex Lock 的切换需要从用户态转换到核心态中，因此状态转换需要耗费很多的处理器时间。  
  

> **The Java****®** **Language Specification**
> 
> Each object is associated with a monitor (§17.1), which is used by synchronized methods (§8.4.3) and the synchronized statement (§14.19) to provide control over concurrent access to state by multiple threads (§17 (Threads and Locks)).
> 
> **The Java****®** **Virtual Machine Specification**
> 
> The Java Virtual Machine supports synchronization of both methods and sequences of instructions within a method by a single synchronization construct: the monitor.
> 
> Java虚拟机通过一个同步结构支持方法和方法中的指令序列的同步：monitor。

  

**Monitor设计思路之MESA模型分析**

在管程的发展史上，先后出现过三种不同的管程模型，分别是Hasen模型、Hoare模型和MESA模型。现在正在广泛使用的是**MESA模型**。下面我们便介绍MESA模型：

![image.png](assets/第十一节_深入Synchronized原理-5.png)

管程中引入了条件变量的概念，而且每个条件变量都对应有一个等待队列。条件变量和等待队列的作用是解决线程之间的同步问题。

**wait()的正确使用姿势**

对于MESA管程来说，有一个编程范式：

```java
while(条件不满足) {
  wait();
}
```

唤醒的时间和获取到锁继续执行的时间是不一致的，被唤醒的线程再次执行时可能条件又不满足了，所以循环检验条件。MESA模型的wait()方法还有一个超时参数，为了避免线程进入等待队列永久阻塞。

**notify()和notifyAll()分别何时使用**

满足以下三个条件时，可以使用notify()，其余情况尽量使用notifyAll()：

1.  所有等待线程拥有相同的等待条件；
2.  所有等待线程被唤醒后，执行相同的操作；
3.  只需要唤醒一个线程

​  

**Java内置管程设计模型分析**

Java 参考了 MESA 模型，语言内置的管程（synchronized）对 MESA 模型进行了精简。MESA 模型中，条件变量可以有多个，Java 语言内置的管程里只有一个条件变量。模型如下图所示。

![image.png](assets/第十一节_深入Synchronized原理-6.png)

**Monitor机制在JVM中的实现分析**

java.lang.Object 类定义了 wait()，notify()，notifyAll() 方法，这些方法的具体实现，依赖于 ObjectMonitor 实现，这是 JVM 内部基于 C++ 实现的一套机制。

**ObjectMonitor数据结构分析**

ObjectMonitor其主要数据结构如下（hotspot源码ObjectMonitor.hpp）：

```cpp
ObjectMonitor() {
    _header       = NULL; //对象头  markOop
    _count        = 0;  
    _waiters      = 0,   
    _recursions   = 0;   // 锁的重入次数 
    _object       = NULL;  //存储锁对象
    _owner        = NULL;  // 标识拥有该monitor的线程（当前获取锁的线程） 
    _WaitSet      = NULL;  // 等待线程（调用wait）组成的双向循环链表，_WaitSet是第一个节点
    _WaitSetLock  = 0 ;    
    _Responsible  = NULL ;
    _succ         = NULL ;
    _cxq          = NULL ; //多线程竞争锁会先存到这个单向链表中 （FILO栈结构）
    FreeNext      = NULL ;
    _EntryList    = NULL ; //存放在进入或重新进入时被阻塞(blocked)的线程 (也是存竞争锁失败的线程)
    _SpinFreq     = 0 ;
    _SpinClock    = 0 ;
    OwnerIsThread = 0 ;
    _previous_owner_tid = 0;
  }
```

## 3.2 锁升级过程

synchronized锁：由对象头中的Mark Word根据锁标志位的不同而被复用及锁升级策略

在JDK5之前只有Synchronized,这个是操作系统级别的重量锁.

重量级锁，假如锁的竞争比较激烈的话，性能下降

​  

**Java5之前，用户态和内核态之间的切换**

java的线程是映射到操作系统原生线程之上的，如果要阻塞或唤醒一个线程就需要操作系统介入，需要在户态与核心态之间切换，这种切换会消耗大量的系统资源，因为用户态与内核态都有各自专用的内存空间，专用的寄存器等，用户态切换至内核态需要传递给许多变量、参数给内核，内核也需要保护好用户态在切换时的一些寄存器值、变量等，以便内核态调用结束后切换回用户态继续工作。

​  

在Java早期版本中，**synchronized属于重量级锁，效率低下，因为监视器锁（monitor）是依赖于底层的操作系统的Mutex Lock来实现的****，**挂起线程和恢复线程都需要转入内核态去完成，阻塞或唤醒一个Java线程需要操作系统切换CPU状态来完成，这种状态切换需要耗费处理器时间，如果同步代码块中内容过于简单，这种切换的时间可能比用户代码执行的时间还长”，时间成本相对较高，这也是为什么早期的synchronized效率低的原因.

​  

![8492625655a46597b68730fa1f12313a.png](assets/第十一节_深入Synchronized原理-7.png)

  

**Java 6之后，为了减少获得锁和释放锁所带来的性能消耗，引入了轻量级锁和偏向锁**

**需要有个逐步升级的过程，别一开始就捅到重量级锁**

**​**  

**多线程访问情况，3种**

1.  只有一个线程来访问，有且唯一Only One
2.  有2个线程A、B来交替访问
3.  竞争激烈，多个线程来访问

​  

**升级流程**

synchronized用的锁是存在Java对象头里的Mark Word中,锁升级功能主要依赖MarkWord中锁标志位和释放偏向锁标志位

​  

**64位JVM下的对象结构描述**

![image.png](assets/第十一节_深入Synchronized原理-8.png)

  

  

  

**Mark Word中锁标记枚举**

```cpp

enum { 
     locked_value             = 0,    //00 轻量级锁 
     unlocked_value           = 1,   //001 无锁
     monitor_value            = 2,   //10 监视器锁，也叫膨胀锁，也叫重量级锁
     marked_value             = 3,   //11 GC标记
     biased_lock_pattern      = 5    //101 偏向锁
  };
```

##   

**锁升级过程**

![image.png](assets/第十一节_深入Synchronized原理-9.png)

  

## 3.3 无锁

无锁编程，即不使用锁的情况下实现多线程之间的变量同步，也就是在没有线程被阻塞的情况下实现变量的同步，所以也叫非阻塞同步（Non-blocking Synchronization）。

代码示例：

```java

import org.openjdk.jol.info.ClassLayout;

/**
 * @author Sole
 * @date 2023-07-21 22:04
 */
public class MyObject {

    public static void main(String[] args) {
        Object o = new Object();
        System.out.println("10进制hash码：" + o.hashCode());
        System.out.println("16进制hash码：" + Integer.toHexString(o.hashCode()));
        System.out.println("2进制hash码：" + Integer.toBinaryString(o.hashCode()));
        System.out.println(ClassLayout.parseInstance(o).toPrintable());
    }
}

```

![8c91ce8ddcd2dc0d4da95ff4345ae705.png](assets/第十一节_深入Synchronized原理-10.png)

  

## 3.4 偏向锁

**当一段同步代码一直被同一个线程多次访问，由于只有一个线程那么该线程在后续访问时便会自动获得锁**

Hotspot 的作者经过研究发现，大多数情况下：

**多线程的情况下，锁不仅不存在多线程竞争，还存在锁由同一线程多次获得的情况，偏向锁就是在这种情况下出现的，它的出现是为了解决只有在一个线程执行同步时提高性能。**

**​**  

### **3.4.1 偏向锁的持有**

在实际应用运行过程中发现，“锁总是同一个线程持有，很少发生竞争”，也就是说**锁总是被第一个占用他的线程拥有，这个线程就是锁的偏向线程。**

那么只需要在锁第一次被拥有的时候，记录下偏向线程ID。这样偏向线程就一直持有着锁(后续这个线程进入和退出这段加了同步锁的代码块时，**不需要再次加锁和释放锁**。而是直接比较对象头里面是否存储了指向当前线程的偏向锁)。

如果相等表示偏向锁是偏向于当前线程的，就不需要再尝试获得锁了，直到竞争发生才释放锁。以后每次同步，检查锁的偏向线程ID与当前线程ID是否一致，如果一致直接进入同步。无需每次加锁解锁都去CAS更新对象头。**如果自始至终使用锁的线程只有一个**，很明显偏向锁几乎没有额外开销，性能极高。

假如不一致意味着发生了竞争，锁已经不是总是偏向于同一个线程了，这时候可能需要升级变为轻量级锁，才能保证线程间公平竞争锁。**偏向锁只有遇到其他线程尝试竞争偏向锁时，持有偏向锁的线程才会释放锁，线程是不会主动释放偏向锁的。**

**​**  

### **3.4.2 技术实现**

一个synchronized方法被一个线程抢到了锁时，那这个方法所在的对象就会在其所在的Mark Word中将偏向锁修改状态位，同时还会有占用前54位来存储线程指针作为标识。若该线程再次访问同一个synchronized方法时，该线程只需去对象头的Mark Word 中去判断一下是否有偏向锁指向本身的ID，无需再进入 Monitor 去竞争对象了。

​  

偏向锁的操作不用直接捅到操作系统，不涉及**用户到内核转换，不必要直接升级为最高级**，我们以一个account对象的“对象头”为例，

![b3c35e7c8747339e179bf1acb70e624a.png](assets/第十一节_深入Synchronized原理-11.png)

假如有一个线程执行到synchronized代码块的时候，JVM使用CAS操作把线程指针ID记录到Mark Word当中，并修改标偏向标示，标示当前线程就获得该锁。锁对象变成偏向锁（通过CAS修改对象头里的锁标志位），字面意思是“偏向于第一个获得它的线程”的锁。执行完同步代码块后，线程并不会主动释放偏向锁。

![3093edaa21a0ec851b8850a086382b9b.png](assets/第十一节_深入Synchronized原理-12.png)

这时线程获得了锁，可以执行同步代码块。当该线程第二次到达同步代码块时会判断此时持有锁的线程是否还是自己（持有锁的线程ID也在对象头里），JVM通过account对象的Mark Word判断：当前线程ID还在，说明还持有着这个对象的锁，就可以继续进入临界区工作。由于之前没有释放锁，这里也就不需要重新加锁。 **如果自始至终使用锁的线程只有一个**，很明显偏向锁几乎没有额外开销，性能极高。

​  

结论：JVM不用和操作系统协商设置Mutex(争取内核)，它只需要记录下线程ID就标示自己获得了当前锁，不用操作系统接入。

上述就是偏向锁：在没有其他线程竞争的时候，一直偏向偏心当前线程，当前线程可以一直执行。

​  

### **3.4.3 偏向锁JVM命令**

```shell
java -XX:+PrintFlagsInitial |grep BiasedLock
```

  

![a0e684bcb5003293e96427f7c4766ff9.png](assets/第十一节_深入Synchronized原理-13.png)

**重要参数说明**

  

```java
* 实际上偏向锁在JDK1.6之后是默认开启的，但是启动时间有延迟，
* 所以需要添加参数-XX:BiasedLockingStartupDelay=0，让其在程序启动时立刻启动。
*
* 开启偏向锁：
* -XX:+UseBiasedLocking -XX:BiasedLockingStartupDelay=0
*
* 关闭偏向锁：关闭之后程序默认会直接进入----------------->>>>>>>>   轻量级锁状态。
* -XX:-UseBiasedLocking
```

​  

### 3.4.4 代码演示效果

![76ae37a4227bc7078ec8c1dea285df1b.png](assets/第十一节_深入Synchronized原理-14.png)

  

一切默认

```java

import org.openjdk.jol.info.ClassLayout;

public class Object {

    public static void main(String[] args) {
        Object o = new Object();
        new Thread(() -> {
            synchronized (o) {
                System.out.println(ClassLayout.parseInstance(o).toPrintable());
            }
        }, "t1").start();
    }
}
```

![6f50e22db68e8091928c9d113dc755b1.png](assets/第十一节_深入Synchronized原理-15.png)

  

**因为参数系统默认开启**

![fea2d4114f069ab0905936daa18c3d6c.png](assets/第十一节_深入Synchronized原理-16.png)

```shell
-XX:+UseBiasedLocking                       开启偏向锁(默认)           
-XX:-UseBiasedLocking                       关闭偏向锁
-XX:BiasedLockingStartupDelay=0             关闭延迟(演示偏向锁时需要开启)

参数说明：
偏向锁在JDK1.6以上默认开启，开启后程序启动几秒后才会被激活，可以使用JVM参数来关闭延迟 
-XX:BiasedLockingStartupDelay=0
 
如果确定锁通常处于竞争状态则可通过JVM参数 
-XX:-UseBiasedLocking 

关闭偏向锁，那么默认会进入轻量级锁
```

​  

**关闭延时参数，启用该功能**

![aa07fc8cf65e92e16abc0b0e77c4a338.png](assets/第十一节_深入Synchronized原理-17.png)

```shell
-XX:BiasedLockingStartupDelay=0
```

  

### **3.4.5 偏向锁的撤销**

**偏向锁的撤销**

偏向锁使用一种等到**竞争出现才释放锁的机制**，只有当其他线程竞争锁时，持有偏向锁的原来线程才会被撤销。

**撤销需要等待全局安全点(该时间点上没有字节码正在执行)**，同时检查持有偏向锁的线程是否还在执行：

1.  第一个线程正在执行synchronized方法(处于同步块)，它还没有执行完，其它线程来抢夺，该偏向锁会被取消掉并出现**锁升级**。**如果CAS成功升级为轻量级锁**。此时轻量级锁由原持有偏向锁的线程持有，继续执行其同步代码，而正在竞争的线程会进入cas等待获得该轻量级锁。**但是竞争非常激烈CAS失败会直接膨胀为重量级锁.**
2.  第一个线程执行完成synchronized方法(退出同步块)，则将对象头设置成无锁状态并撤销偏向锁，重新偏向

## 3.5 轻量锁

### **3.5.1 介绍:**

倘若获取偏向锁失败，虚拟机并不会立即升级为重量级锁，它还会尝试使用一种称为轻量级锁的优化手段，此时Mark Word 的结构也变为轻量级锁的结构。**（竞争非常激烈继续失败膨胀为重量级锁）**轻量级锁所适应的场景是线程交替执行同步块的场合，如果存在同一时间多个线程访问同一把锁的场合，就会导致轻量级锁膨胀为重量级锁。

​  

### **3.5.2 轻量级锁的获取**

升级时机：当关闭偏向锁功能或多线程竞争偏向锁会导致偏向锁升级为轻量级锁

假如线程A已经拿到锁，这时线程B又来抢该对象的锁，由于该对象的锁已经被线程A拿到，当前该锁已是偏向锁了。

而线程B在争抢时发现对象头Mark Word中的线程ID不是线程B自己的线程ID(而是线程A)，那线程B就会进行CAS操作希望能获得锁。

此时线程B操作中有两种情况：

**如果锁获取成功**，直接替换Mark Word中的线程ID为B自己的ID(A → B)，重新偏向于其他线程(即将偏向锁交给其他线程，相当于当前线程"被"释放了锁)，该锁会保持偏向锁状态，A线程Over，B线程上位；

​  

**如果锁获取失败**，则偏向锁升级为轻量级锁，此时轻量级锁由原持有偏向锁的线程持有，继续执行其同步代码，而正在竞争的线程B会进入自旋等待获得该轻量级锁。

​  

![530bca42e24075c27cb83c1350f9560a.png](assets/第十一节_深入Synchronized原理-18.png)

​  

### **3.5.3 演示**

![fd674bfe018e52850bd768b7130106d4.png](assets/第十一节_深入Synchronized原理-19.png)

如果关闭偏向锁，就可以直接进入轻量级锁

```shell
-XX:-UseBiasedLocking
```

​  

**轻量级锁是否存在自旋问题分析**

错误的理解：轻量级锁加锁失败会自旋，失败一定次数后会膨胀升级为重量级锁

**正确理解：****轻量级锁不存在自旋****，只有重量级锁加锁失败才会自旋。****如果一个线程已经持有轻量级锁，新的线程通过CAS尝试加锁，加锁失败就会进入膨胀逻辑，膨胀期间会获取Monitor对象（只会有一个线程创建Monitor对象，其他线程等待），当获取到Monitor对象后进入重量级锁加锁逻辑，这期间会尝试多次CAS+自适应自旋，如果CAS成功就是加锁成功（重量级锁），如果失败，就会park阻塞，等待唤醒。**

**轻量级锁竞争没有自旋的原因其实是其设计并不是用于处理过于激烈的竞争场景，而是为了应对线程之间交替获取锁的场景。**

**​**  

**可以参考该博客:** [https://www.cnblogs.com/yescode/p/14474104.html](https://www.cnblogs.com/yescode/p/14474104.html)

**​**  

## 3.6 重锁

有大量的线程参与锁的竞争，冲突性很高

​  

**锁标识位**

![8abd442edfda8332201830436654133f.png](assets/第十一节_深入Synchronized原理-20.png)

​  

​  

**代码示例**

![4c56db82aa1565ca7a760847da888bdc.png](assets/第十一节_深入Synchronized原理-21.png)

  

实现原理:

![image.png](assets/第十一节_深入Synchronized原理-22.png)

在获取锁时，是将当前线程插入到cxq的头部，而释放锁时，默认策略（QMode=0）是：如果EntryList为空，则将cxq中的元素按原有顺序插入到EntryList，并唤醒第一个线程，也就是当EntryList为空时，是后来的线程先获取锁。\_EntryList不为空，直接从\_EntryList中唤醒线程。

  

**锁升级的流程分析**

  

![image.png](assets/第十一节_深入Synchronized原理-23.png)

  

  

  

  

重量级锁竞争的时候，还可以使用自旋来进行优化，如果当前线程自旋成功（即这时候持锁线程已经退出了同步块，释放了锁），这时当前线程就可以避免阻塞。

-   自旋会占用 CPU 时间，单核 CPU 自旋就是浪费，多核 CPU 自旋才能发挥优势。
-   在 Java 6 之后自旋是自适应的，比如对象刚刚的一次自旋操作成功过，那么认为这次自旋成功的可能性会高，就多自旋几次；反之，就少自旋甚至不自旋，比较智能。可以使用

\-XX:+UseSpinning 参数来开启自旋锁，使用-XX:PreBlockSpin 参数来设置自旋锁的等待次数。

-   Java 7 之后不能控制是否开启自旋功能，自旋锁的参数被取消，自旋锁总是会执行，自旋次数也由虚拟机自行调整。

注意：自旋的目的是为了减少线程挂起的次数，尽量避免直接挂起线程（挂起操作涉及系统调用，存在用户态和内核态切换，这才是重量级锁最大的开销）