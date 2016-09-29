1.mysql 主从复制 可以复制单表数据



Mysql 事务:
A:原子性, C:一致性，I:隔离性  D:持久性

事务的隔离级别: read uncommit 导致脏读
read commit  不可重复读的问题
read repeatable 有幻读的问题

查看行级锁争用
show status like '%innodb row lock%';
wait avg
设置 innodb monitor 看锁竞争
show innodb status 看锁的问题(死锁信息)

对比慢查询数量show slow queries,uptime 开启时间

建索引的另一个好处，innodb 的行锁必须加在索引上,如果不加索引会锁表


  