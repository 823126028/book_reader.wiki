# 

------

上周五,在部门内部交流各种分布式锁的优缺点时，有同学提出zookeeper在发生集群内部网络分裂时会发生一致性错误。由于集群脑裂,出现了对共享资源的争抢，导致分布式锁并没有起到作用。
然而对ZK不是特别了解的我觉得复杂的ZK是一致性存储方面不会出现低级错误，即使是一瞬间，旧的leader并没有意识到自己不再是leader的情况下也不应该出现DataNode(EphemeralNode)不一致的情况。
那么为什么有些同学会认为master失联会引发数据不一致呢？ 我猜测应该是有些同学认为 client 连接的 follower 与 master 失去连接之后，new master会去除所有相关client 创建的Ephemeral Node, 导致new master可以创建 相关的EphemeralNode 而出现不一致? 虽然情况不能一一列举，但是我们捋一捋 session 和 ephemeralNode 建立时的流程，应该能举一反三去解决疑惑。

## 脑裂
既然提出了网络分裂,那我们就要讲讲脑裂的定义和影响。

- 脑裂:由于某些节点的失效，部分节点的网络连接会断开，并形成一个与原集群一样名字的集群，这种情况称为集群脑裂（split-brain）现象。这个问题非常危险，因为两个新形成的集群会同时索引和修改集群的数据。

现在的各个开源分布式系统相对比较成熟，由于笔者经验欠缺，没有在真实系统中遇见脑裂的现象，所以只能自己编造一个可能产生脑裂的系统：
![脑裂的例子][1]

> 上面是笔者编造的一个HA的文件修改系统，master 负责定时向file.a写信息，slave 监控master状态，如果master失败，slave接过master的枪。这个时候如果master 和 slave 之间的网路出现故障，而master并没有宕机，slave也开始对file.a进行写操作，这个时候就会出现文件的错乱。

## zk 集群网络故障会发生什么？

由于 zookeeper 由 quorum 机制进行选主，所以即使原来的 group 分裂成两部分，leader 也有且最多一个。
那会不会有一些临界情况呢？ 这个时候我们就要看看leader 是如何自己放弃 leader位置的，而follower是如何发现leader 已经易主的呢,在这之间是否有临界情况呢？

1. leader 检测：leader会在成为主之后不断检测自己是否符合quorum情况(follower 数目大于 1/2 )，如果已经不符合就进入lookingfor状态, (因为网络故障，暂不考虑其他节点，通知他已经不是leader的情况)。

``` java
 代码位置: org.apache.zookeeper.server.quorum.Leader.lead()
 while (true) {
                Thread.sleep(self.tickTime / 2);
                if (!tickSkip) {
                    self.tick++;
                }
                HashSet<Long> syncedSet = new HashSet<Long>();
                // lock on the followers when we use it.
                syncedSet.add(self.getId());
                for (LearnerHandler f : getLearners()) {
                    // Synced set is used to check we have a supporting quorum, so only
                    // PARTICIPANT, not OBSERVER, learners should be used
                    if (f.synced() && f.getLearnerType() == LearnerType.PARTICIPANT) {
                        syncedSet.add(f.getSid());
                    }
                    f.ping();
                }
              if (!tickSkip && !self.getQuorumVerifier().containsQuorum(syncedSet)) {
                //if (!tickSkip && syncedCount < self.quorumPeers.size() / 2) {
                    // Lost quorum, shutdown
                    shutdown("Not sufficient followers synced, only synced with sids: [ "
                            + getSidSetString(syncedSet) + " ]");
                    // make sure the order is the same!
                    // the leader goes to looking
                    return;
              } 
              tickSkip = !tickSkip;
          }

```


2.  follwer 在follower.followLeader() 内部socket close 后，进入looking 模式，进行重新选主。新选出来的主有所有的数据，因为新的主上一定有最新的txid和session 信息。

``` java

        case FOLLOWING:
                try {
                    LOG.info("FOLLOWING");
                    setFollower(makeFollower(logFactory));
                    follower.followLeader();
                } catch (Exception e) {
                    LOG.warn("Unexpected exception",e);
                } finally {
                    follower.shutdown();
                    setFollower(null);
                    setPeerState(ServerState.LOOKING);
                }
                break;
```


以上论证了 zk 集群在网络故障时不会长时间出现 两个master 同时错在的情况，然而在其他follower已经选出新主，旧的leader 并没有放弃主的情况下。这个时候临时节点有没有可能出现不一致呢？ 这就要看临时节点的存放位置是和如何移除的逻辑:

- 情况 1: client 连接的 follower 与新leader断了，新leader上这个follower上的session 和 DataNode 都消失了，如果ZK 的设计是这样的那么 的确会出现 旧master上的ephemeralNode 依然存在而 新master上可以建立的ephemeralNode节点的情况(分布式锁并没有起作用)

- 情况 2: session 的管理 和 DataNode 一样，创建和删除都是先经过master进行 quorum proposal，并在大于 1/2的follower上都存有相同副本的情况，在这种设计的情况，session在新的master必然是存在的，这样必然不会出现其他client能再次创建ephemeralNode的情况(分布式锁没有失效)，然而这个session如何迁移，由谁来失效呢？

## 集群下 zk 如何管理 session呢？

其实关注 ephemeralNode 如何自动消除就是关注session的管理，因为ephemeralNode的监控功能是服务端对 zk client的session 的心跳移除来实现的。

# 1. 创建session：
 client和server建立连接,会触发session的创建,follower的责任链会将createSession请求交付给leader,leader收到请求后,会发起一个createSession的Proposal，如果表决成功(quorm)，最终所有的Server都会在其内存中建立同样的Session。等表决通过后，与客户端建立连接的Server为这个session生成一个password，连同 sessionId，sessionTimeOut一起返回给客户端（ConnectResponse）。任何一个Session只能被一个Server所服务,Leader会保留每个Session被哪个Server所持有. 
 ![ ][1]

 
 
 
 
 
 

# 2. session 同步
 client每次向follower发送消息或者发送心跳消息时，都会把timeout 存在 follower里。而follower 会定时 执行ping 命令，把session的信息同步给master,（LearnerSessionTracker中的touchTable）发送给Leader，在LearnerHandler线程中run方法轮询处理Follower发送给Leader的消息,执行touch方法（即sessionTrackerImpl的touch方法，目的是“延续”session过期时间）。

# 3. session 的 tracker
由上面的叙述大家应该猜到了其实所有session的移除和超时计算都是由leader决定的,session的状态，完全有leader保持，follower只是定期通过ping把自己维护的session信息包括过期时间发送给leader，leader决定是否过期，以及发送closeSession提议。Leader会周期性的检测全局Session列表,是否有过期的,如果有,将会向所有的Follower发送cloaseSession提议,Follower在接收到提议后,将Session删除。

# 4. 客户端重试 session 换到其他 follower的情况。
client 其实是处于一个不断重连的状态，如果没有连上，会尝试连接其他的服务器，因为各个follower (在RW 可写的机器上)都存在着session数据，如果session没有超时，客户端直接可以通过带上的sessionId 和 passwd进行重连。但是如果这个过程如果耗时过长，超过 SESSION_TIMEOUT 后还没有成功连接上服务器，那么服务器认为这个session已经结束了。客户端重新连接上了服务器，服务器会告诉客户端SESSIONEXPIRED(发生在sessionTracker.checkSession(),如果找不到session,将会导致sessionExpired)。此时客户端要做的事情就看应用的复杂情况了，总之，要重新实例zookeeper对象，重新操作所有临时数据（包括临时节点和注册Watcher），所以客户端必须要对sessionExpire进行处理。

通过上面的叙述，其实大家已经很清楚由于session的管理是在master上，所以新的master拥有所有的session数据，在新master创建的node 不会有重复数据，而老的master已经不能成功proposal 新的提交，所以分布式锁在上述的极端情况下亦不会出错。








