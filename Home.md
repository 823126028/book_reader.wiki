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

