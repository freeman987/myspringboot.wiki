
注意2台机器上的auto.cnf里的uuid值不能相同，因为如果是虚拟机镜像的话复制过来的。所以删掉重新生成。自己手动改也行。



mysqlsh 'root':123456@'192.168.1.7':3306/testdb --sql
mysqlsh 'root':123456@'192.168.1.7':33060/testdb --js --mx
mysqlsh 'root':123456@'192.168.1.7':33060 --js --mx
\js
\sql
show plugins;
show variables like 'mysqlx_port';
var x=session.setCurrentSchema('db1')
x
x.getTables()
x.getTable('table1').select()
==============
SYSTEM_VARIABLES_ADMIN and PERSIST_RO_VARIABLES_ADMIN 
MySQL 安装完成后，root 账户是不存在 system_variables_admin、persist_ro_variables_admin 权限的；
但是 root 账户存在 WITH GRANT OPTION 权限，
所以 root 可以给自己/其他账户授予 system_variables_admin、persist_ro_variables_admin 权限；
GRANT system_variables_admin,persist_ro_variables_admin ON *.* TO root@'%';
GRANT system_variables_admin,persist_ro_variables_admin ON *.* TO root@'192.168.1.7';
https://www.jianshu.com/p/859c5dc8e490

集群上任何一个节点执行，创建Innodb cluster。
var cluster=dba.createCluster('myic',{adoptFromGR:true});
=============
x= dba.getCluster()
x.status()
select host,user from mysql.user;
===============================
mysqlrouter --bootstrap root@192.168.1.7:3306 --user=root --directory=/usr/local/mysqlrouter/myic


主机挂掉。kill掉的，未变配置。
#dba.killSandboxInstance(3306);
cluster.rescan()
cluster.rejoinInstance('root@192.168.0.121:3306')

删除一个节点，再重新加入。kill掉的，更改配置。
cluster.removeInstance('192.168.0.121:3306')
cluster.rescan()
cluster.addInstance('root@192.168.0.121:3306')

MGR集群中多数节点挂了，导致集群失去仲裁，如何恢复？
需要通过在存活的节点上，使用 cluster.forceQuorumUsingPartitionOf() 还原集群：
JS > cluster.forceQuorumUsingPartitionOf("root@172.16.22.1:3306")
然后通过 cluster.rejoinInstance() 将其他节点重新加入集群：
JS > cluster.rejoinInstance("root@172.16.22.2:3306")
JS > cluster.rejoinInstance("root@172.16.22.3:3306")


4. 如果MGR集群是完整关闭的（complete outage），如何恢复？
需要通过 mysqlshell 登录到任意一个节点：
mysqlsh root@172.16.22.1:3306 --log-level=DEBUG3
JS > dba.rebootClusterFromCompleteOutage()
接下来连接到提示的实例，进行集群重启：
JS > \connect "root@172.16.22.2:3306"
JS > dba.rebootClusterFromCompleteOutage()

查看 172.16.22.2:3306 的general log，重启原理就是在 172.16.22.2:3306 上重新引导一个集群：
SET GLOBAL `super_read_only` = 'OFF';
SET GLOBAL `group_replication_bootstrap_group` = 'ON';
START GROUP_REPLICATION;
SET GLOBAL `group_replication_bootstrap_group` = 'OFF';
SET GLOBAL read_only= 0;





销毁整个集群。
cluster.dissolve({force:true})
dba.stopSandboxInstance(3306)
dba.deleteSandboxInstance(3306)
需要连接到 primary 节点上执行；
只能配置集群内状态正常的节点，如果有异常状态的节点（比如关闭了组复制、或者实例挂了），强烈建议先将其重新加入集群后再进行解散。


集群命令：
https://www.jianshu.com/p/e947f0969e9f
https://www.jianshu.com/p/0658d8a1430f

#停止集群
mysql-js> shell.connect("root@node-1:3305");
mysql-js> \sql
mysql-sql> stop group_replication;

集群重启：#指令如下：
shell.connect("root@node-1:3305");
dba.rebootClusterFromCompleteOutage('myCluster');
=============
116主，117从，118从。
在118机器上执行
manager节点（可以把之前的1个master和2个slave，三者之一，作为manage节点。这里是这台机器192.168.0.118作为manage。或者重新弄台机器作为manage节点）
mkdir mysqlrouterdir

参数116，117，118都行。
mysqlrouter --bootstrap root@192.168.0.116:3306 --directory /root/mysqlrouterdir  --user=root --force
cat /root/mysqlrouterdir/mysqlrouter.conf

启动mysql router
sh start.sh
sh stop.sh
mysqlrouter -c /root/mysqlrouterdir/mysqlrouter.conf

在116机器上执行
mysql -uroot -h192.168.0.118 -P 6447 -p
以后所有请求通过118访问了，这个118manager实现了负载均衡。

6446,6447
64460,64470

负载均衡查询：
select @@port;

https://www.cnblogs.com/zzdbullet/p/11655434.html