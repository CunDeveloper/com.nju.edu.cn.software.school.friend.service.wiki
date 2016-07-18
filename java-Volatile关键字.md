volatile关键字是java1.5中被引入。java volatile关键字用来标记一个java变量将被存储到主内存中。即，读取任何一个volatile变量的值都来自于计算机的主内存，写入一个volatile变量同样也被写入到主内存，而不是cpu 缓存中。

## volatile在多线程中的可见性
 
在多线程应用中，当多个线程操作一个非volatile变量时，当执行该变量时每个线程拷贝变量从主内存进入cpu缓存，这样可以显著的提高性能。如果你的计算机包含多个CPU,每个线程可能运行在不同的CPU上，即每个线程拷贝主内存变量到不同的CPU缓存上。如下图所示：
 
从上图可以看出，当执行非volatite变量时，不能保证JVM读取变量从主内存进入CPU缓存，或者把非volatile变量从cpu缓存写入到主内存。在多线程开发中，这将造成很多严重的问题。我将通过下面的例子进行解释。

想象一下当两个或者多个线程访问一个共享对象的count的变量如下：

    public class SharedObject {

        public int counter = 0;

    }

假定当Thread1增加了counter变量，但同时Thread 2可能在读counter变量。如果counter变量是非volatile变量，那么不能保证counter变量从CPU缓存写入到主内存。即CPU缓存中的counter值不等于主内存中的值。如下图所示：
 

从上图可以看出，存在的问题是线程们不能看到一个最新变量的值，因为另一个更新此变量的线程没有把最新值写入到主内存，这也可以称作可见性问题，即一个线程的更新变量的值对其他线程不可见。

我们可以定义counter变量为volatile,这样此变量的最新值将会立即写入到主内存，同时读取此变量时讲直接从主内存中读出。counter变量的定义如下：

     public class SharedObject {

         public volatile int counter = 0;

     }

