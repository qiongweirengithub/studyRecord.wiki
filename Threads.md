# 线程

    线程状态 : 

# 线程池
## 相关包
 
     java.util.concurrent.*  

## 创建方式 

     (1).  ExcutorService pool = Executors.newFixedThreadPool(int);
     (2).  ExecutorService executorService2 = new ThreadPoolExecutor(corePollSize, maxiMumPoolSize, keepAliveTime, timeUnit, blockingRunnableQueue, threadFactory, rejectHandler);
        .....

## ThreadPoolExecutor

   

## ScheduledExecutorService 分析
 
       
      








https://www.cnblogs.com/nullzx/archive/2016/02/14/5188890.html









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

    @Override public List<Model> getAbnormalOrder(List<Model> ttsOrders, String domain) {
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
            futures = executorService.invokeAll(workers);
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