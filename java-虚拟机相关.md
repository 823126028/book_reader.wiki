## 虚拟机载入类的过程:
虚拟机载入包括 加载，准备，链接，初始化 几步操作，初始化会先初始化父类静态数据，在初始化中是线程安全的。

## int 和 Long型发生过的错误
* == 号不会自动装箱
* int 型是不能与Long型互相等于的,例如集合
```
Map<Long,A> map = new HashMap<Long,A>
map.put(1,new A());
map.get(1) 是为null的
```

## java 内存模型
* 同一个线程内先行先发生。
* java 虚拟机原语:load read(载入), store,write(保存), use, assing
  1. load 和 read 严格先后顺序
  2. store 和 write 严格先后顺序
  3. syncronized lock 会清空工作内存所有数据从主内存中获取, unlock 所有工作内存数据刷到主内存。
  4. volatile 语义，可见性和内存屏障严格防止指令重排序。(规则 use 前一个命令必须是read(数据从内存中获取最新的)  assgin之后必须是write 赋值之后必须同步回主内存， 数据A 的 load，read 必须先于 数据B 的load,read . 数据A 的store,write 先于数据B 的store,write)

## 锁
锁的影响: 锁计数器，挂起，唤醒比较耗时，所以之后有了智能自旋锁，自旋锁在多CPU的情况下有优势，但是如果占有时间很长，自旋锁会一直占着CPU.
- 轻量级锁，point 信息CAS 不挂起，
- 重量级，直接挂起。
- 偏向锁 thread_id 记录 在只有一个线程访问的时候，记录线程ID，如果一样进入。在生涯没有发生过竞争的情况下，是很有优势的
- 轻量级锁会膨胀成重量级锁

## jni
malloc jni 出来的内存都不归虚拟机管