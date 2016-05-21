# 什么是ExecutorService
ExecutorService 是java.util.concurrent包下的一个接口。此接口代表了一个异步执行机制，即此类在后台异步的执行一些任务。一个ExecutorService 非常类似于一个线程池。

# ExecutorService 简单的例子
先引出一个简单的例子，在后文再详细讲解。例子代码如下：

    ExecutorService executorService = Executors.newFixedThreadPool(10);

    executorService.execute(new Runnable() {
        public void run() {
            System.out.println("Asynchronous task");
        }
    });

    executorService.shutdown();

首先ExecutorService 被创建使用 newFixedThreadPool()工厂方法。即创建了一个包含10个线程的线程池执行任务。