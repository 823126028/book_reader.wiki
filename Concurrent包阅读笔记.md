###ReentraintLock
------
- state(内部参数): 用于表示锁是否被线程占用 state = 0 表示没有线程占用该锁。

- sync 虚方法:尝试获得锁,sync方法又分为公平锁和非公平锁,他们内部的尝试抢夺锁的方式不一样。
	1. Fair Sync:
	
 		tryAcquire:  state 为 0 的时候尝试获取，cas 获取了之后改变state,改变 owner_thread，
	如果自己是owner thread 增加 state。 
 
	2.	NoneFairSync: 必须之前没有等待的线程,才可以争抢锁。其他和fairsync 的 tryAccquire一致。

- Lock: 如果tryAccquire失败了,尝试add node 进 abs Queue。加进queue之前判断。检测之前的node。如果自己是头node，判断是否能获得锁。
- unlock:尝试更改state,如果state 改成0，修改owner thread为null，并激活后一个node。该node被激活，尝试从queue中获得锁。

-----

###ConcurrentHashMap
可以看出entry的结构除了 value 都是final的，意味着所有的插入都是在队列头。所有删除之前都必须remove。保证了for each 遍历和read的大部分操作是不用加锁的(hashMap 普通的read 也需要加锁)。

```

 	static final class HashEntry<K,V> {  

   		final K key;  

  		final int hash;  
  
  		volatile V value;  
  
 		final HashEntry<K,V> next;  
   
	}  
```

- count volatile 判断是否有element。
- Segment分段，用锁分段来减少锁的并发问题。
- put 所有操作都是加锁的,add 加在队头，next为final。
- read 这样读可以是无锁的，因为这样只会影响头部。遍历和读的时候最多的是本次不一致。
- remove 的时候做的是一个copy on write.


###CopyOnWriteList

当改变的时候先复制整个list

---

###PriorityLinkedBlockingQueue 
加了锁的堆排序列表

---
###ConcurrentSkipListMap
并发的跳表

###ArrayBlockingQueue
---
线程安全的有界数组。

- 基本数据结构： 数组模式的循环队列
- takeIndex,putIndex。当插入的时候,putIndex + 1,获取的时候,takeIndex +1。判断count来判断是空，还是满。所有操作外部都是加锁的。

###LinkedBlockingQueue
---
线程安全的链表：

- 基本结构 count:AtomicInteger , head 头结点, last 尾节点。 
- Lock:putLock 头结点锁，takeLock尾节点锁。 
- condition:putCondtion,takeCondtion(判断是否能放入或者取出，用于阻塞)
- 遍历是在锁的内部。fullLock

###CycleBarrier
---
命令发布器 可循环使用。

###CountDownLatch 
---
基本原理还是 ABS QUEUE，tryAccquire是否能获取节点。

- CountDownLatch的数目为state，只有state=0，才能获得共享锁，并激活其他的node
- acquiredShared: 先尝试tryAccquire，state-1, 如果 state == 0 才能accquire。否则进去queure 执行sharedQueue的逻辑， countDown执行doReleaseShared激活所有的queue里的node。

###Condition
---
- 所有condition.await(),condition.signal 必须在lock中。
- condition.await(). 把加进condition 的AbsQueue里，设置node的state为Conditional的，并释放持有的state释放锁,然后如果node在queue里就阻塞当前线程。
- condition.signal 将 node 从condition 的queue 里 transfer 到 lock 的 AbsQueue，等待获得锁，继续执行,当前线程释放锁。

###ReadWriteLock
---
- state 的前N位和后N位 表示 互斥锁，共享锁。


####WriteLock: 
---

- Lock:state 如果为0, cas,如果不为0,看看是不是自己,公平锁还要看看前面有没有排队的（hasProcessors）, 然后 和 exlusive 一样进queue。 
- unLock: state reduce,如果变为0,那么就notify 后面一个node。 

### ReadLock:
 
----
- lock:如果 writeState 不为0，看看owner thread 是不是自己，如果是自己也可以继续获取。 否则CAS 增加。如果前面有head是否是write node，如果是write node还要block，不能和前面的write node抢,如果false就返回。没有抢到就进入addQueue,不是队头就wait。 如果从queue中抢到了锁，会激活后面所有的。 

- unLock, notify后面的所有的。让他们去争夺。