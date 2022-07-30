https://www.mongodb.com/try/download/community

参考
https://www.cnblogs.com/binbingg/p/15587020.html


db.shutdownServer() # 停掉服务
比用kill -9好，kill会丢数据。 

允许备份结点查询。
rs.secondaryOk();

-----------------------------
2个分片，每个分片下4个机器：
主：27011 从：27012：从：27013 仲：27014
主：27021 从：27022：从：27023 仲：27024
1配置服务器：27031
1路由服务器：27032

----------------------------

rm -rf /Users/wuxiaotian/mongodb/mongodb11/data/db/* /Users/wuxiaotian/mongodb/mongodb11/logs/* /Users/wuxiaotian/mongodb/mongodb11/run/* /Users/wuxiaotian/mongodb/mongodb12/data/db/* /Users/wuxiaotian/mongodb/mongodb12/logs/* /Users/wuxiaotian/mongodb/mongodb12/run/* /Users/wuxiaotian/mongodb/mongodb13/data/db/* /Users/wuxiaotian/mongodb/mongodb13/logs/* /Users/wuxiaotian/mongodb/mongodb13/run/* /Users/wuxiaotian/mongodb/mongodb14/data/db/* /Users/wuxiaotian/mongodb/mongodb14/logs/* /Users/wuxiaotian/mongodb/mongodb14/run/* /Users/wuxiaotian/mongodb/mongodb21/data/db/* /Users/wuxiaotian/mongodb/mongodb21/logs/* /Users/wuxiaotian/mongodb/mongodb21/run/* /Users/wuxiaotian/mongodb/mongodb22/data/db/* /Users/wuxiaotian/mongodb/mongodb22/logs/* /Users/wuxiaotian/mongodb/mongodb22/run/* /Users/wuxiaotian/mongodb/mongodb23/data/db/* /Users/wuxiaotian/mongodb/mongodb23/logs/* /Users/wuxiaotian/mongodb/mongodb23/run/* /Users/wuxiaotian/mongodb/mongodb24/data/db/* /Users/wuxiaotian/mongodb/mongodb24/logs/* /Users/wuxiaotian/mongodb/mongodb24/run/* /Users/wuxiaotian/mongodb/mongodb31/data/db/* /Users/wuxiaotian/mongodb/mongodb31/logs/* /Users/wuxiaotian/mongodb/mongodb31/run/* /Users/wuxiaotian/mongodb/mongodb32/data/db/* /Users/wuxiaotian/mongodb/mongodb32/logs/* /Users/wuxiaotian/mongodb/mongodb32/run/*
---------------------------

以一台11为例子，其他的把11替换成12，13，14，21，22，23，24
--------------------
mkdir -p  /Users/wuxiaotian/mongodb/mongodb11/config /Users/wuxiaotian/mongodb/mongodb11/data/db /Users/wuxiaotian/mongodb/mongodb11/logs /Users/wuxiaotian/mongodb/mongodb11/run
在config目录创建cluster.config文件：
配置如下：
-----------------------
#数据文件存放路径
dbpath=/Users/wuxiaotian/mongodb/mongodb11/data/db

#日志文件存放目录
logpath=/Users/wuxiaotian/mongodb/mongodb11/logs/log.log

#pid文件
pidfilepath=/Users/wuxiaotian/mongodb/mongodb11/run/pid.pid

#以守护程序的方式启用，即在后台运行
fork=true

#这个选项可以过滤掉一些无用的日志信息，若需要调试使用请设置为false
quiet=true

#0.0.0.0,127.0.0.1,192.168.1.3
bind_ip=192.168.1.3

#端口
port=27011

#开启权限验证
auth=false

#副本集名称------特别注意，第二个分片集合要配置成shard2
replSet=shard1

#操作日志大小（MB）
oplogSize=100

#设置分片集群角色
shardsvr=true

--------------------------------
分片1启动脚本cluster1.sh
--------------------------
#!/bin/bash
CMD=$1

case $CMD in
start)
        echo "starting"
        /Users/wuxiaotian/mongodb/mongodb11/bin/mongod -f /Users/wuxiaotian/mongodb/mongodb11/config/cluster.conf
        /Users/wuxiaotian/mongodb/mongodb12/bin/mongod -f /Users/wuxiaotian/mongodb/mongodb12/config/cluster.conf
        /Users/wuxiaotian/mongodb/mongodb13/bin/mongod -f /Users/wuxiaotian/mongodb/mongodb13/config/cluster.conf
        /Users/wuxiaotian/mongodb/mongodb14/bin/mongod -f /Users/wuxiaotian/mongodb/mongodb14/config/cluster.conf
        ;;
stop)
        echo "stoping"
        /Users/wuxiaotian/mongodb/mongodb11/bin/mongod --shutdown --dbpath /Users/wuxiaotian/mongodb/mongodb11/data/db
        /Users/wuxiaotian/mongodb/mongodb12/bin/mongod --shutdown --dbpath /Users/wuxiaotian/mongodb/mongodb12/data/db
        /Users/wuxiaotian/mongodb/mongodb13/bin/mongod --shutdown --dbpath /Users/wuxiaotian/mongodb/mongodb13/data/db
        /Users/wuxiaotian/mongodb/mongodb14/bin/mongod --shutdown --dbpath /Users/wuxiaotian/mongodb/mongodb14/data/db
        ;;
*)
        echo "Usage:{start | stop }"
esac

--------------------------------
执行批处理 cluster.sh 脚本，启动第一个副本集
/Users/wuxiaotian/mongodb/cluster1.sh start
--------------------------------
初始化node-01第一个副本集
[root@node-01 mongodb-4.2.7]# /Users/wuxiaotian/mongodb/mongodb11/bin/mongo --host 192.168.1.3 --port 27011
> use admin
switched to db admin

# 初始化副本集
> rs.initiate( {
_id: "shard1",
members: [
{ _id: 0, host: "192.168.1.3:27011" },
{ _id: 1, host: "192.168.1.3:27012" },
{ _id: 2, host: "192.168.1.3:27013" },
{ _id: 3, host: "192.168.1.3:27014",arbiterOnly:true }
] })

# 查看集群状态
shard1:OTHER> rs.status()

===============================
按照上面的几个步骤，把第二个分片集做一遍，配置省略照着配。21,22,23,24

/Users/wuxiaotian/mongodb/cluster2.sh start

[root@node-01 mongodb-4.2.7]# /Users/wuxiaotian/mongodb/mongodb21/bin/mongo --host 192.168.1.3 --port 27021
> use admin
switched to db admin

# 初始化副本集-----特别注意，第二个分片集合要配置成shard2
> rs.initiate( {
_id: "shard2",
members: [
{ _id: 0, host: "192.168.1.3:27021" },
{ _id: 1, host: "192.168.1.3:27022" },
{ _id: 2, host: "192.168.1.3:27023" },
{ _id: 3, host: "192.168.1.3:27024",arbiterOnly:true }
] })

# 查看集群状态
shard2:OTHER> rs.status()

===============================

创建 config 服务器配置31
--------------------------
#数据文件存放路径
dbpath=/Users/wuxiaotian/mongodb/mongodb31/data/db

#日志文件存放目录
logpath=/Users/wuxiaotian/mongodb/mongodb31/logs/log.log

#pid文件
pidfilepath=/Users/wuxiaotian/mongodb/mongodb31/run/pid.pid


#以守护程序的方式启用，即在后台运行
fork=true

#这个选项可以过滤掉一些无用的日志信息，若需要调试使用请设置为false
quiet=true

#开启权限验证
auth=false

#端口
port=27031

#所有IP都能访问
bind_ip=0.0.0.0

#副本集名称
replSet=config

#操作日志大小（MB）
oplogSize=100

#设置分片集群角色
configsvr=true

---------------
/Users/wuxiaotian/mongodb/mongodb31/bin/mongod -f /Users/wuxiaotian/mongodb/mongodb31/config/cluster.conf

[root@node-04 mongodb-4.2.7]# /Users/wuxiaotian/mongodb/mongodb31/bin/mongo --host 192.168.1.3 --port 27031
> use admin
switched to db admin

>rs.initiate( {
_id: "config",
members: [
{ _id: 0, host: "192.168.1.3:27031", priority:2 }
] })


# 查看集群状态
config:OTHER> rs.status()

===============================

创建 route 路由服务器配置32

-----------------

#日志文件存放目录
logpath=/Users/wuxiaotian/mongodb/mongodb32/logs/log.log

#pid文件
pidfilepath=/Users/wuxiaotian/mongodb/mongodb32/run/pid.pid

#端口
port=27032

#以守护程序的方式启用，即在后台运行
fork=true

#这个选项可以过滤掉一些无用的日志信息，若需要调试使用请设置为false
quiet=true

#所有IP都能访问
bind_ip=0.0.0.0

#配置服务器路径，要写成27031。虽然路由器自身是27032
configdb=config/192.168.1.3:27031

----------------------
启动 route 路由服务器
注意：这里启动 route 路由服务器要使用 bin/mongos 实例
/Users/wuxiaotian/mongodb/mongodb32/bin/mongos -f /Users/wuxiaotian/mongodb/mongodb32/config/cluster.conf

/Users/wuxiaotian/mongodb/mongodb32/bin/mongo --host 192.168.1.3 --port 27032

config:OTHER> rs.status()






=============================================================================================================
步骤十五：添加集群分片, 连接到路由服务器结点mongos，以后任何操作包括代码里的操作，都是连接路由器结点。
[root@node-04 mongodb-4.2.7]# /Users/wuxiaotian/mongodb/mongodb32/bin/mongo --host 192.168.1.3 --port 27032
mongos>sh.addShard("shard1/192.168.1.3:27011");
mongos>sh.addShard("shard1/192.168.1.3:27012");
mongos>sh.addShard("shard1/192.168.1.3:27013");
mongos>sh.addShard("shard1/192.168.1.3:28014");
mongos>sh.addShard("shard2/192.168.1.3:27021");
mongos>sh.addShard("shard2/192.168.1.3:27022");
mongos>sh.addShard("shard2/192.168.1.3:27023");
mongos>sh.addShard("shard2/192.168.1.3:28024");
===============================
步骤十六：mongos查看集群分片状态
mongos> sh.status();
--- Sharding Status --- 
  sharding version: {
  	"_id" : 1,
  	"minCompatibleVersion" : 5,
  	"currentVersion" : 6,
  	"clusterId" : ObjectId("626964ebb98c83175ee866a3")
  }
  shards:
        {  "_id" : "shard1",  "host" : "shard1/192.168.1.3:27011,192.168.1.3:27012,192.168.1.3:27013",  "state" : 1,  "topologyTime" : Timestamp(1651078620, 2) }
        {  "_id" : "shard2",  "host" : "shard2/192.168.1.3:27021,192.168.1.3:27022,192.168.1.3:27023",  "state" : 1,  "topologyTime" : Timestamp(1651078763, 1) }
  active mongoses:
        "5.0.8" : 1
  autosplit:
        Currently enabled: yes
  balancer:
        Currently enabled: yes
        Currently running: no
        Failed balancer rounds in last 5 attempts: 0
        Migration results for the last 24 hours: 
                No recent migrations
  databases:
        {  "_id" : "config",  "primary" : "config",  "partitioned" : true }
======================
步骤十七：mongos验证集群分片
mongos> use config;
switched to db config
mongos> db.shards.find()
{ "_id" : "shard1", "host" : "shard1/192.168.229.21:27017,192.168.229.21:27018,192.168.229.21:27019", "state" : 1 }
{ "_id" : "shard2", "host" : "shard2/192.168.229.22:27017,192.168.229.22:27018,192.168.229.22:27019", "state" : 1 }
{ "_id" : "shard3", "host" : "shard3/192.168.229.23:27017,192.168.229.23:27018,192.168.229.23:27019", "state" : 1 }
自此，集群搭建完毕。






=========================================================================================================
测试一下集群：

创建分片表:
1. MongoDB的分片时基于集合的，就算有分片集群不等于数据会自动分片，需要显示分片表
首先需要 启用数据库分片 
use order
sh.enableSharding("库名");
sh.enableSharding("order");
sh.shardCollection("库名.集合名",{_id: "hashed"}); 
sh.shardCollection("order.mytable",{_id: "hashed"});

添加一组数据，在路由节点添加。
use order
show dbs
show tables
db.mytable.insertOne({_id:121,name:"myname"});
db.mytable.insertOne({_id:122,name:"myname"});
db.mytable.insertOne({_id:123,name:"myname"});
db.mytable.insertOne({_id:124,name:"myname"});
db.mytable.insertOne({_id:125,name:"myname"});
db.mytable.insertOne({_id:126,name:"myname"});
在11和21两个分片上分别查看，发现数据被分配到2个分片上了。
db.mytable.find();


db.order.drop({writeConcern:mytable});
删除的时候最后退出当前的数据库。
有时候分片同步的时候，会有延迟。







==============================================================================================

http://t.zoukankan.com/alen-liu-sz-p-12975577.html

MongoDB集群重启启动过程

2.1 启动配置服务器
1）启动配置服务器副本集（三台Server）
/Users/wuxiaotian/mongodb/mongodb31/bin/mongod -f /Users/wuxiaotian/mongodb/mongodb31/config/cluster.conf
2）查看配置服务器状态（任一server）
/Users/wuxiaotian/mongodb/mongodb31/bin/mongo --host 192.168.1.3 --port 27031
use admin
rs.status()

2.2 启动分片副本集
1）启动每个分片副本集
/Users/wuxiaotian/mongodb/cluster1.sh start
/Users/wuxiaotian/mongodb/cluster2.sh start
2）查看每个分片副本集状态
/Users/wuxiaotian/mongodb/mongodb11/bin/mongo --host 192.168.1.3 --port 27011
use admin
rs.status()
/Users/wuxiaotian/mongodb/mongodb21/bin/mongo --host 192.168.1.3 --port 27021
use admin
rs.status()

2.3 启动mongos
1）启动所有mongos服务器
/Users/wuxiaotian/mongodb/mongodb32/bin/mongos -f /Users/wuxiaotian/mongodb/mongodb32/config/cluster.conf
2）连接mongos
/Users/wuxiaotian/mongodb/mongodb32/bin/mongo --host 192.168.1.3 --port 27032
3）查看分片集群状态

rs.status()
sh.status()
mongos> use config;
switched to db config
mongos> db.shards.find()
------------------------------

MongoDB集群关闭过程

如果没有auth,必须在本地shutdown。自己上网百度搜索怎么解决。

3.1 关闭mongos服务器
/Users/wuxiaotian/mongodb/mongodb32/bin/mongo  --port 27032
关闭每一个mongos进程：
use admin
db.shutdownServer()

3.2 关闭分片副本集
/Users/wuxiaotian/mongodb/mongodb11/bin/mongo  --port 27011
/Users/wuxiaotian/mongodb/mongodb21/bin/mongo  --port 27021
先关闭每个分片的辅助副本集，再关闭主成员。
use admin
db.shutdownServer()

3.3 关闭配置服务器
先关闭配置服务器的辅助副本集，再关闭主成员。
use admin
db.shutdownServer()

--------------------------------
