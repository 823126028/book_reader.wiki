## Redis

### redis 高可用方案:
----
* redis setinel。
* redis 一致性hash方案。
* redis 热备的目的 主要还是防止数据量过大，重新恢复时间比较长。
* redis back log 调大防止出现不断重同步问题。（同步dump文件的同时,还在更新这时候操作会记录在back log中）
* redis 主从同步是根据run id(不同机器)和 tranx id(不同的version)，这样当主机换的时候，所有从机都要重新同步。

### redis connection 的计算。
connection_num = QPS * 访问redis的次数 * redis平均访问时间 / 1s.

```
   1000(qps) * 5 (单次接口调用redis访问次数) * 20ms(redis平均访问时间) = 100 (连接数设置为100)
```
 
redis connection 不够的时候，线程池可能会报，can't get resource

### redis 结构:
* sds:动态String，（可用大小，编码类型，byte[] 数组）。
* hashmap rehash的时候，是每次移动一个槽位，读先读其中一个，写两边都写。
* expire 是记录在另一个结构的kv map。惰性删除 + 随机删除。
* zipmap, ziplist 在大小不大的情况下使用（时间复杂度换空间复杂度）。
* 在一些情况下可以用crc key 来做bloom filter,同样可以用bit 和 setRange来节省空间。
* zset是二分插排的列表。当zset的被remove空的时候这个key 也不存在了。 如果zset add的时候判断是否为空，否则会使得expire的数据只剩下刚添加进去的数据


### redis 主线程流程
* redis 单线程。
* 基本代码流程:

  ```
    do_net_work();
    do_timer() 做一些定时任务，删除某些过期值。
    back_save()复制主线程页表，更改写入

  ```

### redis 奇淫巧计:
----
* 在网络拥塞情况比较大的时候，可以通过redis pipeline来减少redis 网络延迟的影响。
* redis watch 用来作为redis transactions。
* redis AOF 在磁盘写满的情况下就不能提供写服务了。

### redis 阻塞操作
* 单台redis的性能瓶颈大多是网卡，可以看下ping的时延，来判断网卡是否打满。单个key值的时候及时是一致性hash也没有办法解决，因为单个key都打在了同一台机器，这个时候可以考虑，同时写入多个key。
* save 命令不能使用.会阻塞主进程
* redis 时延处理文档。http://www.cnblogs.com/me115/p/5032177.html
* redis bgsave流程  ==== 复制页表,cow(有改动 复制页表4K)====dump到内存
* Redis 服务设置了 appendfsync everysec, 主进程每秒钟便会调用 fsync(), 要求内核将数据”确实”写到存储硬件里. 但由于子进程同时也在写硬盘, 从而导致主进程 fsync()/write() 操作被阻塞, 最终导致 Redis 主进程阻塞了.解决方法便是设置 no-appendfsync-on-rewrite yes, 在子进程处理和写硬盘时, 主进程不调用 fsync() 操作. 注意, 即使进程不调用 fsync(), 系统内核也会根据自己的算法在适当的时机将数据写到硬盘(Linux 默认最长不超过 30 秒).
* 在某些低版本的redis上，数据是lazy_free的 exists 操作会清除数据，这时候会导致一定延时。

### redis 结构应用:
* zset 正向拉取，反向拉取，分数获取。
* 存储数据的时候在value 的head留好一定位数的头，可以动态调整value的解析方式,序列化方式可以考虑fst。

# nginx

## 主要功能:
1. proxy: 反向代理
2. backend:负载均衡。
3. rewrite 地址重写，内部重定向。
4. 结合lua 进行一些限流操作(openresty)。 content_by_lua, init_by_lua等
5. 带有白名单和黑名单限流等功能内部。

## server_name 
可以根据域名对 server 进行匹配（多域名转发） ,server_name 可以正则匹配。

## location 规则：
location 则是根据uri 进行转发
1. = 完全等于
2. ~ 可以正则




