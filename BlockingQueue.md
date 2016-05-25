# BlockingQueue 定义
BlockingQueue是一个线程安全的队列接口在java.util.concurrent包下。

# BlockingQueue使用
BlockingQueue典型的场景是一个线程在生产对象，另一个线程在消费对象。场景图如下：
   ![](http://115.159.186.158:8080/SchoolFriend/blocking-queue.png)

图解释：生产者线程源源不断的制造对象，并插入到队列中。当插入队列达到队列上限时，生产者线程将被阻塞，直到消费者线程从队列中取出对象。
消费者线程源源不断的从队列中取出对象并消费。直到队列为空，当队列为空时，消费者线程将被阻塞，直到生产者线程插入对象到队列中。

# BlockingQueue队列接口的方法
![](http://115.159.186.158:8080/SchoolFriend/blocking_function.png)