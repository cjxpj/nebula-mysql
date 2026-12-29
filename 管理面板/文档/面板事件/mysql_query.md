# mysql_query

面板事件：对当前连接执行任意 SQL。参数 `{database?, sql}`；查询语句返回 `{status:"ok", kind:"rows", columns, rows}`，写语句返回 `{status:"ok", kind:"exec", affected, lastInsertId}`。
