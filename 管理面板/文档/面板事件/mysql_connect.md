# mysql_connect

面板事件：创建并保存 MySQL 实时连接。参数 `{address, user, password, database?, tls?, ca?}`；`tls` 缺省 `verify-full`。返回 `{status:"ok", connected, database, version, address}`，连接失败返回 `{status:"error", error}`。
