1 .netty 权威指南 
 marked:1.异步阻塞的缺点 : 多个连接最会使线程池被阻塞。
        2.read，write  byte的数目为0，证明对面的网速很慢，应该注册事件，下次再读或者写。
        3.web socket 新的html5协议，开始用html进行握手协议,后来会对协议进行简化。
        4.udp协议。

2.弹幕服务器:

1.架构 1.0:
                       [client]  ----- >[chat-server][client]
                          |发送                         |转发
                    [msg-server] [msg-server] [msg-server]
                                      |
                                  [push_server]     存在问题msg丢失。不好做合并发送，延迟发送,高峰速度限流等操作。对发送消息的用户，必须是登录整个后台的，所以又存在一个分布式session的问题， 没有办法在后端对单个用户进行限流,还是要分布式session的问题
以前是前端认证登录md5连接msg。没有针对单个用户进行限流，单个用户利用netty4自带的low-water high-water进行限流，push_server 收到消息后是单线程单连接转发给各个msg服务器。所以带宽压力不大，但是略微有些延迟.push-server-ip 竟然配的是外网IP,这样流量都走的外网。而且慢，msg-server 连push-server 走内网下行压力会小。

2.架构 2.0:
                      [client]      合并多个同一room_id消息节省tcp包头(首先要根据room_id做缓存), 同时push-server可以N个msg一起给push-server.登录和PHP_SERVER用一个session_id,可以自己限流(高峰期大room降级,丢掉一些).更改json协议，改成abc#dd#ee#ff#
                      [client]   ------> [php-server] ---------合并,延迟发送,限流,判断登录--------> [push-server] 
                      [client]                |                                                         |                 
                         |                    |                                                         |
                         |                [chat-server]                                                 |
                         |                    |                                                         |
                         |                    |                                                         |
                         |----------------->[msg-server] ————————————————————————————————---------------|                                  
                                            [msg-server]     


3.架构 3.0  
           php-server -zookeeper get 到 push-server-ip>  push_server  不存在nginx单点的问题
                                    nginx ->转发push-server 耦合性比较弱

各部分性能分析。当前经测试运行时消耗的最大带宽为600Mb/s,每秒75MB的消息量,75 * 1000 * 1000 /300 = 250000的消息量/s。
极端情况下要求大主播每秒展现最大弹幕量不小于100, 大主播的观众一般在百分之80左右,总弹幕量90%所以，要求总弹幕量在225000左右的要给大主播，大主播的人数一般在30万左右。 30 * 10000 * 100 / 225000 = 160 台机器.这个时候 120 * 160 * 300 =  5.76M,需要push_server发送,
千兆网发送 1m 约为20ms, 那么这边就是50ms,两台push机器。100ms nginx。 总时长 1.2s，
限制平均 30 / 160 =  2500人 / 每台机器,单个房间超过2500的人 20分钟 T下线一次，从时间最长的开始T。
然后status返回的数据中，抽出最后10个来随机以保证，大主播开播抖动过大。然后session时间是1小时，超过1小时的close 然后重连。
即使当人数达到 10000人 CPU的消耗 40% 也只有2G，load 不到0.3 

4. zookeeper 的研究
  1. 主从监控。 2, 名字服务器(类似DNS,名字服务器监控)。 3, 主从热备,负载均衡(互相竞争)。
  zookeeper选主策略。 zookeeper 原子广播。  paxos watch的原则。  开源客户端zookclient. 馆长.session 桶管理。
  2.paxos : 1 proposal 向各个receiver发送提案(p1,v1),等到所有accepter 回复。2.第二阶段进行确认。如果accepter 的提案被更高的 proposal提出了那么，提案被否决。 2.当proposal 向receiver的提出了更高的p，如果receiver 之前有这个提案的值了就用之前的。目的是更快的达成一致 而不是 完成自己。
paxos 和  zookeeper 协议的共同点。 两阶段。 半数以上 可以防止脑裂。
zookeeper 的应用，alibaba 的canal(主从热备)。kafka 负载均衡。dubbo 名字服务注册。
quanmin的应用push-server的主从热备。

5.redis热备的目的 主要还是防止数据量过大，重新恢复时间比较长。

6.timsort 对 反序，和基本有序的数据处理 较原来的merge sort要快很多(5倍左右)。 binary-sort在里面用到(而且还是稳定排序)。

7.跳表,快排(随机性较强的时候占优势)，堆排序,二分插排(较为有序的时候比较占优势),timsort(较为有序的时候比较占优势)

8.对status增加push_server的连接信息(防止push-server还未连上就对其进行发送消息) 以及上次 msg_server 的 timestamp , 防止msg_server 已经和断开连接chat_server的连接。如果 timestamp 过期则证明push_server 已经失效了（或主动清理）。前端进行过滤。

9.
线程池的关键点是：1、尽量减少线程切换和管理的开支； 2、最大化利用cpu。
对于1，要求线程数尽量少，这样可以减少线程切换和管理的开支；
对于2，要求尽量多的线程，以保证CPU资源最大化的利用。
 
所以对于任务耗时短的情况，要求线程尽量少，如果线程太多，有可能出现线程切换和管理的时间，大于任务执行的时间，那效率就低了；
对于耗时长的任务，要分是cpu任务，还是io等类型的任务。如果是cpu类型的任务，线程数不宜太多；但是如果是io类型的任务，线程多一些更好，可以更充分利用cpu。
所以：
高并发，低耗时的情况：建议少线程，只要满足并发即可；例如并发100，线程池可能设置为10就可以
低并发，高耗时的情况：建议多线程，保证有空闲线程，接受新的任务；例如并发10，线程池可能就要设置为20；
高并发高耗时：1要分析任务类型，2增加排队，3、加大线程数。
抢占式上下文切换(CPU时间片用尽),让步式上下文切换(锁的影响)。

10.惊群效应
    线程池中如果有任务进来使用signalall 会引发，所有的等待线程全部醒来。造成上下文切换过多。
11.弹幕服务器最近出现的一个bug:
   1. 由于status get_info 出现了遍历使用了非线程安全的集合，导致throw 消息被捕捉后，没有给客户端返回，这时候客户端没有设置超时处理导致领取错误，卡住。
12. ssd 写要比读慢一个数量级，因为，1.ssd要擦除整个block快数据，2.ssd 用的是copy on write ,每写一次都是要复制的。
13.常用的数据一些时间信息
SSD 随机读 0.1ms，     硬盘 换道 5 找到数据 2 7ms 平均  
内存读 100ns , 网络距离 1000公里 约为 30ms 来回。(不考虑拥塞)
内网传输 来回 0.5ms,ssd 随机写 1ms 
千兆网发送1MB 数据 10ms 从硬盘写入 1mb 20ms

1.zookeeper
1.zookeeper 服务器列表，修改hostprider.(动态读)  2.客户端访问离自己最近的机器。继承修改hostprovider 
2.zookeeper 的主从机制，zookeeper 有的需要对内容进行修改的时候 运用ACL做fencing
3.zookeeper 可以用做信息推送器(语言包列表),可以做masterElection canal, YARN,负载均衡例如(KAFKA 的 zookeeper控制broken的写入，消费者对每个topic的分片进行负载均衡)。DUBBO 的 服务注册。
4.分布式锁，分布式队列 关注自己的前一个，防止产生惊群效应。
5.zookeeper setData的时候可以 判断下VERSION 来做CAS 这样的事务型操作。
6.zookeeper 的启动策略,snap + filetxtn,都是用zxid的版本号来初始化的,将filetxtn初始化放入commitlog的内存中，如果follower 在commitLog的 low 和 high之间那么将使用diff 模式进行恢复。如果大于那么将使用。。。。。。
7 zookeeper 进行filextLog的时候会使用预分配防止过多的硬盘读写








