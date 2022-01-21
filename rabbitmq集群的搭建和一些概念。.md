
rabbitmq消息可靠性投递，生产者保证消息100%投递到rabbitmqserver上，但是不保证重复投递。
幂等性需要消费者去重保证。


    final RabbitTemplate.ConfirmCallback confirmCallback =new RabbitTemplate.ConfirmCallback() {
        @Override
        public void confirm(CorrelationData correlationData, boolean ack, java.lang.String cause) {
            System.out.println("----correlationData:" + correlationData);
            String messageId = correlationData.getId();
            if (ack) {
                System.out.println("----messageId:" + messageId);//exchange存在，queue也存在，无论消息有没有被消费。
            } else {
                System.out.println("异常");//投递的exchange不存在
            }
        }
    };


    //exchange存在，但是queue不存在。
    final RabbitTemplate.ReturnCallback returnCallback =new RabbitTemplate.ReturnCallback() {}


#spring.rabbitmq.template.mandatory=true,false,null
1，mandatory属性的优先级高于spring.rabbitmq.publisher-returns的优先级，属性有三种值null、false、true。
2，结果为null（即不配置）时结果由spring.rabbitmq.publisher-returns确定。
3，mandatory结果为true、false时，会忽略掉spring.rabbitmq.publisher-returns属性的值。就是说mandatory结果为true和false时，会使ReturnCallback必定生效，即使publisher-returns=false被设置为false。
4，mandatory如果没有配置，且publisher-returns=false，ReturnCallback才不会被调用。
5，ReturnCallback如果被调用时候：exchange肯定存在，但是queue不存在（key路由不到符合规则队列queue）。

--------------------------------

exchange可以绑定多个queue，每个queue只收到对应key的消息。

过期时间可以设置在队列上和单个消息上。
持久化：exchange，queue，单个消息上。
//当requeue=false，nack和reject可以进入死信队列当中，超时也会进入死信队列。
//当requeue=true，nack和reject有requeue参数，可以重回队列。ack没有requeue参数。
进入死信队列：
1，nack，reject
2，ttl
3，超过长度

-------------
备份交换器是为了实现没有路由到队列的消息，声明交换机的时候添加属性alternate-exchange，声明一个备用交换机，一般声明为fanout类型，这样交换机收到路由不到队列的消息就会发送到备用交换机绑定的队列中。
--------------

如果不设置Qos，客户端默认是无限缓存，会一直缓存mq服务发过来的待消费消息，这样坏处如下：
1 无线缓存消息，容易撑爆客户端内存
2 如果新增mq消费者，但是消息都缓存到之前的mq待消费队列中，那这个新增的mq也拿不到消息来消费

-----------------
//其中 deliveryTag 可以看作消息的编号 ，它是一个 64 位的长整型值，最大值是 9223372036854775807。如果 //requeue 参数设置为 true，则 RabbitMQ 会重新将这条消息存入 队列，以便可以发送给下一个订阅的消费者;如果 //requeue 参数设置为 false，则 RabbitMQ 立即会把消息从队列中移除，而不会把它发送给新的消费者。

Basic.Reject 命令一次只能拒绝一条消息 ，如果想要批量拒绝消息 ，则可以使用 Basic.Nack 这个命令
//消费者客户端可以调用 channel.basicNack 方法来实现，方法定 义如下:
//其中 deliveryTag 和 requeue 的含义可以参考 basicReject 方法。 multiple 参数
//设置为 false 则表示拒绝编号为 deliveryT坷的这一条消息，这时候 basicNack 和 basicReject 方法一样; //multiple 参数设置为 true 则表示拒绝 deliveryTag 编号之前所 有未被当前消费者确认的消息。
void basicNack(long deliveryTag, boolean multiple, boolean requeue) throws IOException


请求RabbitMQ重新发送还未被确认的消息？
 //Basic.Recover 具备可重入队列的特性
 Basic.RecoverOk basicRecover() throws IOException; 
 Basic.RecoverOk basicRecover(boolean requeue) throws IOException; 
channel.basicRecover 方法用来请求 RabbitMQ 重新发送还未被确认的消息。 如果 requeue 参数设置为 true，则未被确认的消息会被重新加入到队列中，这样对于同一条消息 来说，可能会被分配给与之前不同的消费者。如果 requeue 参数设置为 false，那么同一条消 息会被分配给与之前相同的消费者。默认情况下，如果不设置 requeue 这个参数，相当于
channel.basicRecover(true) ，即 requeue 默认为 true

交换器无法根据自身的类型和路由键找到一个符合条件 的队列。。
当 mandatory 参数设为 true 时，交换器无法根据自身的类型和路由键找到一个符合条件 的队列，那么 RabbitMQ 会调用 Basic.Return 命令将消息返回给生产者。当 mandatory 参 数设置为 false 时，出现上述情形，则消息直接被丢弃
生产者如何获取到没有被正确路由到合适队列的消息呢?
可以通过调用channel.addReturnListener来添加ReturnListener监听器实现。
未被路由到的消息应该怎么处理？
发送消息的时候设置mandatory参数，添加ReturnListener监听器接收未被路由到的返回消息。
采用备份交换器AE。


-------------------
RabbitMq Qos prefetch 消息堵塞问题（设置Qos上限时用于 Push模式）

如何设置，根据什么做指标？
假设MQ服务传递到客户端的网络IO等事件花费 50 ms（A）， 客户端返回ack给MQ处理花费 50 ms（B）。客户端处理消息需要 4 ms（C）。
这样处理一条消息的总时间 = A + B + C = 104 ms，如果Qos prefetch_count设置为 1，这样同时间在客户端缓存队列中存在一条未ack数据，导致(A + B) = 100ms 都浪费掉（因为要处理完这条消息才能继续拿下一条），所以一般要根据往返处理的时间(A + B)来判断 prefetch_count的值
公式为：prefetch_count = (A + B) / 4 = 25，就是设置成25才是最完美的，但是这个很难评定，毕竟各种环境和网络都是因素
 
备注：如果prefetch_count设置大了，就会导致等待新的mq进来，如果没有新消息，也不能马上消费。

------------------------
macos安装rabbitmq
brew update
brew install rabbitmq
export PATH=$PATH:/usr/local/sbin
rabbitmq-server&
rabbitmqctl stop
打开RabbitMQ配置文件，将节点ip地址NODE_IP_ADDRESS修改为0.0.0.0
/usr/local/etc/rabbitmq/rabbitmq-env.conf
-----------

rabbitmq安装插件：
https://www.rabbitmq.com/community-plugins.html
cd /usr/lib/rabbitmq/lib/rabbitmq_server-3.8.6/plugins
mv ~/Downloads/rabbitmq_delayed_message_exchange-3.8.0.ez ./
rabbitmq-plugins list
rabbitmq-plugins enable rabbitmq_delayed_message_exchange

------------------------


centos下安装：
yum install build-essential openssl openssl-devel unixODBC unixODBC-devel make gcc gcc-c++ m4 ncurses-devel tk tc xz

https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.9.10
https://pkgs.org/download/socat
http://www.dest-unreach.org/socat/

https://packagecloud.io/rabbitmq/erlang
https://packagecloud.io/rabbitmq/erlang/packages/el/7/erlang-23.3.4.8-1.el7.x86_64.rpm/download.rpm
这个包下载超级慢，必须用迅雷下载，下一会暂停一下继续下载。
rpm -ivh download.rpm 
yum install socat
rpm -ivh rabbitmq-server-3.9.10-1.el7.noarch.rpm
--------------------------------
vim /etc/hostname
vim /etc/hosts

rabbitmq-server start &
lsof -i:5672
netstat -nlp |grep 5672

rabbitmqctl stop_app
rabbitmqctl stop

杀死rabbitmq进程
ps -ef|grep rabbitmq
kill -9
/usr/lib/erlang/erts-11.0.3/bin/beam.smp
/usr/lib/erlang/erts-11.0.3/bin/epmd

rabbitmq-diagnostics environment -n [node name]
rabbitmq-diagnostics status

https://www.rabbitmq.com/configure.html
配置文件路径
/etc/rabbitmq/rabbitmq.config
/etc/rabbitmq/advanced.config

rabbitmq-plugins list
rabbitmq-plugins enable rabbitmq_management

http://127.0.0.1:15672/
http://192.168.0.122:15672/
5672rabbitmq端口，15672管理页面端口，25672集群端口。

rabbitmqctl  list_users
# 添加用户
rabbitmqctl add_user root 123456
# 为用户设置所有权限
rabbitmqctl set_permissions -p / root ".*" ".*" ".*"
# 设置用户为管理员
rabbitmqctl set_user_tags root 123456


rabbitmqctl list_queues
rabbitmqctl status
===============



vim /etc/rabbitmq/rabbitmq-env.conf
RABBITMQ_CONFIG_FILE=/etc/rabbitmq/rabbitmq.conf
HOSTNAME=hostname7
RABBITMQ_NODENAME=rabbit@hostname7


#HOSTNAME=
RABBITMQ_NODENAME=rabbit@hostname1
RABBITMQ_CONFIG_FILE=                    //配置文件的路径
RABBITMQ_MNESIA_BASE=/rabbitmq/data      //需要使用的MNESIA数据库的路径
RABBITMQ_LOG_BASE=/rabbitmq/log          //log的路径
RABBITMQ_PLUGINS_DIR=/rabbitmq/plugins   //插件的路径
RABBITMQ_NODE_IP_ADDRESS= //IP地址，空串bind所有地址，指定地址bind指定网络接口
RABBITMQ_NODE_PORT=       //TCP端口号，默认是5672
RABBITMQ_MNESIA_BASE=     //mnesia所在路径



vim /etc/rabbitmq/rabbitmq.conf
#数据管理端口（默认端口为5672）
listeners.tcp.default=5672
#界面管理端口（默认端口为15672）
management.tcp.port=15672
management.tcp.ip=0.0.0.0


tcp_listerners    #设置rabbimq的监听端口，默认为[5672]。
disk_free_limit     #磁盘低水位线，若磁盘容量低于指定值则停止接收数据，默认值为{mem_relative, 1.0},即与内存相关联1：1，也可定制为多少byte.
vm_memory_high_watermark    #设置内存低水位线，若低于该水位线，则开启流控机制，默认值是0.4，即内存总量的40%。
hipe_compile     #将部分rabbimq代码用High Performance Erlang compiler编译，可提升性能，该参数是实验性，若出现erlang vm segfaults，应关掉。
force_fine_statistics    #该参数属于rabbimq_management，若为true则进行精细化的统计，但会影响性能。
frame_max     #包大小，若包小则低延迟，若包则高吞吐，默认是131072=128K。
heartbeat     #客户端与服务端心跳间隔，设置为0则关闭心跳，默认是600秒。

-------------------
100，114，haproxy，keepalived
122master，126slave，127slave


集群搭建：
将122主机/var/lib/rabbitmq/.erlang.cookie文件同步到126,127主机对应目录下
.erlang.cookie权限是400, 可能无法操作, 可以将权限改成777去复制, 我这里虚拟机是克隆出来的, 所以同步的这一步就省略了。

vim /etc/hostname
hostname1
hostname2
hostname3
vim /etc/hosts

添加如下三行:
192.168.0.122 hostname1
192.168.0.126 hostname2
192.168.0.127 hostname3

修改hostname后，记得重启电脑。

rabbitmq-server start&

rabbitmq-plugins list
rabbitmq-plugins enable rabbitmq_management
rabbitmq-plugins enable rabbitmq_federation
rabbitmq-plugins enable rabbitmq_federation_management

停止三个节点的MQ服务 : rabbitmqctl stop
在三个节点执行命令 : rabbitmq-server -detached

--------
#ps：关掉节点的语句是 rabbitmqctl stop_app，经常用来测试代码，测试某个节点不可用。
下面在2个slave节点上执行，添加节点：
rabbitmqctl stop_app
rabbitmqctl join_cluster --ram rabbit@hostname1
rabbitmqctl start_app
-------

修改集群名称，任意一节点执行就行。
注意，以后重新加的节点，或者故障恢复用新的被更改过集群名称了。
rabbitmqctl set_cluster_name rabbitmq_cluster1
查看节点
rabbitmqctl cluster_status

配置镜像队列(设置镜像队列策略)，一定要加这个，否则只能对master操作。
rabbitmqctl set_policy ha-all "^" '{"ha-mode":"all"}'
将所有队列设置为镜像队列，即队列会被复制到各个节点，各个节点状态一致，RabbitMQ高可用集群就已经搭建好了,我们可以重启服务，查看其队列是否在从节点同步。
-------------
重要：故障恢复时候不要开启延迟插件！！！！
#将要移除的节点先停止, 使用命令rabbitmqctl stop_app,
然后在其他节点执行如下命令:
rabbitmqctl forget_cluster_node rabbit@hostname2
----------------
重要：故障恢复时候不要开启延迟插件！！！！
重新加入某个节点遇到错误，rm -rf /var/lib/rabbitmq/mnesia
停止rabbitmq-server的服务
systemctl stop rabbitmq-server
rm -rf /var/lib/rabbitmq/*
/var/lib/rabbitmq/.erlang.cookie 
权限 rabbitmq rabbitmq
rabbitmqctl  -n rabbit@controller7326  forget_cluster_node rabbit@controller7325
rabbitmqctl stop_app
rabbitmqctl reset
#故障恢复用新的被更改过集群名称了
rabbitmqctl join_cluster "rabbitmq_cluster1"
rabbitmqctl start_app
rabbitmqctl cluster_status

重要：故障恢复时候不要开启延迟插件！！！！
使用过程中发现，当一台启用了rabbitmq-delayed-message-exchange插件的RAM节点在重启的时候会无法启动，查看日志发现了一个Timeout异常，开发者解释说这是节点在启动过程会同步集群相关数据造成启动超时，并建议不要使用Ram节点
插件开发者: 
RAM nodes start blank and need a disk node to sync tables from. In this case it times out.
More importantly, you don’t need RAM nodes. If you’re not sure if you do, you certainly don’t, as don’t 99% of users.

--------------
代码测试，一定要看。
https://www.jianshu.com/p/7e54d636a5a1
====================================
ha-proxy安装在新的两台机器上。
yum install -y openssl openssl-devel systemd-devel.x86_64
make TARGET=linux-glibc  PREFIX=/usr/local/haproxy USE_OPENSSL=1 USE_SYSTEMD=1 USE_PCRE=1  USE_ZLIB=1 
make install PREFIX=/usr/local/haproxy
mkdir /etc/haproxy
cd /etc
groupadd -r -g 149 haproxy
useradd -g haproxy -r -s /sbin/nologin -u 149 haproxy
vim /etc/haproxy/haproxy.cfg

#-----------------
#logging options
global
 log 127.0.0.1 local0 info
 maxconn 5120
 chroot /usr/local/haproxy
 uid 99
 gid 99
 daemon
 quiet
 nbproc 20
 pidfile /var/run/haproxy.pid

defaults
 log global
 #使用4层代理模式，”mode http”为7层代理模式
 mode tcp
 #if you set mode to tcp,then you nust change tcplog into httplog
 option tcplog
 option dontlognull
 retries 3
 option redispatch
 maxconn 2000
 timeout connect 5s
     ##客户端空闲超时时间为 60秒 则HA 发起重连机制
     timeout client 60s
     ##服务器端链接超时时间为 15秒 则HA 发起重连机制
     timeout server 15s 
#front-end IP for consumers and producters


listen rabbitmq_browser
    # 注意此处的15672，你也可以用任何不冲突的端口，然后浏览器访问vip:15672就可以了。
    # 后面配置好keepalived，里面有个虚拟VIP，192.168.0.200，结合haproxy这里配的端口15627
    # 在浏览器里http://192.168.0.200:15672就可以用VIP访问了。
    # Java代码用192.168.0.200和5672访问，在下面那个listen rabbitmq_cluster里配置的。
    bind :15672
    # 注意此处的http
    mode http
    # 采用加权轮询的机制进行负载均衡
    balance roundrobin
    # RabbitMQ 集群节点配置
    server rabbit138 192.168.0.116:15672 check inter 5000 rise 2 fall 3 weight 1
    server rabbit139 192.168.0.130:15672 check inter 5000 rise 2 fall 3 weight 1
    server rabbit140 192.168.0.131:15672 check inter 5000 rise 2 fall 3 weight 1


listen rabbitmq_cluster
 bind 0.0.0.0:5672
 #配置TCP模式
 mode tcp
 #balance url_param userid
 #balance url_param session_id check_post 64
 #balance hdr(User-Agent)
 #balance hdr(host)
 #balance hdr(Host) use_domain_only
 #balance rdp-cookie
 #balance leastconn
 #balance source //ip
 #简单的轮询
 balance roundrobin
 #rabbitmq集群节点配置 #inter 每隔五秒对mq集群做健康检查， 2次正确证明服务器可用，2次失败证明服务器不可用，并且配置主备机制
        server rabbit138 192.168.0.122:5672 check inter 5000 rise 2 fall 2
        server rabbit139 192.168.0.126:5672 check inter 5000 rise 2 fall 2
        server rabbit140 192.168.0.127:5672 check inter 5000 rise 2 fall 2
#配置haproxy web监控，查看统计信息
listen stats
 # 100主机就配置成100，114就配成114
 bind 192.168.0.100:8100
 mode http
 option httplog
 stats enable
 #设置haproxy监控地址为http://localhost:8100/status
 stats uri /status
 stats refresh 5s
#-----------------

/usr/local/haproxy/sbin/haproxy -f /etc/haproxy/haproxy.cfg 
ps -ef|grep haproxy
http://localhost:8100/status
http://192.168.0.100:8100/status
http://192.168.0.114:8100/status

killall haproxy
ps -ef | grep haproxy


=====================

安装keepalived：
yum install -y openssl openssl-devel
yum -y install libnl libnl-devel
yum install build-essential openssl openssl-devel unixODBC unixODBC-devel make gcc gcc-c++ kernel-devel m4 ncurses-devel tk tc xz
yum install ipvsadm openssl-devel popt-devel  libnl libnl-devel  libnfnetlink-devel -y

yum install -y keepalived 
rpm -ql keepalived 查看安装的可执行文件和配置文件的位置。

#./sbin/keepalived --help：列出所有的选项
#./sbin/keepalived -f /usr/local/keepalived/etc/keepalived/keepalived.conf -D
直接用上面的yum装keepalived，用下面的软件包装不了。
#tar xvf keepalived-2.1.5.tar.gz
#./configure --prefix=/usr/local/keepalived
#make && make install


主keepalived配置
cd /etc/keepalived/
mv keepalived.conf keepalived.conf.bak
vim /etc/keepalived/keepalived.conf
--------------
! Configuration File for keepalived

global_defs {
   router_id hostname11  ##标识节点的字符串，通常为hostname

}

vrrp_script chk_haproxy {
    script "/etc/keepalived/haproxy_check.sh"  ##执行脚本位置
    interval 2  ##检测时间间隔
    weight -20  ##如果条件成立则权重减20
}

vrrp_instance VI_1 {
    state MASTER  ## 主节点为MASTER，备份节点为BACKUP
    interface eth0 ## 绑定虚拟IP的网络接口（网卡），与本机IP地址所在的网络接口相同（我这里是ens33）
    virtual_router_id 100  ## 虚拟路由ID号（主备节点一定要相同）
    mcast_src_ip 192.168.0.100 ## 本机ip地址
    priority 100  ##优先级配置（0-254的值）
    nopreempt
    advert_int 1  ## 组播信息发送间隔，俩个节点必须配置一致，默认1s
authentication {  ## 认证匹配
        auth_type PASS
        auth_pass 123456
    }

    track_script {
        chk_haproxy
    }

    virtual_ipaddress {
        192.168.0.200  ## 虚拟ip，可以指定多个
    }

--------------

从alived节点配置
-------------
! Configuration File for keepalived

global_defs {
   router_id hostname22  ##标识节点的字符串，通常为hostname

}

vrrp_script chk_haproxy {
    script "/etc/keepalived/haproxy_check.sh"  ##执行脚本位置
    interval 2  ##检测时间间隔
    weight -20  ##如果条件成立则权重减20
}

vrrp_instance VI_1 {
    state BACKUP  ## 主节点为MASTER，备份节点为BACKUP
    interface eth0 ## 绑定虚拟IP的网络接口（网卡），与本机IP地址所在的网络接口相同（我这里是ens33）
    virtual_router_id 100  ## 虚拟路由ID号（主备节点一定要相同）
    mcast_src_ip 192.168.0.114 ## 本机ip地址
    priority 90  ##优先级配置（0-254的值）
    nopreempt
    advert_int 1  ## 组播信息发送间隔，俩个节点必须配置一致，默认1s
authentication {  ## 认证匹配
        auth_type PASS
        auth_pass 123456
    }

    track_script {
        chk_haproxy
    }

    virtual_ipaddress {
        192.168.0.200  ## 虚拟ip，可以指定多个，和master一致。
    }
}

-------------

主从100，114添加同样的sh脚本。
vim /etc/keepalived/haproxy_check.sh
vim haproxy_check.sh
chmod 777 /etc/keepalived/haproxy_check.sh



#!/bin/bash
COUNT=`ps -C haproxy --no-header |wc -l`
if [ $COUNT -eq 0 ];then
    /usr/local/haproxy/sbin/haproxy -f /etc/haproxy/haproxy.cfg
    sleep 2
    if [ `ps -C haproxy --no-header |wc -l` -eq 0 ];then
        killall keepalived
    fi
fi

------------
两台电脑上执行：
keepalived -f /etc/keepalived/keepalived.conf -D
ps -ef|grep keepalived
默认的配置文件中，指定了虚拟IP :192.168.0.200，可使用ip addr（或ip a）命令验证之。
100和114这两台机器，其中只有一台有192.168.0.200这个虚拟ip，虚拟ip在两台机器之间漂移。
inet 192.168.0.200/32 scope global eth0
valid_lft forever preferred_lft forever

kill掉114上的keepalived试试，让vip漂移到110上，然后再重启114的keepalived，结果又漂移到114上。
killall keepalived
出现故障，查看
cat /var/log/messages|grep  Keepalived_vrrp
------------------

弄成出口公网ip：
https://www.zhihu.com/question/39595620

单网卡内网：
https://blog.csdn.net/ljfirst/article/details/106012709
https://blog.csdn.net/qq_42914528/article/details/108067588

https://blog.csdn.net/m0_37809146/article/details/104000699?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.nonecase&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.nonecase

================

还可以配制成双主模式，这里就不介绍了：
参考网址：https://www.cnblogs.com/MacoLee/p/5853356.html

虚拟IP：192.168.1.21、192.168.1.22      A节点：192.168.1.23       B节点：192.168.1.24
主备模式的缺点就是始终只有一台机器位于工作状态，另外一台机器永远是备用状态，存在资源浪费之问题。
双主模式允许两台机器均处于工作状态并互相作为备份。搭建keepalived双方模式的要素：


amqp://root:123456@192.168.0.200
下游建立exchange A和queueB和federation（federation是和上游联系的纽带）之后，对于符合exchange policy和queue policy，上游会自动创建2个exchange A1（和A同名），A2和2个queue B1（和B同名），B2。上游A1和B1没有绑定关系，A2和B2没有绑定关系。上游可以通过A1发送消息给B。上游如果自己接受自己的消息，可以创建一个队列C，和A1绑定，上游就可以通过C，接受自己同时发给下游B的消息。这样上下游实现了消息的同步。注意下游不能用这个通道给上游发消息，fedaration是单向的。