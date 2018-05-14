# jgroups 包

------

分布式条件下互相通信的工具包：

## UDP 

- IP Multicast 

ip multicat 是一种网络协议是以UDP 多播方式进行数据传播，对LAN里的所有机器进行广播，广播的IP 是指定网段的保留IP，一般会限制TTL，所以在广域网中可能会被路由器丢弃。IP Multicast 在网络中发出一个包其他在局域网的主机监听该IP的都能收到包，能减少主干网的流量。

## TCP
- innitial address:
在TCP中innitial address提供初始需要连接上的IP，然后根据connect的group 相互发现，得到所有新的ADDRESS 最后互相连接。

# Guava 包

## EventBus

在@subscribe的时候不加 @threadsafe的注解会导致，调用内部handler的时候全部都是带同步锁的。









