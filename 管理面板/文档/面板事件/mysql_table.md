# mysql_table

面板事件：读取单张表的结构与分页数据。参数 `{database?, table, page?, pageSize?}`（`pageSize` 上限 500）；结果包含 `columns`（含 `name / type / nullable / extra / pk`）、`primaryKey`、`rows`（二维数组）与 `total`。
