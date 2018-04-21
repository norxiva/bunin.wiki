

### my.cnf

#### innodb_flush_log_at_trx_commit = 2 

能够获得接近MyISAM的读取性能 (相差百倍) 。

#### 

#### innodb_file_per_table=1 

能够保证 ibdata1 文件不会过大。失去控制。尤其是在运行 mysqlcheck -o –all-databases 的时候。

#### 足够大的 innodb_buffer_pool_size

推荐将数据全然保存在 innodb_buffer_pool_size ，即按存储量规划 innodb_buffer_pool_size 的容量。这样你能够全然从内存中读取数据。最大限度降低磁盘操作。

2.1.1 怎样确定 innodb_buffer_pool_size 足够大。数据是从内存读取而不是硬盘？
方法 1

    mysql> SHOW GLOBAL STATUS LIKE 'innodb_buffer_pool_pages_%';

发现 Innodb_buffer_pool_pages_free 为 0，则说明 buffer pool 已经被用光，须要增大 innodb_buffer_pool_size

InnoDB 的其它几个參数：

innodb_additional_mem_pool_size = 1/200 of buffer_pool
innodb_max_dirty_pages_pct 80%

方法 2

或者用iostat -d -x -k 1 命令，查看硬盘的操作。

2.1.2 server上是否有足够内存用来规划
运行 echo 1 > /proc/sys/vm/drop_caches 清除操作系统的文件缓存。能够看到真正的内存使用量。

## Reference

https://www.cnblogs.com/claireyuancy/p/7258314.html

https://www.cnblogs.com/zhouyusheng/p/8038224.html