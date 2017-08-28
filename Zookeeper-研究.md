#　zookeeper的功能

1. 名字服务器(类似DNS,名字服务器监控)。 
2. alibaba 的 canal(主从热备)   YARN。
3. 负载均衡例如(KAFKA 的 zookeeper控制broken的写入，消费者对每个topic的分片进行负载均衡)
4. zookeeper 可以用做信息推送器(语言包列表)
5. dubbo服务注册。 
6. 分布式锁，分布式队列 关注自己的前一个，防止产生惊群效应。
7. quanmin的应用push-server的双主选择。 
8. quanmin 任务分发处理系统(负载均衡,进度通知)

# zookeeper流程解读 :
1. client 
2. sendThread，如果状态不为sync就会不断进行重连。
3. eventThread 负责处理EVENT 数据。
4. packet 基本数据 执行命令后 packet.wait.等待pending数据返回才能继续执行。
5. outgoing  发送队列。
6. pending 等待数队列。
7. setWatcher 将watcher放入本地的HashMap中。

## zookeeperMain 启动:
1. loadDB:先搜寻snapshot_zxid 校验算法通过,然后寻filetxnt数据找记录的log中寻找zxid 小的第一列数据(校验通过)然后恢复数据。
2. 将filetxtn初始化放入commitlog的内存中，如果follower 在commitLog的 low 和 high之间那么将使用diff 模式进行恢复。
3. 如果大于那么将使用tunc + diff,如果全量复制使用snap 模式,进行filextLog的时候会使用预分配防止过多的硬盘读写。

zookeeper node tree 是一个map数据结构，带child的节点。

单机版处理数据的责任链
pre. 组装数据
sync. 进行一个缓冲存入log，当log大于多少进行flush,并产生snapshot.(更改型的)
final 根据命令执行，对zookeeperNode 进行处理。并产生通知信息，返回修改后的数据
sync 到服务端，服务端pre之后final返回向大家传输watch消息
exsit 过程
客户端组装数据 packet .这个时候使用packet.wait等待数据，将数据放到pending_list。
然后经过zookeeper服务端的责任链 final 里面 , setWatcher 本身的cnxx这个channel在服务端就被抽象了。
create 等事务型数据。
在final里处理数据。
返回stat 并通知


2 集群版
启动机器并load数据。
进入选主模式
如果一直是looking模式会一直尝试。
1.向所有的follower send自己的信息 logical_lock为0.
2.不断接受别的follower发来的信息。
3.如果别的是looking 状态:
	1.根据epoch > self.epoch,清除所有的数据，并设置自己的epoch,zxid为对方的。
	重新发送投票。
	2.如果epoch 小于自己 直接丢弃。
	3.如果epoch == 自己，如果zxid比较大更换zxid 并广播数据。
 如果别的是 flowing 或者是 leader
 如果epoch == 自己的 同上面一样参与投票。
 如果epoch != 自己  重新记录 outrecorading 如果大于一定数目 且主是一个。
选出主之后，根据机器Id 确定自己是leader还是follower。初始化leaderZookeeper
如果自己是leader 开启cnnxaccper 建立连接，处理各个follower的数据。
这个时候向follower发送epoch,并等待follower返回。并处理zxid,进行数据的同步
follower 当得知自己自己是follower的时候，尝试去连接leader并且同步自己的信息。最后
不断的接受和处理leader的信息

3.原子广播阶段。
Follower链
sync             follower
sendAckSync      commit
                 final

Leader链
               pre
sync           propasal request
recvAck        commit
               toBeApplyed
               final

客户端发送数据给follower，follower如果是事务数据转发给主进行处理。
然后等待acck(如果不ack直接放弃主，进行重新选主),将数据写入log。等待commit数据，最后进行返回。

主得到数据，进行propsal给各个客户端，并计入log，然后等待返回，如果返回大于一半提交，并向其他的follower发送提交信息。
最后返回数据，final如果是自己的就返回客户端，不是就不返回。

1.zookeeper 服务器列表，修改hostprovider.(动态读) 2.客户端访问离自己最近的机器
2.zookeeper 的主从机制，zookeeper 有的需要对内容进行修改的时候 运用ACL做fencing 5.zookeeper setData的时候可以 判断下VERSION 来做CAS 这样的事务型操作。