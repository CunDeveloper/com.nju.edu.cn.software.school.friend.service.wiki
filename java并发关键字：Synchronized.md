一个java同步块是一个方法或者一段代码块使用synchronized关键字进行标记。java synchronized关键字可以避免条件竞争。
# java关键字synchronized
java 同步块可以使用synchronized进行标记。在java里一个同步块必须在一些对象上进行同步。 所有的同步块代码同步在同一个对象上每次只能有有一个线程在同步块里执行。所有其他的线程要进入同步块代码将被锁定，直到前面的那个线程退出同步块代码。
关键字synchronized可以用来标记4种不同类型的代码：
* 对象方法
* 静态方法
* 对象方法里的代码块
* 静态方法里的代码块

这些不同类型标记方法同步在不同的对象。具体使用时，根据实际决定。

# 同步在对象方法上
代码如下：

     public synchronized void add(int value){
          this.count += value;
      }

同步锁对象为当前实例对象

# 同步在静态方法上
例子代码如下：

     public static synchronized void add(int value){
          count += value;
     }

同步锁对象为当前类的class对象。

# 实例方法内部的同步块
有时我们可能不需要同步整个方法，而是同步方法中的某一段代码。java同步块在方面里面成为可能。例子代码如下：

    public void add(int value){

        synchronized(this){
           this.count += value;   
        }
      }

代码说明：注意在方法内部同步代码块时需要在synchronized关键上构造一个对象锁。在本例中，同步锁对象为当前实例对象this.

# 静态方面内部的同步块
有时我们可能不需要同步整个静态方法，而是同步静态方法中的某一段代码。我们就可以使用静态方法内部的同步块。例子代码如下：

    public class MyClass {

        public static synchronized void log1(String msg1, String msg2){
           log.writeln(msg1);
           log.writeln(msg2);
        }

  
        public static void log2(String msg1, String msg2){
           synchronized(MyClass.class){
              log.writeln(msg1);
              log.writeln(msg2);  
           }
        }
      }

代码说明：两个同步方法都同步在MyClass的类对象上。因此，在同一时刻，只有一个线程在两个方法中的任何一个中执行。

# java synchronized例子

     public class Example {
	
	    public static void main(String[] args) {
		    Counter counter = new Counter();
		    CounterThread threadA = new CounterThread(counter);
		    CounterThread threadB = new CounterThread(counter);
		    threadA.start();
		    threadB.start();
	    }
	
     }

Counter类：

    public class Counter{
     
         long count = 0;
    
         public synchronized void add(long value){
           this.count += value;
         }
      }

CounterThread类：

    public class CounterThread extends Thread{

         protected Counter counter = null;

         public CounterThread(Counter counter){
            this.counter = counter;
         }

         public void run() {
	    for(int i=0; i<10; i++){
               counter.add(i);
            }
         }
      }


