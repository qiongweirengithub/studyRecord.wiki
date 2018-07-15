# Thread & ThreadLocal & threadPool

![关系图](https://github.com/qiongweirengithub/studyRecord/blob/master/Thread-threadLocal-ThreadPool.png)




# 线程

    线程状态 : 
![线程状态](https://github.com/qiongweirengithub/studyRecord/blob/master/ThreadStatus.png)

[线程中断,休眠,让步, 合并,](https://blog.csdn.net/ghsau/article/details/17560467)
 
## 线程打断机制

    1. 尽量不要使用stop()方法.
    2. 使用interupt(), 发送中断信号, 改变被调用线程的运行状态.
       (1). 调用线程的interupt()方法, 会抛出了InterruptedException异常, 抛出异常之后线程的状态马上就会被置为非中断状态，如果catch语句没有处理异常，则下一 次循环中isInterrupted()为false，线程会继续执行，可能你N次抛出异常，也无法让线程停止。
       (2). double check , 通过使用状态判断线程的打断情况. 

[正确打断线程](https://blog.csdn.net/oscar999/article/details/1755759)

[线程中断测试](https://blog.csdn.net/sunxing007/article/details/9123363)

    3. 被打断的线程的理解: 
        对于非阻塞中的线程, 只是改变了中断状态, 即Thread.isInterrupted()将返回true; 
        对于可取消的阻塞状态中的线程, 比如等待在这些函数上的线程, Thread.sleep(), Object.wait(), Thread.join(), 这个线程收到中断信号后, 会抛出InterruptedException, 同时会把中断状态置回为false.注意是设置为false.
        尝试获取一个内部锁的操作（进入一个 synchronized 块）是不能被中断的，

## 线程间通信 

     wait/notify机制 
        使用了Object类的 wait() 和 notify() 方法。
        (1) 线程公用一个lock, 等待的线程调用lock.wait(), 运行的线程调用lock.notify(), 唤醒等待的线程.
        (2) wait会释放占有的锁,notify和notifyAll不会释放占用的锁.
     
     condition : wait()/signal() 机制
[Condition队列分析](https://blog.csdn.net/fuyuwei2015/article/details/72602182)        

# 线程池
## 相关包
 
     java.util.concurrent.*  

## 创建方式 

     (1).  ExcutorService pool = Executors.newFixedThreadPool(int);
     (2).  ExecutorService executorService2 = new ThreadPoolExecutor(corePollSize, maxiMumPoolSize, keepAliveTime, timeUnit, blockingRunnableQueue, threadFactory, rejectHandler);
        .....

## ThreadPoolExecutor
![架构](https://github.com/qiongweirengithub/studyRecord/blob/master/ThreadPoolExecutor.png)
   

## ScheduledExecutorService 分析
![架构](https://github.com/qiongweirengithub/studyRecord/blob/master/ScheduledThreadPoolExecutor.png)
![架构](https://github.com/qiongweirengithub/studyRecord/blob/master/ScheduledThreadPoolExecutor2.png)

[ScheduledThreadPool分析](https://www.cnblogs.com/nullzx/archive/2016/02/14/5188890.html)








```
package com.qunar.flight.pifa.self.refund.ticket.service.ordercheck.checkimpl;

import com.google.common.collect.Lists;
import com.qunar.flight.pifa.self.refund.ticket.service.ordercheck.TtsOrder;
import org.joda.time.DateTimeConstants;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.util.Iterator;
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;

/**
 * 多线程订单检测
 *
 * @author qunar-qw
 * @date 18-5-3
 */
@Service(value = "MtOrderChecker")
public class MtOrderChecker extends AbstractChecker {

    private static final Logger logger = LoggerFactory.getLogger(MtOrderChecker.class);

    private static final int MAX_THREAD = 10;

    private static final int TASK_SIZE = 200;

    /**
     * newCopyOnWriteArrayList, 保证添加时的线程安全
     */
    private static  List<TtsOrder> abnormalTtsOrders = Lists.newCopyOnWriteArrayList();

    @Override 
public List<Model> getAbnormalOrder(List<Model> ttsOrders, String domain) {
        abnormalTtsOrders.clear();
        List<Task> tasks = Lists.newArrayList();

        int subListHead = 0;
        int subListTail = subListHead + TASK_SIZE;
        subListTail = subListTail >= ttsOrders.size() ? ttsOrders.size() : subListTail;

        /**
         * 生成任务列表
         */
        while (subListTail <= ttsOrders.size() && subListHead < ttsOrders.size()) {

            Task singleTask = new Task();
            singleTask.setDomain(domain);
            singleTask.setTtsOrders(ttsOrders.subList(subListHead, subListTail));
            tasks.add(singleTask);
            subListHead = subListTail;
            subListTail = subListHead + TASK_SIZE;
            subListTail = subListTail >= ttsOrders.size() ? ttsOrders.size() : subListTail;

        }

        /**
         * 任务派发
         */
        dispatchTask(tasks);

        return abnormalTtsOrders;
    }

    private void dispatchTask(List<Task> tasks) {

        ExecutorService executorService = Executors.newFixedThreadPool(MAX_THREAD);

        int dispachedId = 0;

        List<Worker> workers = Lists.newArrayList();

        /**
         * 生成任务线程
         */
        while (dispachedId < tasks.size()) {

            Worker worker = new Worker();
            worker.setTask(tasks.get(dispachedId));
            workers.add(worker);
            dispachedId++;
        }

        /**
         * 执行所有任务线程
         */
        List<Future<Integer>> futures = Lists.newArrayList();
        try {
            // 等待指定时间后, 线程池会调用 所有线程的cancel, 执行线程的Interupt(), 打断线程, 并抛出异常.
            // invokeAll 的源码, finally{} , 调用FutureTask.cancel()  -> t.interrupt();
            futures = executorService.invokeAll(workers, 100, TimeUnit.SECONDS);
        } catch (InterruptedException e) {
            logger.error("线程池被打断", e);
        }

        executorService.shutdown();

    }

    class Worker implements Callable<Integer> {

        private final Logger logger = LoggerFactory.getLogger(Worker.class);

        private Task task;

        public Task getTask() {
            return task;
        }

        public void setTask(Task task) {
            this.task = task;
        }

        @Override public Integer call() throws Exception {
            List<TtsOrder> filtedOrder = filterAbnormalOrder(task.getTtsOrders(), task.getDomain());
            abnormalTtsOrders.addAll(filtedOrder);
            return 1;
        }
    }

    class Task {

        private List<TtsOrder> ttsOrders;

        private String domain;

        public String getDomain() {
            return domain;
        }

        public void setDomain(String domain) {
            this.domain = domain;
        }

        public List<TtsOrder> getTtsOrders() {
            return ttsOrders;
        }

        public void setTtsOrders(List<TtsOrder> ttsOrders) {
            this.ttsOrders = ttsOrders;
        }
    }

    public static void main(String[] args) {

        int size = 1000;
        List<TtsOrder> ttsOrders = Lists.newArrayList();
        for (int i = 0; i < size; i++) {
            ttsOrders.add(new TtsOrder());
        }

        MtOrderChecker checker = new MtOrderChecker();
        checker.getAbnormalOrder(ttsOrders, "xep");

    }

}
```

## 线程之间通信(condition篇)
```
public class ConditionTest {

    public static void main(String[] args) {

     final BlockQueue<String> blockQueue = new BlockQueue<>();
     Producer producer = new Producer(blockQueue);
     Consumer consumer = new Consumer(blockQueue);

        Runnable monitor = () -> {
            for(;;) {
                System.out.println("xx" + blockQueue.getQueueSize());
                try {
                    TimeUnit.SECONDS.sleep(1);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        };

        ExecutorService executor = Executors.newFixedThreadPool(1);

        executor.submit(monitor);

        // executor.shutdown() -> 直接关闭线程池, 不等待.
        // 等待所有线程执行完毕, 发出shutdown信号
        try {
            executor.awaitTermination(10, TimeUnit.SECONDS);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        producer.start();
        consumer.start();

    }
}


class BlockQueue<T> {

    private  List<T> queue = Lists.newArrayList();

    private static int queueSize = 10;

    private ReentrantLock lock = new ReentrantLock();

    private Condition notfullCondition = lock.newCondition();
    private Condition isEmptyCondition = lock.newCondition();

    public  int getQueueSize() {
        return queue.size();
    }

    public boolean put(T item) throws InterruptedException {
        lock.lock();
        try {
            if(queue.size() < queueSize) {
                queue.add(item);
                isEmptyCondition.signal();
            } else {
                notfullCondition.await();
            }
        } finally {
            lock.unlock();
        }
        return true;
    }
    public T take() throws InterruptedException {
        lock.lock();
        try {
            if(queue.size() == 0) {
                isEmptyCondition.await();
            }
            T obj = queue.remove(0);
            notfullCondition.signal();
            return obj;

        } finally {
            lock.unlock();
        }

    }
}


class Producer {

    private BlockQueue<String> queue;

    public Producer(BlockQueue<String> queue) {
        this.queue = queue;
    }

    public void start() {

        ThreadFactory threadFactory = new ThreadFactoryBuilder().setNameFormat("producer-%d").build();

        ScheduledExecutorService scheduledTask = new ScheduledThreadPoolExecutor(2, threadFactory);

        scheduledTask.scheduleAtFixedRate(new Worker(queue), 0, 300, TimeUnit.MILLISECONDS);

    }

    class Worker implements Runnable {

        private BlockQueue<String> queue;

        public Worker(BlockQueue<String> queue) {
            this.queue = queue;
        }

        @Override
        public void run() {
            try {
                System.out.println(Thread.currentThread() + "producing");
                queue.put("producer");
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}

class Consumer {

    private BlockQueue queue;

    public Consumer(BlockQueue queue) {
        this.queue = queue;
    }

    public void start() {
        ThreadFactory threadFactory = new ThreadFactoryBuilder().setNameFormat("producer-%d").build();

        ScheduledExecutorService scheduledTask = new ScheduledThreadPoolExecutor(2, threadFactory);

        scheduledTask.scheduleAtFixedRate(new Worker(queue), 0, 1000, TimeUnit.MILLISECONDS);
        scheduledTask.scheduleAtFixedRate(new Worker(queue), 0, 500, TimeUnit.MILLISECONDS);

    }

    class Worker implements Runnable {

        private BlockQueue queue;

        public Worker(BlockQueue queue) {
            this.queue = queue;
        }

        @Override public void run() {
            try {
                System.out.println(Thread.currentThread() + "consuming");
                queue.take();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

}

```


# 线程之 Future 框架设计分析 
## Future与Future实现
![Future与FutureTask](https://github.com/qiongweirengithub/studyRecord/blob/master/FutureTaskStruct.png)

[FutureTask源码分析(get()阻塞原理)](https://www.jianshu.com/p/1dd951412ff5)
## FutureTask 分析

   FutureTask的状态 : 

![status](https://github.com/qiongweirengithub/studyRecord/blob/master/FutureTaskStates2.png)

### 状态流转函数-> run():

    new： 新建一个FutureTask实例时的状态
    completing： 该任务（FutureTask对象被执行，调用run()方法）被执行，run()方法执行完之后的状态
    normal： run()方法，正常执行完
    exceptional： run()方法，抛出异常
    cancelled： 调用任务的cancel(false)方法
    interrupting： 调用任务的cancel(true)方法的中间状态，后续讲解与interruputed的不同
    interrupted： 调用cacel(true)方法时，中断执行任务的线程
    作者：逍遥无极
    链接：https://www.jianshu.com/p/36f8f3b8ee55
    來源：简书
[Future分析博客](https://www.jianshu.com/p/36f8f3b8ee55)
 
![status](https://github.com/qiongweirengithub/studyRecord/blob/master/FutureTaskStates.png)


##  Executor(执行器) -> Future如何与Callable关联
  
    1. Future接口的实现是FutureTask
    2. callable 通过 Executor进行封装产生FutureTask
    3. 以及封装过程
![relationship](https://github.com/qiongweirengithub/studyRecord/blob/master/Future%26Executor.png)
![wrapCallable](https://github.com/qiongweirengithub/studyRecord/blob/master/AbstractExecutorService%23submit.png)
    

## guava FutureListener  ->  Future接口的另一个实现.

## 封装适合自己使用的 userdefineFuture, userdefinedExecutor, userdefinedCallerble

    1. UserdefinedCallable extend Calleble {
        ...
        @overrite
        V callble() { pre(), .., after()}
      }

    3. UserdefinedFuture extend DefinedFuture implments Future {
          @overwrite get() {pre(), ..., after()}
      }

    2. UserdefinedExecutor implmemnts Excutors {
        private final ExecutorService impl;
        UserdefinedExecutor(Executors){impl=Executors}
      
        @overwrite ...
        UserdefinedFuture = submit(Callble) {return wrap(callble)} 
        .....
      }

    


# sun.misc.Unsafe
[Unsafe 操作](http://www.cnblogs.com/mickole/articles/3757278.html)

