# mysql_update_cell

面板事件：按主键条件更新单个单元格。参数 `{database?, table, column, value, where:{主键列:值...}}`；表、列、主键列都会在 `information_schema` 校验存在，值走参数绑定，返回 `{status:"ok"}`。
