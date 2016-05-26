# ArrayBlockingQueue 定义
ArrayBlockingQueue 类是BlockingQueue队列接口的实现类。它的元素存储在数组中。在初始化ArrayBlockingQueue时，要设定存储元素的上界。一旦设定，讲不能改变。

# ArrayBlockingQueue例子

    BlockingQueue queue = new ArrayBlockingQueue(1024);

    queue.put("1");

    Object object = queue.take();