* 查詢目前 sql mode 設定
```
select @GLOBAL.sql_mode
```

* 設定範例
```
sql-mode="STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION"
```
```
sql-mode="NO_ENGINE_SUBSTITUTION"
```
https://www.azureunali.com/dbmysql-sql-mode%E7%9A%84%E8%A8%AD%E5%AE%9A/

http://xstarcd.github.io/wiki/MySQL/MySQL-sql-mode.html

* STRICT_TRANS_TABLES  (嚴格模式)
```
使用嚴格模式。 

注意 STRICT_TRANS_TABLES 不是幾種策略的組合，單獨指 INSERT、UPDATE出現少值或無效值該如何處理:

前面提到的把 ‘’ 傳給int，嚴格模式下非法，

若啟用非嚴格模式則變成0，產生一個 warning Out Of Range，變成插入最大邊界值

A value is missing when a new row to be inserted does not contain a value for a non-NULL column 
that has no explicit DEFAULT clause in its definition

```

* NO_ZERO_IN_DATE
```
在严格模式下，不允许日期和月份为零
```
* NO_ZERO_DATE
```
设置该值，mysql数据库不允许插入零日期，插入零日期会抛出错误而不是警告。
```

* ERROR_FOR_DIVISION_BY_ZERO
```
在 INSERT 或 UPDATE 过程中，如果数据被零除，则产生错误而非警告。如 果未给出该模式，那么数据被零除时 MySQL 返回 NULL
```

* NO_ENGINE_SUBSTITUTION
```
如果需要的存储引擎被禁用或未编译，那么抛出错误。不设置此值时，用默认的存储引擎替代，并抛出一个异常
```