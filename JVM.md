https://segmentfault.com/a/1190000013509330
https://blog.csdn.net/column/details/14851.html
https://blog.csdn.net/renfufei/article/details/54885190
https://blog.csdn.net/renfufei/article/details/53432995
https://blog.csdn.net/kdy527/article/details/79871839
https://blog.csdn.net/youyou1543724847/article/details/52733325
https://www.cnblogs.com/myna/p/7573843.html

# 内存模型

# jvm栈

# 

## Java 垃圾定义与判断算法

# 何时引起gc

# gc针对的空间

# jconsole, jms, jstat
```
jstat -gc -t 31201 1s
```
ParallelScavenge收集器的目标则是达到一个可控制的吞吐量
吞吐量 = 运行用户代码时间 /（运行用户代码时间 + 垃圾收集时间）

# 启动参数 

               YGC与FGC 都会导致程序jvm中程序的中断

               调整jvm参数可以改变jvm的gc策略, 减少程序的gc工作.
## 常用的配置
   
       -Xms: 初始申请的堆大小
       -Xmx: 最大堆大小
       -Xmn: eden+ 2 survivor space
       -XX:perm: 设置持久带初始值(1/64)
       -XX:MaxPermSize: 持久带最大值(1/4)
       -Xss: 线程的栈的大小
       -XX:NewRatio: 年轻代与老年代的比例
       -XX:SurvivorRatio: Eden区与Survivor区的大小比值       
       -XX:+PrintGC: 输出gc日志:  [GC 118250K->113543K(130112K), 0.0094143 secs]
       -XX:+PrintGCDetails
[更多配置详解](https://www.cnblogs.com/redcreen/archive/2011/05/04/2037057.html)

    
# 内存结构
![jvm](https://github.com/qiongweirengithub/studyRecord/blob/master/r_sun-jdk-memory-area1.PNG)
![jvmstruct](https://github.com/qiongweirengithub/studyRecord/blob/master/jvmStruct.jpg)
![jvmstruct2](https://github.com/qiongweirengithub/studyRecord/blob/master/jvmStruct2.jpg)
## 堆(heap)和非堆(non-heap)
 
         堆:   jvm运行时根据参数开辟的, 作用是供代码使用的. (比如 new 的对象)
         非堆: jvm自己使用的, 包括方法区,jvm内部优化(jit编译缓存所需的内存), 类结构(运行时常量池,字段,方法数据等),
                               以及 方法 和 构造方法 的代码都在非堆内存中.
## 内存模型
 
         1. 程序计数器(解释器通过其读取指令(控制流程), 线程恢复时, 通过此获取上次执行到的位置)
                (1) 存在与一块较小的内存空间
                (2) 线程私有的
                (3) 生命周期随着线程的创建而创建，随着线程的结束而死亡。 

         2. 方法栈(虚拟机栈)
                jvm虚拟机栈是, 即将运行的Java方法(重点-方法-即将运行)运行时的内存模型(帧栈). 
![java方法栈](https://github.com/qiongweirengithub/studyRecord/blob/master/threadstack.png)

         3. 本地方法栈 ? 
         4. 方法区
![methodarea](https://github.com/qiongweirengithub/studyRecord/blob/master/jvmmethodArea.png)

         5. 堆
![heapFeacher](https://github.com/qiongweirengithub/studyRecord/blob/master/heapFeature.png)

## jvm所有线程共享数据区域
![shareArea](https://github.com/qiongweirengithub/studyRecord/blob/master/jvmShareArea.jpg)


# GC触发机制

       相关名词 : minor gc;  young gc; major gc ; full gc
       1. minor gc : 年轻代gc, 所有线程均停, 时间很短, 
                     Eden空间不足时触发, 将幸存对象转移至 survivor, 就是在Eden和FromSpace或ToSpace之间copy
                     采用的策略是: Copying算法进行回收

       2. major gc : 老年代gc, 
                     采用的策略是: 采用标记(Mark)算法来进行回收


       n. gc 垃圾收集器
             1. 串行gc(SerialGC), 一个线程去回收, 新生代复制算法、老年代标记-压缩, 垃圾收集的过程中会Stop The World（服务暂停）,  -XX:+UseSerialGC

             2. 并行gc(ParNew) , 新生代并行，老年代串行, -XX:+UseParNewGC, 或者限制线程个数: -XX:ParallelGCThreads 限制线程数量
             3. Parallel Scavenge收集器类似ParNew收集器, 吞吐量。可以通过参数来打开自适应调节策略, 目的是优化吞吐量, -XX:+UseParallelGC

             4. CMS(Concurrent Mark Sweep)收集器, 获取最短回收停顿时间为目标的收集器, 
                分为四个阶段(CMS initial mark(stoptheword), CMS concurrent mark, CMS remark(stoptheword), CMS concurrent sweep)
                 并发收集、低停顿 , 但是会造成大量碎片, 并发阶段会降低吞吐量
                 -XX:+UseConcMarkSweepGC, -XX:+CMSFullGCsBeforeCompaction, -XX:ParallelCMSThreads

             5. G1收集器


## gc定位垃圾对象

[引用计数算法与可达性算法](https://www.zhihu.com/question/21539353/answer/18596488)
          
## gc 引起的内存泄露问题
[内存泄露分析](https://www.cnblogs.com/clarke157/p/7903660.html)

# 参考博文链接
[参考博文](https://www.cnblogs.com/SaraMoring/p/5713732.html)

[参考博文](https://www.zhihu.com/question/21539353/answer/18596488)

[参考博文](https://www.cnblogs.com/xing901022/p/7725961.html)

[收集器](https://www.cnblogs.com/ityouknow/p/5614961.html)

[示例引起各种问题](https://www.cnblogs.com/hzhtracy/p/4574823.html)

[GC日志分析](https://blog.csdn.net/wanglha/article/details/48713217)



The finally Block

The finally block always executes when the try block exits. This ensures that the finally block is executed even if an unexpected exception occurs. But finally is useful for more than just exception handling — it allows the programmer to avoid having cleanup code accidentally bypassed by a return,continue, or break. Putting cleanup code in a finally block is always a good practice, even when no exceptions are anticipated.

Note: If the JVM exits while the try or catch code is being executed, then the finally block may not execute. Likewise, if the thread executing the try or catch code is interrupted or killed, the finally block may not execute even though the application as a whole continues.

