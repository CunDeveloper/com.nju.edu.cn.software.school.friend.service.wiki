# CyclicBarrier 定义
CyclicBarrier 是java.util.concurrent下并发类。此类是用来实现同步机制在一组线程上。即此类是一个障碍，在别的线程到达之前，所有的线程必须进行等待。只用当所有的线程到达某一点后，任何线程可以继续执行。执行图如下：

![](com.nju.edu.cn.software.school.friend.service/1550b00163db737923c3c0d6988e064d.jpg)