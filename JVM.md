# 启动参数 

               YGC与FGC 都会导致程序jvm中程序的中断

               调整jvm参数可以改变jvm的gc策略, 减少程序的gc工作.
              
               
# 内存结构
![jvm](https://github.com/qiongweirengithub/studyRecord/blob/master/r_sun-jdk-memory-area1.PNG)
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



          
