
https://github.com/xuxueli/xxl-job/tree/master
https://blog.csdn.net/u012702547/article/details/123808830


1,
doc：项目文档
xxl-job-admin：任务调度平台
xxl-job-core：核心代码
xxl-job-executor-samples：案例
由于 xxl-job 运行需要数据库，所以接下来我们就来配置数据库，先找到数据库脚本，在 doc/db/tables_xxl_job.sql 位置。

2,
项目启动成功后，浏览器输入如下地址 http://localhost:8080/xxl-job-admin/toLogin，就可以看到登录页面了：
默认的登录账号是 admin/123456。



3,mac下，/根目录不允许新建目录，所以把所有代码和配置文件的/data/xxx/xxx前面添加/Users/wuxiaotian/logdir/data/xxx/xxx

https://blog.csdn.net/weixin_43125789/article/details/120414761
如果以集群启动，任务以轮询策略进行执行