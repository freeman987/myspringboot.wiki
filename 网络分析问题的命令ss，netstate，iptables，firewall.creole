iptables，TCP

#模拟小接收缓存，使得憋住接收窗口更加容易。临时生效。
sysctl -w net.ipv4.tcp_rmem="16  32  32"
killall -STOP nc

临时生效
echo 1 > /proc/sys/net/ipv4/ip_forward

永久生效
vim /etc/sysctl.conf
net.ipv4.ip_forward=1#添加配置
sysctl -p命令重读一下内核


from socket import *
sock = socket(AF_INET,SOCK_STREAM)
sock.bind(('',1234))
sock.listen(100)
cli,addr = sock.accept()
#watch netstat -antp
cli.close()
#fin_wait_2


from socket import *
sock = socket(AF_INET,SOCK_STREAM)
sock.connect(('192.168.1.7',1234))
#watch netstat -antp
sock.send('aaaaa')
#close_wait
sock.close()



/*
端口用来区分服务（程序）。
nc -l -p 1234
host1监控本机1234端口，相当于本机自己建了一个服务程序，端口是1234。
tcpdump -i eth0 tcp and host 192.168.1.7


netstat -antp
tcpdump -i eth0 tcp and host 192.168.1.11
cat /dev/zero|nc 192.168.1.7 1234
/dev/zero,是一个输入设备，你可你用它来初始化文件。/dev/zero---该设备无穷尽地提供0。
host2不断向host1主机1.1.1.1 1234发送数据。

iptables -A INPUT -p tcp --tcp-flags ACK,FIN ACK -j DROP
表示需要ACK，FIN报文，其中ACK为1，FIN为0。host2过滤掉进来的ACK，即host2不能收到host1发来的ACK。

killall nc
host2主动关闭后，killall之后（类似于ctrl+c），host2会发送一个FIN给服务端host1，此时host1会回一个ACK给host2。
host2自己进入了FIN_WAIT1状态，host2自己因为iptables原因收不到host1的ACK，host2都会尝试重新发送，在收到ACK前会尝试N次退避，该N由tcp_orphan_retries参数控制。
netstat  -antp|grep 1234


给某个新建的网卡配置个ip
ifconfig eth100 192.168.2.1/24

开启linux自带的http服务器。
systemctl start httpd
netstat -tlunp | grep 80
lsof -i:80
iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
*/

--------------
lsmod |grep ip_vs
modprobe  ip_vs
lsmod|grep iptable
modprobe  iptable_filter
lsmod|grep filter
yum install iptables*
ll /etc/sysconfig/iptables
ll /usr/lib/systemd/system/ |grep -i iptable
systemctl restart iptables.service
systemctl status iptables
iptables -t filter -L -n --line-numbers
vim /etc/sysconfig/iptables
netstat -tnl

iptables -nvL

默认是修改filter表。

临时改，重启没有了。
iptables -t filter -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -t filter -I INPUT 4 -p tcp -m multiport --dport 80,8080,6379 -j ACCEPT
iptables -t filter -A OUTPUT -p tcp --sport 80 -j ACCEPT

-m --state NEW还可以指定状态条件。
-m mac --mac-source 00:F4:8D:5A:3D:4F

如果有2条规则对同一个端口的修改，优先第1条规则，比如INPUT 80，前面允许，后面拒绝，结果是允许。
iptables -t filter -A INPUT -s 192.168.1.3 -p tcp --dport 80 -j DROP

可以指定网卡，ip
iptables -t filter -A INPUT -i eth0 -s 192.168.1.3 -p tcp --dport 80 -j DROP


持久改，重启服务。
iptables-save(仅是查看。真的保存用追加到文件)
service iptables save
iptables-save >/etc/sysconfig/iptables
service iptables restart
systemctl restart iptables.service

允许ping
iptables -t filter -A INPUT icmp -j ACCEPT

在本机146上操作。外网用户访问本机192.168.1.146:8080(看成外网路由器)，本机转发到192.168.1.147:80(内网)，这样外网用户就可以访问内网机器147了。
iptables -t nat -A PREROUTING -p tcp -m tcp  --dport 8080 -j DNAT --to-destination 192.168.1.147:80

下面这里把146当出口路由器，146对147的ip:80做SNAT封装，使得147可以访问外网。
临时生效
echo 1 > /proc/sys/net/ipv4/ip_forward
永久生效
vim /etc/sysctl.conf
net.ipv4.ip_forward=1#添加配置
sysctl -p命令重读一下内核

在146上操作的。使得内网用户比如147或者148等，通过146访问外网。
iptables -t nat -A POSTROUTING -p tcp -m tcp --dport 80 -j SNAT --to-source 192.168.1.146
iptables -t nat -L -n --line-numbers

在63机器上操作。内网192.168.2.0/24这个网段用户访问外网，通过本机63的SNAT进行ip转换成了外网ip，然后就可以访问外网。
iptables -t nat -A POSTROUTING -s 192.168.2.0/24 -j SNAT --to-source 192.168.0.63

  -i eth0：从这块网卡流入的数据
 流入一般用在INPUT和PREROUTING上
  -o eth0：从这块网卡流出的数据
 流出一般在OUTPUT和POSTROUTING上


对于nat表：
PREROUTING对应DNAT
POSTROUTING对应SNAT
DNAT外网ip-》内网ip。
SNAT内网ip-》外网ip。	


forward本机一个端口转到本机另外一个端口。
nat本机转发到其他机器的端口。


iptables -P INPUT DROP
当数据包没有被规则列表里的任何规则匹配到时，按此默认规则处理。动作前面不能加 –j，这也是唯一一种匹配动作前面不加 –j 的情况。
iptables -F
-F 仅仅是清空链中规则，并不影响 -P 设置的默认规则。 需要手动改。在生产环境中，使用-P DROP 这条规则，一定要小心，设置之前最好配置下面两个任务计划，否则容易把自己drop掉，链接不上远程主机。 iptables -P INPUT ACCEPT


iptables有5个链:PREROUTING,INPUT,FORWARD,OUTPUT,POSTROUTING,4个表:filter,nat,mangle,raw.
4个表的优先级由高到低的顺序为:raw-->mangle-->nat-->filter
举例来说:如果PRROUTING链上,即有mangle表,也有nat表,那么先由mangle处理,然后由nat表处理
RAW表只使用在PREROUTING链和OUTPUT链上,因为优先级最高，从而可以对收到的数据包在连接跟踪前进行处理。一但用户使用了RAW表,在某个链上,RAW表处理完后,将跳过NAT表和 ip_conntrack处理,即不再做地址转换和数据包的链接跟踪处理了.
RAW表可以应用在那些不需要做nat的情况下，以提高性能。如大量访问的web服务器，可以让80端口不再让iptables做数据包的链接跟踪处理，以提高用户的访问速度。
================
systemctl stop firewalld.service
systemctl disable firewalld.service

firewall-cmd --state
firewall-cmd --get-zones
firewall-cmd --get-default-zone

firewall-cmd --list-all
firewall-cmd --list-all --remove-port=10050/tcp --permanent
systemctl reload firewalld
cat /etc/firewalld/zones/public.xml
cd /usr/lib/firewalld/services
firewall-cmd --add-port=80/tcp --permanent

