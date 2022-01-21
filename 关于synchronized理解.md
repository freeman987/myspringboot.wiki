1,select模型，使用的是数组来存储Socket连接文件描述符，容量是固定的，需要通过轮询来判断是否 发生了IO事件
2,poll模型，使用的是链表来存储Socket连接文件描述符，容量是不固定的，同样需要通过轮询来判断是 否发生了IO事件
3,epoll模型，epoll和poll是完全不同的，epoll是一种事件通知模型，当发生了IO事件时，应用程序才进 行IO操作，不需要像poll模型那样主动去轮询



------------------------------------------

java可重入锁-ReentrantLock和synchronized
lock和synchronized都是可重入锁，线程A获取“同一个锁”锁住的2个不同方法a和b，就不用a方法重新释放，b方法再获取。lock.getHoldCount()，计数重复的次数。解锁unlock的次数也要多次。
synchronized methodA()调用synchronized methodB()，计数器变为2。
https://www.cnblogs.com/ganchuanpu/p/7797263.html

需要特别注意另外一种情况，当子类继承父类时，子类也是可以通过可重入锁调用父类的同步方法。注意由于synchronized是基于monitor实现的，因此每次重入，monitor中的计数器仍会加1。退出一层synchronized代码减1，直到为0别的线程才可以获得monitor。

synchronized关键字不支持继承。但是子类方法调用父类带有synchronized的父类方法，那么子类也有synchronized效果，效果作用在子类方法上的。https://www.jianshu.com/p/7b6ea2c14ba9

https://blog.csdn.net/fluke2015/article/details/105092093
谁调用方法谁作为锁，所以这个一定是子类对象，那么super.doSomething()这个方法一定也是子类对象，至于理解么：
可以认为即便是继承创建了父类对象，并把父类对象的引用交给了子类，但是在super.去调用方法的时候JVM认为调用者依然是子类。

------------------
synchronize(this){}在非静态方法里。
synchronize(XXX.class){}在静态方法里。

C{
private synchronized int c1(){}
private synchronized int c2(){}
}

Thread a1= new Thread(t);
Thread a2= new Thread(t);

a1->c1和a2->c2会同步。c1和c2不会同时执行。
synchronized加在普通方法上默认是锁住整个this对象的。和synchronized(this)效果类似。不同方法c1和c2也是互斥的，不能同时执行。
=========================
synchronized抛出1/0异常会自动释放锁，wait被中断也释放锁，sleep被中断不释放锁。
lock抛出异常不会自动释放锁，需要手动释放锁。


lock()方法不可被中断，发生1/0异常时不释放锁，必须手动unlock释放锁。用if语句判断超时了是否获得锁。
（lock不加超时参数，代表无限长时间一直等待），
（trylock加超时参数）。

trylock可以被中断。
if(trylock){
try{1/0}finally{unlock}
}else{}


lockInterrupt，（无限长时间一直等待），可中断，发生1/0异常时或者中断异常时不释放锁，必须手动unlock释放锁。一个是等锁的过程中发生中断异常，一个是执行sleep()过程中发生中断异常。
try{
lockInterrrupt();
try{sleep}catch(InterruptException){}finally{sleep时候的异常需要unlock}
}catch(InterruptException){}finally{等锁发生异常，不需要unlock}
------------------


最后
1，isInterrupted不清除中断标记，aThread.isInterrupted()调用，a线程调用，只用来判断a线程的状态。
2，静态函数interrupted清除中断标记。b线程中有条语句Thread.interrupted()或者a.interrupted()，其实是用来判断b的中断状态，谁（b）调用这个语句，就是判断谁的线程状态。这地方不是判断a的状态的。

===========================
synchronized等待锁的过程中(BLOCKED)不允许中断，如果另外一个线程b一直不释放锁，那么这个等待锁的线程a会一直等待下去，a不可被中断所以无法停止等待。

1，对于普通的中断，a获得锁后的runnning执行过程中,允许被中断a.interrupt()，通过isInterrupted判断决定后续执行，
如果不判断，线程会一直执行，普通的中断并不会释放锁。

2，对于在wait，sleep时候的中断，中断异常通过try catch得到。try catch响应中断后，便会把中断标记为清除。try catch必须放在while外面。
wait会释放锁，sleep不会释放锁。wait和sleep类似，对于被interrupt时候，都需要手动catch(InterrruptException)。

wait自身会释放锁，发生中断时，线程a会从waiting变成blocked状态，此时通过catch(InterrupException)捕获，blocked状态会持续一阵子，必须等到另外一线程b执行完了释放锁了，a才执行到catch(InterrupException)里的语句。blocked状态不需要notify，notify只对wait状态有效。只要其他线程执行完后释放锁，线程a会自动获得锁（无需notify）。

sleep发生中断不释放锁，此时通过catch(InterrupException)捕获。锁在sleep发生异常时没释放，sleep被中断后进入catch逻辑，所以又变成了running状态。

3，对于1/0异常，如果线程自身没有try catch，线程会自动终止，自动释放锁。

4，线程a在wait状态被notify后会变成blocked状态。如果其他线程释放锁，a获得锁再会变成runnable状态。A如果没有机会执行，就是blocked状态。

notify仅唤醒一个线程并允许它去获得锁的意愿。唤醒正在等待对象监视器的单个线程。如果有多个线程，“随机”唤醒其中一个线程。
wait,notify必须放在synchronized代码块里面用，不能没有synchronized单独使用。A线程里object.wait是释放锁object。在B线程里object.notify唤醒线程A线程，A从waiting变成blocked状态，虽然B调用了object.notify，但是B并没有立即释放锁object，B等到跳出synchronized才释放锁。

线程synchronized是进入blocked状态，有获得锁的意愿。
A线程synchronized体里执行再进行wait，A会进入waiting状态。
A waiting时，如果B没有notify，即使别的B线程释放锁，A也不会获得锁，因为waiging状态不能直接获得锁。

notify/notifyall/interrupt会使线程从wating状态转成blocked状态。


5，UncaughtExceptionHandler可以捕获1除以0异常，但不能捕获InterruptException异常。
6，UncaughtExceptionHandler是无法捕获“在线程中已经用try catch获得异常”。

===================================================
CoCurrentHashMap1.7分段锁Reentranlock，1.8CAS+synchronized。
put： CAS for循环放元素。synchronized扩容。
-----------------------------------
synchronized面试
https://blog.csdn.net/weixin_38481963/article/details/88384493

-------------------------
重量级锁：monitorObject（count，owner，entryset，waitset）
锁升级的过程不可逆：无锁-偏向锁-轻量级锁-重量级锁。

  ObjectMonitor() {
    _header       = NULL;
    _count        = 0;
    _waiters      = 0,
    _recursions   = 0;  // 线程重入次数
    _object       = NULL;  // 存储Monitor对象
    _owner        = NULL;  // 持有当前线程的owner
    _WaitSet      = NULL;  // wait状态的线程列表
    _WaitSetLock  = 0 ;
    _Responsible  = NULL ;
    _succ         = NULL ;
    _cxq          = NULL ;  // 单向列表
    FreeNext      = NULL ;
    _EntryList    = NULL ;  // 处于等待锁状态block状态的线程列表
    _SpinFreq     = 0 ;
    _SpinClock    = 0 ;
    OwnerIsThread = 0 ;
    _previous_owner_tid = 0;
  }

重量级锁也就是通常说synchronized的对象锁，锁标识位为10，其中指针指向的是monitor对象（也称为管程或监视器锁）的起始地址。每个对象都存在着一个 monitor 与之关联，对象与其 monitor 之间的关系有存在多种实现方式，如monitor可以与对象一起创建销毁或当线程试图获取对象锁时自动生成，但当一个 monitor 被某个线程持有后，它便处于锁定状态。在Java虚拟机(HotSpot)中，monitor是由ObjectMonitor实现的。

_WaitSet 和 _EntryList，用来保存ObjectWaiter对象列表( 每个等待锁的线程都会被封装成ObjectWaiter对象)，_owner指向持有ObjectMonitor对象的线程，当多个线程同时访问一段同步代码时，首先会进入 _EntryList 集合，当线程获取到对象的monitor 后进入 _Owner 区域并把monitor中的owner变量设置为当前线程同时monitor中的计数器count加1，若线程调用 wait() 方法，将释放当前持有的monitor，owner变量恢复为null，count自减1，同时该线程进入 WaitSe t集合中等待被唤醒。若当前线程执行完毕也将释放monitor(锁)并复位变量的值，以便其他线程进入获取monitor(锁)。

同步语句块的实现使用的是monitorenter 和 monitorexit 指令，其中monitorenter指令指向同步代码块的开始位置，monitorexit指令则指明同步代码块的结束位置，当执行monitorenter指令时，当前线程将试图获取 objectref(即对象锁) 所对应的 monitor 的持有权，当 objectref 的 monitor 的进入计数器为 0，那线程可以成功取得 monitor，并将计数器值设置为 1，取锁成功。

方法级的同步是隐式，即无需通过字节码指令来控制的，它实现在方法调用和返回操作之中。JVM可以从方法常量池中的方法表结构(method_info Structure) 中的 ACC_SYNCHRONIZED 访问标志区分一个方法是否同步方法。当方法调用时，调用指令将会 检查方法的 ACC_SYNCHRONIZED 访问标志是否被设置，如果设置了，执行线程将先持有monitor（虚拟机规范中用的是管程一词）， 然后再执行方法，最后再方法完成(无论是正常完成还是非正常完成)时释放monitor。

monitor对象存在于每个Java对象的对象头中(存储的指针的指向)，synchronized锁便是通过这种方式获取锁的，也是为什么Java中任意对象可以作为锁的原因，同时也是notify/notifyAll/wait等方法存在于顶级对象Object中的原因(关于这点稍后还会进行分析)。

-----------------
对象：对象头+实例数据+填充对齐字段
Java对象头（12或者16）=Mark Word(8个字节)+Class Metadata Address（4或者8个字节）
Mark Word在默认情况下无锁。存储着对象的HashCode、分代年龄、锁标记位。

无锁，偏向锁，轻量级锁，重量级锁，GC。

-----------------
1，偏向锁：TreadId
2，轻量级锁：指向锁记录的指针----栈中Lock Record（MarkWord的拷贝）
3，重量级锁：指向重量级锁的指针----monitorObject（count，owner，entryset，waitset）

偏向锁
由同一线程多次获得，因此为了减少同一线程获取锁。如果一个线程获得了锁，那么锁就进入偏向模式，此时Mark Word 的结构也变为偏向锁结构，当这个线程再次请求锁时，无需再做任何同步操作，即获取锁的过程，这样就省去了大量有关锁申请的操作，从而也就提供程序的性能。


轻量级锁能够提升程序性能的依据是“对绝大部分的锁，在整个同步周期内都不存在竞争”，注意这是经验数据。需要了解的是，轻量级锁所适应的场景是线程交替执行同步块的场合，如果存在同一时间访问同一锁的场合，就会导致轻量级锁膨胀为重量级锁。

轻量级锁失败后，虚拟机为了避免线程真实地在操作系统层面挂起，还会进行一项称为自旋锁的优化手段。一般不会太久，可能是50个循环或100循环，在经过若干次循环后，如果得到锁，就顺利进入临界区。如果得到锁，就顺利进入临界区。如果还不能获得锁，那就会将线程在操作系统层面挂起，这就是自旋锁的优化方式，这种方式确实也是可以提升效率的。最后没办法也就只能升级为重量级锁了。



-----------------------------
synchronized的自旋锁、偏向锁、轻量级锁、重量级锁，分别介绍和联系 

1. 偏向锁:在锁对象的对象头中记录一下当前获取到该锁的线程ID，该线程下次如果又来获取该锁就可以直接获取到了。
2. 轻量级锁:由偏向锁升级而来，当一个线程获取到锁后，此时这把锁是偏向锁，此时如果有第二个线程来竞争锁，偏向锁就会升级为轻量级锁，之所以叫轻量级锁，是为了和重量级锁区分开来，轻量级锁底层是通过自旋来实现的，并不会阻塞线程。
3. 如果自旋次数过多仍然没有获取到锁，则会升级为重量级锁，重量级锁会导致线程阻塞。
4. 自旋锁:自旋锁就是线程在获取锁的过程中，不会去阻塞线程，也就无所谓唤醒线程，
阻塞和唤醒这两个步骤都是需要操作系统去进行的，比较消耗时间，自旋锁是线程通过CAS获取预期的一个标记，如果没有获取到，则继续循环获取，如果获取到了则表示获取到了锁，这个过程线程一直在运行中，相对而 言没有使用太多的操作系统资源，比较轻量。

----------------------
hashmap：
在capacity小于64时候，只会扩容，不会生成红黑树。有可能出现链表长度为10，11的情况。
capacity大于64时候，链表长度大于8时候-->红黑树。
红黑树长度小于6时候--->链表。
单向链表。

1.8尾插。
HashMap在jdk1.7中采用头插入法，在扩容时会改变链表中元素原本的顺序，以至于在并发场景下导致链表成环的问题。而在jdk1.8中采用尾插入法，在扩容时会保持链表元素原本的顺序，就不会出现链表成环的问题了。
1.8以后，ConcurrentHashMap又取消了分段锁的算法，将底层实现也变成了CAS，CAS也就成了无锁算法的代名词了