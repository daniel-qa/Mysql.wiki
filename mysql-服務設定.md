
* 重啟


## Buffer Pool 
> 就是缓存池的意思。

* 設定 innodb_buffer_pool_size [#](https://www.jinnsblog.com/2021/12/how-to-set-innodb-buffer-pool-size.html)

### 查詢「InnoDB Buffer Pool Size」的大小

```
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

/1024/1024」，即會以MB為單位呈現，如果想用GB呈現的話，則是「/1024/1024/1024」

SELECT @@innodb_buffer_pool_size/1024/1024;
```


###　設定 innodb_buffer_pool_size


情境一：資料庫是直接安裝
若資料庫是[直接安裝](https://www.jinnsblog.com/2017/08/mysql-mariadb-sample.html)的狀況，可以透過修改組態檔「my.cnf」的方式來設定，該檔位於「/etc/mysql」目錄下，請參考下方步驟進行：

```
# 1. 至「/etc/mysql」目錄中，編輯「my.cnf」
vi /etc/mysql/my.cnf

# 2. 加入以下參數，此範例是將size設定2G
[mysqld]
innodb_buffer_pool_size = 2G (或者 innodb_buffer_pool_size = 2048*1024*1024)

```

情境二：資料庫透過Docker安裝
``
# 將值設成600MB
command: --innodb-buffer-pool-size=600M
```

### 動態設定參數

在MySQL 5.7.5版本之後，可以直接動態的設定參數，MariaDB也適用
「值」的部分不能直接用G、M等字來設定GB或MB，而必需用數字來呈現，
重啟後，設定會消失

```
SET GLOBAL innodb_buffer_pool_size=2048*1024*1024;

```


### Buffer Pool 說明
https://bbs.huaweicloud.com/blogs/339148

* 为什么要有 Buffer Pool？
虽然说 MySQL 的数据是存储在磁盘里的，但是也不能每次都从磁盘里面读取数据，这样性能是极差的。

要想提升查询性能，加个缓存就行了嘛。所以，当数据从磁盘中取出后，缓存内存中，下次查询同样的数据的时候，直接从内存中读取。

为此，Innodb 存储引擎设计了一个缓冲池（Buffer Pool），来提高数据库的读写性能。

**默认配置下 Buffer Pool 只有 128MB 。**

可以通过调整 innodb_buffer_pool_size 参数来设置 Buffer Pool 的大小，**一般建议设置成可用物理内存的 60%~80%。**

* Buffer Pool 缓存什么？

InnoDB 会把存储的数据划分为若干个「页」，**以页作为磁盘和内存交互的基本单位，一个页的默认大小为 16KB**。因此，Buffer Pool 同样需要按「页」来划分。

在 MySQL 启动的时候，InnoDB 会为 Buffer Pool 申请一片连续的内存空间，然后按照默认的16KB的大小划分出一个个的页， Buffer Pool 中的页就叫做缓存页。此时这些缓存页都是空闲的，之后随着程序的运行，才会有磁盘上的页被缓存到 Buffer Pool 中。
