### ArrayList:
- arrayList 内部是一个数组 T []element_data，达到capacity翻3倍。
- add,remove 操作本质上都是 system.copy,
- 在头部remove 的消耗性能要远大于中间，或者尾部remove,因为system copy move的大小不同。
-- size记录在结构中
-- 靠modify的版本号来判断是否进行了并发，如果在其他线程中增加了修改次数会抛出异常
-- 内部的迭代器 iterator 靠index来进行移动。

### LinkedList:
LinkedList 内部是是一个保存 head,last 的带next指针的node列表
,内部迭代器包括index和nextNode, returnNode;

### HashTable:
内部是以hashMap 为组件的,内部全是syncronized线程安全的

### HashMap
- 不能支持并发，无论是put 还是 get都需要加锁。因为get的时候要遍历拉链，所以有可能出现死锁。
- 基本结构是一个数组Array[]，内部是一个链表拉链。
- thredhole 满了，会resize.
- Entry 的迭代器 node遍历 从数组0位置开始对拉链遍历

### Collections . sort 
自java 7 后改称 timsort
开始是判断大小如果小于那么直接使用binary_insert.
然后从队列里去，必须是严格顺序的否则，就出来，形成若干个run
如果后面的加起来没有前面的大，或者没有前面的大，继续合并，知道结束为止


