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

* STRICT_TRANS_TABLES

```
"STRICT_TRANS_TABLES" 的作用如下：

非空字段要求：当插入新行或更新现有行时，如果存在非空字段没有提供值或提供了空值（NULL），MySQL 将抛出错误。这确保了表中的非空字段始终具有有效值。

严格模式转换：当插入或更新字符串类型的列时，如果提供的值无法正确转换为列的数据类型，例如将字符串插入整数列中，MySQL 将抛出错误。这有助于避免数据类型不匹配的问题。

自动截断警告：当插入或更新字符串类型的列时，如果提供的值超过列定义的长度，MySQL 将截断字符串并发出警告。这可以避免数据被截断而导致意外的数据损失。

总之，"STRICT_TRANS_TABLES" 提供了更严格的数据验证和处理，以确保数据的完整性和一致性。然而，它可能会导致某些旧的应用程序或代码无法正常工作，因为它对数据的要求更加严格。因此，在启用或禁用这个选项时，应谨慎考虑并测试它对应用程序的影响。
```