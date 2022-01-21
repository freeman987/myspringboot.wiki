
select * from information_schema.OPTIMIZER_TRACE;

#https://blog.csdn.net/w892824196/article/details/113850574
#这个网址必看，事务执行情况，线程执行什么sql，sql执行时间和进度，top sql，fail sql，
#阻塞的线程是否有未提交事务等等。谁持有行级锁等。

#https://blog.csdn.net/u014710633/article/details/90486467
#这个网址一定要看
show open tables;
show VARIABLES like "general_log";#开启日志。
show variables like '%timeout%';#可以查看锁等待超时时间。

#命令是用来查看当前运行的所以事务。
select * from information_schema.innodb_trx;
在执行结果中可以看到是否有表锁等待或者死锁，如果有死锁发生，可以通过下面的命令来杀掉当前运行的事务：
KILL 后面的数字指的是trx_mysql_thread_id值10,是事务对应的线程id。这个数据库连接就断开了。
KILL 10;
information_schema.innodb_trx的事务主键trx_id值为150281。
在下面的select * from performance_schema.data_locks里查出来的字段ENGINE_TRANSACTION_ID值也是150281。
select * from performance_schema.data_locks把（锁-事物）组合都列了出来，无论是已持有的还是等待的锁。
select * from performance_schema.data_lock_waits;把（锁-事物）组合都列了出来，只包含等待的锁。


-- #springboot开一个事务一个连接，会多一个线程。
-- show STATUS like "Threads%";
-- show engine innodb status;#日志太难看了
-- #打开锁监控
-- set global innodb_status_output=ON;
-- set global innodb_status_output_locks=ON;

show processlist;#显示哪些线程正在运行

#Unknown table ‘INNODB_LOCKS’ in information_schema
#innodb_locks表在8.0.13版本中由performance_schema.data_locks表所代替，innodb_lock_waits表则由performance_schema.data_lock_waits表代替。
#这个命令会打印出 InnoDb 的所有锁信息，包括锁 ID、事务 ID、以及每个锁的类型和模式等其他信息。
#等价于5.7下的select * from information_schema.innodb_locks;
select * from performance_schema.data_locks;#找出哪个事务持有锁，mysql8.17
select * from performance_schema.data_lock_waits;

#select * from sys.innodb_lock_waits;#找出哪个事务持有锁，mysql5.7。sys库是performance_schema的视图.当Mysql发生锁等待情况时在线查看

#查询大师务
select * from information_schema.innodb_trx where TIME_TO_SEC(timediff(now(),trx_started))>10
# 查询所有正在运行的大事务及运行时间,事务是running状态，还是wait状态。
select t.*,to_seconds(now())-to_seconds(t.trx_started) idle_time from information_schema.innodb_trx t

# 查询事务详细信息及执行的SQL
select now(),(UNIX_TIMESTAMP(now()) - UNIX_TIMESTAMP(a.trx_started)) diff_sec,b.id,b.user,b.host,b.db,d.SQL_TEXT 
from information_schema.innodb_trx a inner join information_schema.PROCESSLIST b
on a.TRX_MYSQL_THREAD_ID=b.id and b.command = 'Sleep'
inner join performance_schema.threads c ON b.id = c.PROCESSLIST_ID
inner join performance_schema.events_statements_current d ON d.THREAD_ID = c.THREAD_ID;


show global status like "table_locks%";#Table_locks_immediate 表示立即释放表锁数，Table_locks_waited表示需要等待的表锁数。
show status like 'lock%';
show status like '%wait%';
show status like 'table_locks_waited';#查看不能立即获得的表的锁的次数。
show status like 'innodb_row_lock%';#通过检查InnoDB_row_lock状态变量来分析系统上的行锁的争夺情况。



##############################

SELECT * from testtable

explain update testtable set money=money+7 where id=1 and (money<=(401000.00-7.00))

explain SELECT * from testtable WHERE id=1
explain SELECT count(*) from testtable WHERE id=1
explain SELECT count(*)  from testtable
explain SELECT *  from testtable

CREATE TABLE course_2 (
	cid BIGINT(20) PRIMARY KEY,
	cname VARCHAR(50) NOT NULL,
	user_id BIGINT(20) NOT NULL,
	cstatus varchar(10) NOT NULL
);


-- for AT mode you must to init this sql for you business database. the seata server not need it.
CREATE TABLE IF NOT EXISTS `undo_log`
(
    `branch_id`     BIGINT(20)   NOT NULL COMMENT 'branch transaction id',
    `xid`           VARCHAR(100) NOT NULL COMMENT 'global transaction id',
    `context`       VARCHAR(128) NOT NULL COMMENT 'undo_log context,such as serialization',
    `rollback_info` LONGBLOB     NOT NULL COMMENT 'rollback info',
    `log_status`    INT(11)      NOT NULL COMMENT '0:normal status,1:defense status',
    `log_created`   DATETIME(6)  NOT NULL COMMENT 'create datetime',
    `log_modified`  DATETIME(6)  NOT NULL COMMENT 'modify datetime',
    UNIQUE KEY `ux_undo_log` (`xid`, `branch_id`)
) ENGINE = InnoDB
  AUTO_INCREMENT = 1
  DEFAULT CHARSET = utf8 COMMENT ='AT transaction mode undo table';
