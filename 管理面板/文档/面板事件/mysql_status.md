# mysql_status

面板事件：读取当前 MySQL 实时连接状态，返回 `{connected, ping, address, database, version}`。未连接时 `connected` 为 `false`。
