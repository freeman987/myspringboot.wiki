
jps -l
jps -v显式参数

用户时间>>系统时间，CPU计算密集型
top
top -p 8176 -H

查询端口
netstat -nap | grep 54321

jinfo -flag useParallecGC(参数)  pid

GC调优的指标：吞吐量和最大停顿时间

jconsle


使用JDK自带工具，jstack命令（jmap -histo pid（打印每个class的实例数目,内存占用,类全名信息. VM的内部类名字开头会加上前缀”*”. 如果live子参数加上后,只统计活的对象数量）




wuxiaotians-MacBook-Pro:~ wuxiaotian$ ls /usr/local/opt/openjdk/bin/
jaotc		javac		jconsole	jfr		jjs		jps		jstat		rmic		unpack200
jar		javadoc		jdb		jhsdb		jlink		jrunscript	jstatd		rmid
jarsigner	javap		jdeprscan	jimage		jmap		jshell		keytool		rmiregistry
java		jcmd		jdeps		jinfo		jmod		jstack		pack200		serialver


top
vmstat
mpstat
pidstat
dstat

jps -mlv

-XX:+DisableExplicitGC可以屏蔽掉代码中的System.gc()

jstat -class pid
jstat -gc pid interval count

jinfo -flag xxx pid隐式参数
jinfo -sysprops pid
jinfo -flags pid

jmap -dump:format=b,file=heap.hprof 6159
jmap -heap
jmap -histo
mat

jvisualvm
jconsole
gcviewer
bttrace

jstack
jstack -l
jstack -m

open -a mat.app --args -data ~/workplace/heapdump/

-Xmx32M
-Xms32M
-XX:+UseG1GC
-XX:+PrintGCDateStamps
-XX:+PrintGCTimeStamps
-XX:+PrintGCDetails
-XX:+PrintHeapAtGC
-XX:+PrintTenuringDistribution
-Xloggc:/Users/wuxiaotian/gc.log
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=./

-Xloggc:../logs/gc.log 日志文件的输出路径。
使用命bai令jinfo pid 来查看这个进程对应的java 信息，可以看到大概在最下面的地方有个参数-Xloggc:，他对应的就是gc log的位置。gc不是用jmap命令得到的。

gc工具，打开gc.log文件：
http://gceasy.io/

GCViewer
/Users/wuxiaotian/code/GCViewer/target/gcviewer-1.37-SNAPSHOT.jar


gc工具，打开gc.log文件：
http://gceasy.io/

GCViewer
/Users/wuxiaotian/code/GCViewer/target/gcviewer-1.37-SNAPSHOT.jar

watch -n 5 'jmap -histo:live 2324 | grep String'
jmap 看对象。
jmap -histo:live 5984
jstack，top看进程。
jstat -gcutil 5800 1000 10看gc状态



java -XX:+PrintCommandLineFlags -version查看JVM默认参数。
jinfo -flag/-flags pid查看运行java进程时参数。

jconsole可以看内存回收情况，检测线程死锁情况。
jvisualvm可以看内存回收情况，检测线程死锁情况。具体对象实例的引用关系，线程的执行时间（判断死循环），CPU利用率。

jvisualvm
1，里面的抽样太好用了，可以看到方法的执行时长。
2，每个对象的使用的个数，这个对象在哪个类里定义，这个对象的类事什么，都能看到。

man 2 bind

jconsole
可以看到每个区内存的动态变化，增长还是回收。

通过jmap或者jvisualvm找到那个类型的对象占用的数量和内存比较大，看内存增量情况，然后查看具体的对象所在哪个类文件里生成的。这样可以排查OOM问题。

对CPU抽样，可以查看哪个方法的比较长，热点方法，这样可以定位死循环问题。

system.gc其实是做一次full gc
system.gc会暂停整个进程
system.gc一般情况下我们要禁掉，使用-XX:+DisableExplicitGC

java8默认使用的应该是 Parallel Scavenge + Parallel Old，参考java8文档：https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/collectors.html#sthref27，其中有这么一段话： Parallel compaction is enabled by default if the option -XX:+UseParallelGC has been specified. The option to turn it off is -XX:-UseParallelOldGC. 大意如下：如果指定了-XX:+UseParallelGC参数，并行压缩默认是启用的。可以使用-XX:-UseParallelOldGC来禁用该功能。 也就是说当指定了参数-XX:+UseParallelGC，则默认也指定了-XX:+UseParallelOldGC。即默认使用了 Parallel old垃圾收集器。

元空间(方法区)用本地内存。


• CPU Usage: 看CPU是否忙于执行工作。
• usr time/sys time: 计算密集型还是IO 密集型。usr>>sysCPU密集型。
• Load Average: 单位时间内处于可运行状态和不可中断状态的平均进程数。
• 让步式上下文切换(voluntary context switch):条件不满足(如没拿到锁)，主动让出时间片。
• 抢占式(involuntary context switch):时间片用尽，或被软硬件中断
抢占。
-----------
• cswch变多，说明进程都在等待资源，有可能发生了I/O等其他问题
 • nvcswch变多，说明进程都在被强制调度，也就是都在争抢CPU，说明CPU的确成了瓶颈。
-------------
cpu load 过高原因以及排查：
1，造成cpu load过高的原因.从编程语言层次上full gc次数的增大或死循环都有可能造成cpu load 增高。
2，具体的排查一句话描述就是：
首先要找到哪几个线程在占用cpu,之后再通过线程的id值在堆栈文件中查找具体的线程，看看出来什么问题。
top -Hp 进程ID 显示一个进程ID的线程运行信息列表 (按键P按CPU占有资源排序) 。
如果该进程是java进程，需要具体查看是哪段代码造成的CPU负载过高，根据上述获得到的线程ID可以使用JDK下的jstack来查看堆栈。