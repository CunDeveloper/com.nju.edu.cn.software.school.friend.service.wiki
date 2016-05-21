# CountDownLatch定义
CountDownLatch是一个java.util.concurrent包下的并发类。此类允许一个或者多个线程等待一批操作完成后再去执行。一个CountDownLatch初始化使用一个count值。此值每次减一通过调用方法countDown()。线程调用await()方法将对线程进行阻塞直到count的值为0。

# 举例
下面将举一个简单的例子。Decrementer 在CountDownLatch上调用countDown()3次后，CountDownLatch上的count值才变为0，正在等待的Waiter将被释放从CountDownLatch的await()阻塞方法上。

    CountDownLatch latch = new CountDownLatch(3);
    Waiter waiter = new Waiter(latch);
    new Thread(waiter).start();
    Decrementer decrementer = new Decrementer(latch);
    new Thread(decrementer).start();

Waiter类如下：

     public static class Waiter implements Runnable {
	CountDownLatch latch = null;
		
	public Waiter(CountDownLatch latch) {
		this.latch = latch;
	}
	@Override
	public void run() {
		// TODO Auto-generated method stub
		try {
			latch.await();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		System.out.print("Waiter release");
	}
		
    }


Decrementer类如下：

      public static class Decrementer implements Runnable {

	private CountDownLatch latch;
	public Decrementer(CountDownLatch latch) {
		this.latch = latch;
	}
	@Override
	public void run() {
		// TODO Auto-generated method stub
		try {
			Thread.sleep(1000);
			latch.countDown();
			System.out.println("countDown 3");
			Thread.sleep(1000);
			latch.countDown();
			System.out.println("countDown 2");
			Thread.sleep(1000);
			latch.countDown();
			System.out.println("countDown 1");
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	   }
		
     }