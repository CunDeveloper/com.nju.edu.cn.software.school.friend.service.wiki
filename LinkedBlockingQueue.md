# LinkedBlockingQueue 定义
LinkedBlockingQueue 是BlockingQueue接口的实现类。LinkedBlockingQueue 的元素存储在链表结构中。元素的存储可以设置上界。如果没有设置上界，则上界最大值为：Integer.MAX_VALUE

# LinkedBlockingQueue 例子

    BlockingQueue<String> unbounded = new LinkedBlockingQueue<String>();
    BlockingQueue<String> bounded   = new LinkedBlockingQueue<String>(1024);

    bounded.put("Value");

    String value = bounded.take();
