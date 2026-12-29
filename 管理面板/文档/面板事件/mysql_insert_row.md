# mysql_insert_row

面板事件：插入一行。参数 `{database?, table, values:{列名:值...}}`，只写入传入的列，值走参数绑定，返回 `{status:"ok"}`。
