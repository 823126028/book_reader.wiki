1.空间分配担保
每次survivor和eden 有一批太大，放不下suivivor，会使得old区进行担保，这个时候根据之前的一些数据，进行判断空间够不够，如果不够就进行full gc 腾出空间
2.虚拟机载入包括 加载，准备，链接，初始化 几步操作，初始化会先初始化父类静态数据，在初始化中是线程安全的。

3. == 号不会自动装箱

load read use assign store write
load 和 read 严格先后顺序
store 和 write 严格先后顺序

内存模型:
4.volatile 语义，可见性和内存屏障严格防止指令重排序。(规则 use 前一个命令必须是read(数据从内存中获取最新的)  assign之后必须是write
赋值之后必须同步回主内存， 数据A 的 load，read 必须先于 数据B 的load,read . 数据A 的store,write 先于数据B 的store,write)
do_some_thing;
set a = true
syncronized lock 会清空工作内存所有数据从主内存中获取, unlock 所有工作内存数据刷到主内存。

while !a:
  wait:
