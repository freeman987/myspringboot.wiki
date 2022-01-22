
每一步业务操作前都进行幂等判断。
每一步业务操作后都要记录TRY，CANCEL，CONFIRM。。
在try部分只记录TRY，在cancel方法里记录为CANCLE，在comfirm方法里记录CONFIRM。

在try里，还需要判断TRY，CANCEL，CONFIRM。
在cancle里，需要判断CANCEL和TRY。为啥不判断CONFIRM，因为你本来就是取消已提交的任务。


--------------
幂等-重试，空回滚-宕机，悬挂-超时。业务表加冻结字段。---超时，重试，宕机。

2pc：JTA，XA，一阶段不提交，异常回滚。prepare，第一阶段锁资源。

Seata的AT模式，必须是关系性数据库，不能是redis。
AT是自动补偿，TCC是手动补偿，事务侵入性太强。TCC没有AT模式的全局行锁。

tcc（交易，金融比电商用的更多，最终要用到对账，第一阶段提交，异常undolog补偿）。

可靠消息。
最大努力通知。

回滚。
或者补偿。
==============
hmily
jar包，
config配置
@Hmily注解
commit方法和cance rollbackl方法。

https://dromara.org/projects/

--------------------

seata.tx-service-group=my_test_tx_group ---> 事务分组配置（在v1.5之后默认值为default_tx_group）
seata.service.vgroup-mapping.my_test_tx_group=default  ---> 指定事务分组至集群映射关系（等号右侧的集群名需要与Seata-server注册到Nacos的cluster保持一致）
seata.registry.type=nacos  ---> 使用nacos作为注册中心
seata.registry.nacos.server-addr=nacos注册中心IP:端口
seata.registry.nacos.application=seata-server ---> Seata服务名（应与seata-server实际注册的服务名一致）
seata.registry.nacos.group=SEATA_GROUP ---> Seata分组名（应与seata-server实际注册的分组名一致）



获取事务分组(服务启动时加载配置): spring/springboot可配置在yml、properties中，对应值"my_test_tx_group"即为事务分组名，若不配置则默认以：spring.application.name值+"-seata-service-group"拼接后的字符串作为分组名

查找TC集群名:拿到事务分组名"my_test_tx_group"拼接成"service.vgroupMapping.my_test_tx_group"查找TC集群名clusterName为"default"

查询TC服务:拼接"service."+clusterName+".grouplist"找到真实TC服务地址127.0.0.1:8091

--------------------
seata-spring-boot-starter分库不分表
spring-cloud-starter-alibaba-seata微服务调用

-----------------------
1，每个业务库中必须包含 undo_log 表，若与分库分表组件联用，分库不分表。

2，使用注解开启分布式事务时，若默认服务 provider 端加入 consumer 端的事务，provider 可不标注注解。但是，provider 同样需要相应的依赖和配置，仅可省略注解。
3，使用注解开启分布式事务时，若要求事务回滚，必须将异常抛出到事务的发起方，被事务发起方的 @GlobalTransactional 注解感知到。provide 直接抛出异常 或 定义错误码由 consumer 判断再抛出异常。

------------------

本地事务提交需要本地锁+全局锁。
全剧事务提交需要全局锁。

--------------------------------
<dependency>
    <groupId>io.seata</groupId>
    <artifactId>seata-spring-boot-starter</artifactId>
    <version>1.4.2</version>
</dependency>


隔离性：数据从一个状态迁移到另外一个状态，中间结果不被观察到。



=========================
分布式多线程由全局表保证。

seata
A,abstractAutoProxyCreator
wrapifNecessary
invoke

1，@GlobalTransactional
创建一个代理对象（目标方法所在类的代理对象）。
2，Begin开始事务，向seata服务端发送一个请求，向GlobalTable写入数据。
3，创建代理数据源DataSourceProxy
4，前置镜像，后置镜像。

before
excute--excute代理方法---excute目标方法。
（
insert没有前置镜像，因为insert之前是没有数据的。
delete没有后置镜像，因为after之后是数据被删没有数据。
update二者都有：更新前的的数据和更新后的数据。
）
after
注册分支事务register()。
before和after返回结果封装成Undolog对象，，插入Unlog表。
commit（业务sql和undolog一起调教）
5，report向seata服务端报告一阶段情况。
--------------


B,IntializingBean
afterPropertiesSet方法，初始化TM RM---initClient
seata客户端和服务端就可以发消息了，比如向seata服务端发送一个消息请求，向GlobalTable写入数据。
------------------------

-------------
long,bigint(20)雪花数

预估3年的增长，其中增长快的，要预先分库分表。

spi就是让接口找实现的。


hikariCP,druid,tomcat-jdbc,dbcp,c3p0几种连接池

----------
sharding jdbc
内存限制----OLAP---归并速度慢---吞吐量大，数据量大，--流式归并
链接限制----OLTP---内存归并，放到一起---事务性强的，实时的。


---------

1，outer注解rollbackFor = Exception.class，inner没有注解rollbackFor = Exception.class，
无论outer还是inner抛出异常都会回滚。
2，outer没有注解rollbackFor = Exception.class，inner注解rollbackFor = Exception.class，
outer抛出异常，都不会回滚。---
inner抛出异常，都回滚。
---------------------------
有aop同时，还有try catch。
outer:
try{
inner
}catch{
}

inner:
1/0


1,outer和inner都有rollbackFor = Exception.class,outer和inner传播级别都是request。
inner抛出异常，先被inner的AOP截获，处于回滚状态，所以即使outer调用的inner，outer进行了try catch也捕获不到inner的异常。因为outer和inner处于同一事物，所以outer跟着inner也进行回滚。
2，如果inner传播级别改为request_new，其他不变。
inner抛出异常，先被inner的AOP截获，处于回滚状态，所以即使outer调用的inner，outer进行了try catch也捕获不到inner的异常。因为outer和inner不处于同一事物，所以outer不会跟着inner也进行回滚。
3，在2的inner传播级别改为request_new基础上，把outer去掉try catch，outer也会跟着inner回滚。

//内部事务是REQUEST_NEW，如果不加try catch，外部事务会跟着内部事务一起回滚
//内部事务是REQUEST_NEW，如果加try catch，外部事务不会跟着内部事务一起回滚---
//内部事务是REQUIRED，无论加不加try catch，外部事务会跟着内部事务一起会回滚（因为是同一个事务）
 


-------------------------
1，首先要注意的是spring的默认回滚，roll－back＝“runtimeException”，即spring只回滚接收到的运行时异常，对于其他异常则不回滚；默认不修改的话，只回滚RuntimeException或者Error；

2，对此我们可以针对性的添加需要回滚的策略，或者直接显示设置roll－back＝“Exception”，即回滚所有异常；

3，需要注意的是：普通情况下，如果异常被try－catch处理了，并为进一步抛出异常，那么由于spring并未接受到异常，所以也不会回滚；

4，异常分为应用层抛出的异常，以及数据库的异常，如果是前者，可以正常应用spring的事务传播规则，如果是后者，那么一旦发生，数据库端就已经放弃事务，也就没有回滚一说；
例：int10/0为应用层的异常，可以正常回滚；insert提交一个已存在的唯一字段，那么数据库会报错，由于事务本身也是由spring告之数据库处理，这种情况下，由于数据库已经放弃事务，那么spring层面也不能进行事务回滚；
---------------
5，正常情况下不会出现一个接口的bean进行嵌套调用，如果有，该情况下，由于代理类不再使用spring动态代理中的接口实现的方式，而是采用cglib的继承实现方式，同样也会导致传播失效；
假如有个接口，它包含两个方法a和b，然后有一个类实现了该接口。在该实现类里在a上标上事务注解、b上不标。
在方法b里this调用方法a，其它保持不变，controller此时调用的方法b，a和b会有事务吗？都没有。
    @Transactional
    @Override
    public void doNeedTx() {
        System.out.println("execute doNeedTx in ServiceImpl");
    }

    //no annotation here
    @Override
    public void doNotneedTx() {
        this.doNeedTx();
    }


我们调用的方法不带注解，因此代理类不开事务，而是直接调用目标对象的方法。当进入目标对象的方法后，执行的上下文已经变成目标对象本身了，因为目标对象的代码是我们自己写的，和事务没有半毛钱关系，此时你再调用带注解的方法，照样没有事务，只是一个普通的方法调用而已。所以这个问题的答案就是没有事务。

-------------
    @Transactional
    @Override
    public void doNeedTx() {
        System.out.println("execute doNeedTx in ServiceImpl");
    }

    @Transactional
    @Override
    public void doNotneedTx() {
	userMapper.insert();//这个insert有事务
        this.doNeedTx();//这条语句没有事务
    }
-------
没有通过代理对象而直接调用a()方法，a()方法上的注解的事务传播机制无效的。需要代理对象userservice.a()调用。
//如果this.a，a上加事务注解，b上没有加事务注解，结果导致a和b都没事务。注意this.a和userservice.a()区别。
@Service
UserService{

@Autoawired
UserService userservice;

@Transaction
public b(){
userservice.a();//如果a是私有方法也不行。
}


@Transaction
public a(){
}


}

-------------
private方法不能被继承，final方法不能被重写，static方法和继承不相干，所以它们3个的事务不起作用。
不过Spring选择让protected方法和package方法不支持事务，所以只有public方法支持事务。


-------------


6，事务的传播机制较为常用的为：required，required－new，support。
外required，内required_new。外层异常回滚，不波及内层。内层异常回滚，会波及外层。


7，新开一个线程new Thread是不同的事务，因为都属于不同的线程，新线程事务和传播机制无关了。
新线程里没有旧线程里的数据库connection连接，所以不可能是同一个事务了。事务的传播机制都是在同一个线程里的概念。
新开线程他的事务就当作不同的http接口看待，就好理解了。
--------------------
一些开源的框架：
dromara.org/projects/


本地事务：springboot @Transaction。
jdbc通过Connection对象来开启关闭提交事务。
不同数据库必然用不同的connection对象。

查询挂起的事务，并kill掉
select * from information_schema.innodb_trx
KILL 123456


分布式事务：seata  @GlobalTransaction(name="createOrder")。
另外request_new等传播事务已经失效了，是给本地事务用的。
不同数据库肯定是不同的connection对象。
1，夸库，跨数据源。
2，分库分表。
3，服务拆分，跨服务。
不同服务进程，肯定不可能是同一个connection对象，即使同一个数据库。何况服务拆分了，数据一般也是拆分的。

-----------------
分布式事务之：
2PC：TCC和XA
XA强一致性，整个过程一直阻塞。预准备和提交一直是阻塞状态。利用数据库特性。prepare commit rollback。只能用于关系性数据库。
TCC最终一致性，添加冻结字段（放在业务表里，解决并发问题）。try confirm cancel。幂等性判断和空回滚。不局限于关系性数据库，不局限于java应用。try confirm cancel都要自己实现。
--------------------
一般框架实现的事务都是2pc，很少有用3pc的。
--------------------
java对XA的支持jta。
--------------------
XA在数据库级别做的，依赖数据库自身的特性。一阶段不提交的，占有资源阻塞的，效率低。强一致性。
AT是在应用级别做的，有点像XA，局限于关系性数据库，必须java应用。自动化。一阶段要提交的的。
TCC不局限于关系性数据库，不局限于java应用。try confirm cancel都要自己实现。手动的。最终一致性。
--------------------
seata分布式事务。AT，TCC，Saga，xa模式
TC单独一个服务，全局事务xid，分支事务bid，全局分布式锁。RM，TM客户端本地。

-----------
AT模式：
undo log----不是数据库自身的undo log，自己创建undo log表。原生XA（非seata XA）是用用数据自身的undo log。
第一阶段：数据和回滚日志在同一个本地事务提交。释放本地锁和连接资源。
第二阶段：提交异步。会滚通过一阶段回滚日志日志进行反向补偿。
写隔离：
一阶段，本地事务提交前，需要拿到全局锁。本地锁是for update。
尝试几次获取不到全局锁，会滚本地事务，释放本地锁。

找入口：AOP后置处理器，方法拦截器，Autoconfigure

1，seata动态切换数据源，跨数据库。


2，跨服务。
@RestController
@RequestMapping("/account")
public class AccountController {
    @Autowired
    private AccountService accountService;
    
    @RequestMapping("/debit")
    public Boolean debit(String userId, int money) throws Exception {
        // 用户账户扣款
        accountService.debit(userId, money);
        return true;
    }
    
}

public class AccountServiceImpl implements AccountService {
    @Transactional///////----------这个本地事务Transactional注解一定要加
    @Override
    public void debit(String userId, int money){

------------------------
@FeignClient(name = "account-service",path = "/account")
public interface AccountFeignService {
    
    @RequestMapping("/debit")
    Boolean debit(@RequestParam("userId") String userId,@RequestParam("money") int money);
}

@Component
@Slf4j
public class FallbackAccountFeignServiceFactory implements FallbackFactory<AccountFeignService> {
    @Override
    public AccountFeignService create(Throwable throwable) {

        return new AccountFeignService() {
            @Override
            public Boolean debit(String userId, int money) {
                log.info("账户服务异常降级了");
                // 解决 feign整合sentinel降级导致Seata失效的处理  此方案不可取
                //
//                if(!StringUtils.isEmpty(RootContext.getXID())){
//                    //通过xid获取GlobalTransaction调用rollback回滚
                //  可以让库存服务回滚  能解决问题吗？  绝对不能用
//                    GlobalTransactionContext.reload(RootContext.getXID()).rollback();
//                }
                return false;
            }
        };
    }
}


public class OrderServiceImpl implements OrderService {

    @GlobalTransactional(name="createOrder")
    public Order saveOrder(OrderVo orderVo) {
        Boolean debit= accountFeignService.debit(orderVo.getUserId(), orderVo.getMoney());
        //特殊情况，遇到服务降级，异常被提前处理了。orderservice感知不知道异常，服务就失效了，遇到错误整个事务不会回滚。//所以代码里需要对降级判断，重新抛出异常。
//        if(!debit){
//            // 解决 feign整合sentinel降级导致SeaTa失效的处理
//            throw new RuntimeException("账户服务异常降级了");
//  
    }



