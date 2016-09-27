ReentraintLock:
state,exclusive_thread
Sync: 
FairSync: tryAcquire: state 为 0 的时候尝试获取，CAS 获取了之后改变state,改变 owner_thread，如果自己是owner thread 增加 state。
NoneFairSync: 必须之前没有等待的线程,其他和fairsync 的 tryAccquire一致。

Lock:
如果try失败了,尝试add node 进 无锁的queue。加进queue之前判断。检测之前的node。如果自己是头node，判断是否能获得锁。
unlock:
尝试更改state,如果state 改成0，修改owner thread为null，并激活后一个node。该node被激活，尝试从queue中获得锁。

ReentraintReadWriteLock:
state,exclusive_thread
WriteLock:
Lock:state 如果为 0 ，cas,如果不为0,看看是不是自己,公平锁还要看看前面有没有排队的（hasProcessors）,
然后 和 exlusive 一样进queue。
unLock: state reduce,如果变为0,那么就notify 后面一个node。
ReadLock:
Lock:如果 WriteState 不为0，看看owner thread 是不是自己，如果是自己也可以继续获取。
否则CAS 增加。如果前面有head是否是write，如果是write还要block，不能和前面的write抢,如果false就返回,addQueue,不是队头就wait。
如果从queue中抢到了锁，会激活后面所有的。
unLock, notify后面的所有的。让他们去争夺。

Condition:
如果是condition.await(),加进condition 的AbsQueue里，设置node的state为Conditional的，并释放持有的state释放锁,然后如果node在queue里就阻塞线程。
condition.signal 将 node 从condition 的queue 里 transfer 到 lock 的 AbsQueue，等待获得锁，继续执行。


CountDownLatch 源码

await
accquiredShared: 先尝试tryAccquire 改成了 state == 0 才能accquire。否则进去queure 执行sharedQueue的逻辑
countDown执行doReleaseShared激活所有的queue里的node














