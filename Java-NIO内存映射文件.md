##一 JAVA IO调用过程
JAVA IO的调用，需要通过Java线程，触发native方法，调用内核态方法，然后读取磁盘上的文件，读取到内核态，最终将数据copy到线程地址空间中。过程如下
![JAVA IO过程](https://github.com/happyfen/pic/blob/master/JAVANIO/JavaIO.jpg)

如果直接从磁盘IO读取数据，则相当于需要两次缓存的拷贝。
```
为了减少磁盘IO的操作，os层面对缓存进行了优化，即每次触发一次read操作，
会根据访问的局部性原理，提前预读数据到os缓存中。
为了减少native方法调用（系统调用，减少内核态与用户态切换的开销），
java提供的bufferedinputstream进行了缓存优化，即提前预读数据。
```

##二 JAVA NIO内存映射文件过程
JAVA NIO在将磁盘数据拷贝到线程内存的时候，不经过OS内核缓存，在初始建立内存映射的时候，线程的某一段虚拟地址（不属于堆区，该内存空间不受jvm回收影响）和文件对象的某一部分建立起映射关系。当获取这部分数据的时候，则会触发缺页异常，直接将磁盘数据拷贝到线程虚拟内存。？磁盘拷贝？不是速度很慢么？（少了拷贝到os内核缓存的步骤）

![JAVA NIO内存映射过程](https://github.com/happyfen/pic/blob/master/JAVANIO/JavaNIO%E5%86%85%E5%AD%98%E6%98%A0%E5%B0%84.jpg)

JAVA NIO内存映射分为三种模式：readonly readwrite private

readonly：只读模式

readwrite：可写模式，可写之后，磁盘文件即时生效

private：读的时候共享，若有线程写，则会拷贝一份数据到该线程的私有内存地址，并且写不反映到磁盘文件中

##三 JAVA NIO、内存映射、时间对比
|类型|内存分配|是否JVM回收|读取86M文件用时|
|---|:---|:---:|---:|---:|
|内存映射文件之映射方式|内存缓冲区|否|78ms|
|内存映射文件之DirectMemory方式|native堆（调用c语言分配）| younggc不受影响，在fullgc的时候回收|321ms|
|普通JAVA NIO|jvm堆分配|是的|468ms|

```
内存映射文件适合处理大文件？为什么小文件不适合？
```
###具体解读如下：

内存映射文件的缓冲区属于直接缓冲区，包括两种分配方式：
###1.内存映射文件实现方式：
####1）DirectMemory
（ByteBuffer.allocateDirect()），直接内存大小，默认为堆的最大值，MaxDirectMemorySize限制其分配大小；属于堆外内存（**native堆**，调用c语言的malloc，避免native堆与jvm堆之间拷贝数据）；
回收的话，直接内存不受新生代的影响，只有大量的变量bytebuffer进入老年代触发**fullgc**的时候，才会**回收直接内存**---312ms
####2）channel.map
内存映射文件（java进程直接建立起虚拟地址空间与文件对象的关联映射关系），**不属于堆区**，不受JVM参数影响，通过**系统调用unmap**回收--78ms
###2.JAVA NIO分配内存
ByteBuffer.alocate直接在jvm堆上分配内存--468ms


