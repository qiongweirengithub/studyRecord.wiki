# native 实现

     1. java代码 无法直接访问系统层(硬件)
     2. native方法扩展java程序的功能
     3. native方法是java程序的c语言接口
     4. 
  


# Unsafe

      1. 内存任意位置的读写数据
      2. CAS操作

## 获取方式 : 

     1.  UNSAFE = sun.misc.Unsafe.getUnsafe();

## 相关操作 : 

     1. put*() / get*
     2. *Memory*()
     3. compareAndSwap*()
     4. park() / unpark()             -> 当前线程是否挂起(可以参数指定时间)
     5. getAndAdd() / getAndSet()
     6. monitorEnter(Object) / monitorExit(object)    -> 提供对sychronized的支持

    注释: 
       park将一个线程进行挂起是通过park方法实现的，调用 park后，线程将一直阻塞直到超时或者中断等条件出现.
       unpark可以终止一个挂起的线程，使其恢复正常.
       整个并发框架中对线程的挂起操作被封装在 LockSupport类中， 但最终都调用了Unsafe.park()方法


## 常用函数: 
 
    1. UNSAFE.putObject(this, itemOffset, item);
    2. UNSAFE.compareAndSwapInt()

[博客](https://www.cnblogs.com/suxuan/p/4948608.html)


# concurrentLikedQueue

![add](https://github.com/qiongweirengithub/studyRecord/blob/master/concurrentLinkedQueue-add.png)

![offer](https://github.com/qiongweirengithub/studyRecord/blob/master/concurrentLinkedQueue-offer.png)

![forloop](https://github.com/qiongweirengithub/studyRecord/blob/master/concurrentLinkedQueue-forloop.png)

![unsafemanage](https://github.com/qiongweirengithub/studyRecord/blob/master/concurrentLinkedQueue-unsafemanage.png)


# AQS

    1. AQS只是一个框架，具体资源的获取/释放方式交由自定义同步器去实现吗
    2. AQS这里只定义了一个接口，具体资源的获取交由自定义同步器去实现了（通过state的get/set/CAS控制资源的访问）

![AQS框架原理分析](https://github.com/qiongweirengithub/studyRecord/blob/master/AQSfunctionColor.png)
[博客源码原理分析](http://www.cnblogs.com/waterystone/p/4920797.html)


