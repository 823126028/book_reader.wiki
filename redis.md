1.redis热备的目的 主要还是防止数据量过大，重新恢复时间比较长。
2.redis back log 调大防止出现不断重同步问题。（同步dump文件的同时,还在更新这时候操作会记录在back log中）
3.redis setinel 来进行主从切换。
4.redis 主从同步run id(不同机器)和 tranx id(不同的version)(这样就不能增量了)。
5.save 命令不能使用.会阻塞主进程
6.redis 时延处理文档。http://www.cnblogs.com/me115/p/5032177.html
7.redis bgsave流程  ==== 复制页表,cow(有改动 复制页表4K)====dump到内存
8.Redis 服务设置了 appendfsync everysec, 主进程每秒钟便会调用 fsync(), 要求内核将数据”确实”写到存储硬件里. 但由于子进程同时也在写硬盘, 从而导致主进程 fsync()/write() 操作被阻塞, 最终导致 Redis 主进程阻塞了.解决方法便是设置 no-appendfsync-on-rewrite yes, 在子进程处理和写硬盘时, 主进程不调用 fsync() 操作. 注意, 即使进程不调用 fsync(), 系统内核也会根据自己的算法在适当的时机将数据写到硬盘(Linux 默认最长不超过 30 秒).
9.redis 刚开始都是ziplist zipmap等到达到一些配置会转化为list 和 map。(因为ziplist和zipmap时间复杂度比较高),
可以用前几位来代替的key来代替set的全部key来去重。同时可以将map的key用CRC转化为int。
可以用bit 和 setRange来压缩空间