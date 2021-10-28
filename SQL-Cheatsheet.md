## Sqlite 常用清单

## 列表数据库有所有表

```sql
.table
```

### 查看所有表结构

```sql
/* 方法1 */
.schema
/* 方法2 */
select * from sqlite_master where type="table";
```

### 所有指定数据表结构

```sql
/* 方法1 */
.schema <tablename>
/* 方法2 */
select * from sqlite_master where type = 'table' and  name="table_name";
```