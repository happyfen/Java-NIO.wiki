###一 Java IO
JAVA IO分为以字节方式IO，以字符方式IO(字符方式IO本质上是字节，只是中间有个转化过程),面向磁盘IO,面向网络IO(SOCKET)
故JAVA IO本质上是面向字节流的IO，对一个文件或者网络的操作是一次性传送完成的。
同时通过TCP协议的时候，底层有缓存，即sendq与recq的缓存，若sendq满或者recq满等情况都会导致阻塞。cpu资源得不到有效的利用

![JAVA IO过程](https://github.com/happyfen/pic/blob/master/JAVANIO/JavaIO.jpg)

###二 JAVA NIO
JAVA NIO是一种NEW IO,主要为了解决 JAVA IO的阻塞问题出现的。

![JAVA NIO内存映射过程](https://github.com/happyfen/pic/blob/master/JAVANIO/JavaNIO%E5%86%85%E5%AD%98%E6%98%A0%E5%B0%84.jpg)

```
JAVA IO 面向流 的 I/O 系统一次一个字节地处理数据。一个输入流产生一个字节的数据，一个输出流消费一个字
节的数据。为流式数据创建过滤器非常容易。链接几个过滤器，以便每个过滤器只负责单个复杂处理机制的一部
分，这样也是相对简单的。不利的一面是，面向流的 I/O 通常相当慢。


JAVA NIO 一个 面向块 的 I/O 系统以块的形式处理数据。每一个操作都在一步中产生或者消费一个数据块。按块处理数
据比按(流式的)字节处理数据要快得多。但是面向块的 I/O 缺少一些面向流的 I/O 所具有的优雅性和简单
性。
```

####2.1 JAVA NIO的应用场景
在像旺旺服务器这样有大量连接请求的情况下，出现的问题：

1）如果用线程池，则每个线程可能堵塞，直至数据传输完成，其他进来的请求将会阻塞，响应变慢，影响客户的使用

2）如果不用线程池，则每个连接创建一个线程，IO阻塞只是阻塞在自己的线程上，出现的问题是线程切换，线程管理，不现实。
####2.2 JAVA NIO的特点
出现了三个概念，channel、buffer、selector
channel与buffer更加具象化，面向不同的类型有不同的对应实现；selector主要是解决在一个线程中管理大量的线程，因为selector是随时轮询所有的channel的状态，如果channel中存在数据，则去读取数据到对应的buffer中，如果不存在，则不读取。

####2.3 JAVA NIO内核内存与用户内存使用
通过 Channel 获取的 I/O 数据首先要经过操作系统的 Socket 缓冲区再将数据复制到 Buffer 中，这个的操作系统缓冲区就是底层的 TCP 协议关联的 RecvQ 或者 SendQ 队列，从操作系统缓冲区到用户缓冲区复制数据比较耗性能，Buffer 提供了另外一种直接操作操作系统缓冲区的的方式即 **ByteBuffer.allocateDirector(size)**，这个方法返回的 byteBuffer 就是与底层存储空间关联的缓冲区，它的操作方式与 linux2.4 内核的 sendfile 操作方式类似。

### 五 具体接口使用：Channel Buffer

1.Channel具有以下特征（Chanel的特征与Buffer配合完成的）：

1）既可以读，也可以写,双向；而阻塞流一般是单向的

2）通道异步读写

3）通道中的数据必须先读写到Buffer，然后再处理

2.Buffer：

可读可写，由写模式切换到读模式，flip方法

flip之后，可以读得数据是之前所有读进Buffer的数据，limit重置为position，而limit代表可以读取的最大值

读取文件的一般步骤：

1）从Channel读取数据到Buffer

2）调用flip方法，改为读模式

3）从Buffer中读取数据

4）调用clear（整个Buffer清空）或者compact（未读取的数据copy到从0开始的位置，position置为数据的结束位置）方法清空缓存

重复第一个步骤，开始读取数据

如何重复读Buffer得数据？
调用wind方法，position设置为0

