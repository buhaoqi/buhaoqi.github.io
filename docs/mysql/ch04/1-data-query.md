---
title: 数据查询
description: 介绍 SELECT 语句的完整用法，包括基本查询、条件查询、排序、分组聚合、多表连接、子查询与 UNION 合并查询。
keywords: [MySQL, SELECT, WHERE, ORDER BY, GROUP BY, HAVING, INNER JOIN, LEFT JOIN, 子查询, UNION, 聚合函数, 对口升学]
sidebar_label: 4.1 数据查询
sidebar_position: 1
slug: /mysql/ch04/1-data-query
tags: [MySQL, 第四章, DML, 对口升学]
---

数据查询是从数据表中按照指定条件筛选数据的过程。

SELECT语句是SQL中的查询语句。用于查询数据表中的数据。

## 知识点

### 4.1.1 基本查询

**SELECT 语句基本结构**：

这是一个完整的 SELECT 语句，包括七个子句

```sql
SELECT [DISTINCT] 字段列表 | 表达式 | *   --①SELECT子句
[FROM 表名]                             --②FROM子句
[WHERE 条件]                            --③WHERE子句
[GROUP BY 分组列 [ASC|DESC]]            --④GROUP BY子句
[HAVING 分组条件]                       --H⑤AVING子句
[ORDER BY 排序列 [ASC|DESC]]            --⑥ORDER BY子句
[LIMIT [偏移量,] 行数];                  --⑦LIMIT子句

```

示例

```sql
SELECT * FROM students;                       -- 查询所有字段
SELECT sno, sname FROM students;              -- 查询指定字段
SELECT sname, sage * 2 AS double_age FROM students;  -- 查询表达式
SELECT sname AS 姓名, sage 年龄 FROM students;        -- 设置别名（AS 可省略）
SELECT DISTINCT ssex FROM students;           -- 消除重复行
```

**注意：SELECT 语句执行顺序**： 虽然我们写 SQL 是从上往下写的，但 MySQL 执行时有一定的逻辑顺序，简化版如下：

1. FROM → 先确定数据来源的表
2. WHERE → 对数据进行筛选
3. GROUP BY → 分组
4. HAVING → 对分组后结果筛选
5. SELECT → 选择要展示的字段 / 计算
6. ORDER BY → 排序
7. LIMIT → 限制返回条数

所以，写 SQL 时虽然顺序是 SELECT ... FROM ... WHERE ...，但理解执行逻辑有助于写出高效查询。




### 4.1.2 条件查询：`WHERE`

**常用运算符**：

| 类别 | 运算符 |
| --- | --- |
| 比较运算 | `=`、`!=` / `<>`、`>`、`<`、`>=`、`<=` |
| 逻辑运算 | `AND`（&&）、`OR`（\|\|）、`NOT`（!） |
| 范围查询 | `BETWEEN ... AND ...`、`NOT BETWEEN ... AND ...` |
| 集合查询 | `IN (值列表)`、`NOT IN (...)` |
| 模糊查询 | `LIKE`、`NOT LIKE`，配合通配符 `%`（任意多个字符）和 `_`（一个字符） |
| 空值查询 | `IS NULL`、`IS NOT NULL` |

```sql
SELECT * FROM students WHERE sage > 18 AND ssex = '女';
SELECT * FROM students WHERE sage BETWEEN 18 AND 22;
SELECT * FROM students WHERE sno IN ('001', '003', '005');
SELECT * FROM students WHERE sname LIKE '张%';     -- 姓张的学生
SELECT * FROM students WHERE sname LIKE '_三%';    -- 第二个字是"三"
SELECT * FROM students WHERE sage IS NULL;         -- 不能用 = NULL
```

> ⚠️ 判断空值必须用 `IS NULL` / `IS NOT NULL`，`= NULL` 永远不成立。

### 4.1.3 排序查询：`ORDER BY`

```sql
SELECT * FROM students ORDER BY sage ASC;              -- 升序（默认）
SELECT * FROM students ORDER BY sage DESC;             -- 降序
SELECT * FROM students ORDER BY ssex ASC, sage DESC;   -- 多字段排序
```

- `ASC` 升序（默认），`DESC` 降序；
- 多字段排序时，先按第一个字段排，相同再按第二个字段排；
- `ORDER BY` 必须位于 `WHERE` 之后、`LIMIT` 之前。

### 4.1.4 分组与聚合查询

**聚合函数**：

| 函数 | 作用 |
| --- | --- |
| `COUNT()` | 统计记录数（`COUNT(*)` 统计所有行，`COUNT(字段)` 忽略 NULL） |
| `SUM()` | 求和 |
| `AVG()` | 求平均值 |
| `MAX()` | 求最大值 |
| `MIN()` | 求最小值 |

```sql
SELECT COUNT(*) FROM students;                        -- 总人数
SELECT AVG(sage) FROM students;                       -- 平均年龄
SELECT ssex, COUNT(*) AS 人数 FROM students GROUP BY ssex;            -- 分组统计
SELECT ssex, COUNT(*) FROM students GROUP BY ssex HAVING COUNT(*) > 2; -- 分组后筛选
SELECT ssex, cno, COUNT(*) FROM students GROUP BY ssex, cno;          -- 多字段分组
```

> `WHERE` 在分组**前**过滤记录，`HAVING` 在分组**后**过滤分组结果；`HAVING` 可使用聚合函数，`WHERE` 不能。

### 4.1.5 多表连接查询

```sql
-- 内连接：只返回两表匹配的记录
SELECT s.sname, c.cname
FROM students s INNER JOIN courses c ON s.cno = c.cno;

-- 左外连接：返回左表全部记录 + 右表匹配记录（不匹配填 NULL）
SELECT s.sname, c.cname
FROM students s LEFT JOIN courses c ON s.cno = c.cno;

-- 右外连接：返回右表全部记录 + 左表匹配记录
SELECT s.sname, c.cname
FROM students s RIGHT JOIN courses c ON s.cno = c.cno;
```

- `ON` 指定连接条件；
- `INNER JOIN` 可简写为 `JOIN`；
- 连接条件写在 `ON` 后用 `ON`，写在 `WHERE` 中用逗号分隔表（旧式写法）。


多表连接查询，本质是**把多张表按某种条件“拼”成一张结果集**。理解的关键是抓住两件事：

1. **连接条件**：用什么字段把两张表关联起来，通常是 `ON a.id = b.a_id`。
2. **保留哪些行**：`INNER JOIN`、`LEFT JOIN`、`RIGHT JOIN` 的区别就在于“匹配不上的行要不要保留”。

下面用两张简单的表举例。

---

**学生表 `students`**

| id | name | class_id |
|---|---|---|
| 1 | 张三 | 101 |
| 2 | 李四 | 102 |
| 3 | 王五 | NULL |
| 4 | 赵六 | 103 |

**班级表 `classes`**

| id | class_name |
|---|---|
| 101 | 一班 |
| 102 | 二班 |
| 104 | 四班 |

注意：

- 学生“王五”的 `class_id` 是 `NULL`，没有班级；
- 学生“赵六”的 `class_id = 103`，但班级表里没有 103；
- 班级表里“104 四班”没有学生。

---

 1. INNER JOIN：只保留两边都匹配上的行

```sql
SELECT s.id, s.name, c.class_name
FROM students s
INNER JOIN classes c ON s.class_id = c.id;
```

结果：

| id | name | class_name |
|---|---|---|
| 1 | 张三 | 一班 |
| 2 | 李四 | 二班 |

理解：

- 只有 `students.class_id = classes.id` 能对上的行才出现；
- 王五 `class_id` 为 `NULL`，匹配不上，丢掉；
- 赵六 `class_id = 103`，班级表没有 103，丢掉；
- 四班没有学生，也丢掉。

一句话：**INNER JOIN 取交集。**

---

2. LEFT JOIN：保留左表全部行，右表匹配不上补 NULL

```sql
SELECT s.id, s.name, c.class_name
FROM students s
LEFT JOIN classes c ON s.class_id = c.id;
```

结果：

| id | name | class_name |
|---|---|---|
| 1 | 张三 | 一班 |
| 2 | 李四 | 二班 |
| 3 | 王五 | NULL |
| 4 | 赵六 | NULL |

理解：

- 左表 `students` 的 4 行全部保留；
- 张三、李四能匹配到班级；
- 王五 `class_id` 为 `NULL`，匹配不上，右表字段补 `NULL`；
- 赵六 `class_id = 103`，班级表没有，右表字段补 `NULL`；
- 右表“四班”没有学生，不会出现，因为左表没有对应行。

一句话：**LEFT JOIN 以左表为准，左表行一个不少。**

---

3. RIGHT JOIN：保留右表全部行，左表匹配不上补 NULL

```sql
SELECT s.id, s.name, c.class_name
FROM students s
RIGHT JOIN classes c ON s.class_id = c.id;
```

结果：

| id | name | class_name |
|---|---|---|
| 1 | 张三 | 一班 |
| 2 | 李四 | 二班 |
| NULL | NULL | 四班 |

理解：

- 右表 `classes` 的 3 行全部保留；
- 一班、二班能匹配到学生；
- 四班没有学生，左表字段补 `NULL`；
- 王五、赵六因为不是右表行，不会出现。

一句话：**RIGHT JOIN 以右表为准，右表行一个不少。**

---

4. 对比记忆

| 连接类型 | 保留哪边 | 匹配不上怎么办 |
|---|---|---|
| `INNER JOIN` | 两边都匹配的行 | 不保留 |
| `LEFT JOIN` | 左表全部行 | 右表字段补 `NULL` |
| `RIGHT JOIN` | 右表全部行 | 左表字段补 `NULL` |

可以画成集合关系：

```text
INNER JOIN：A ∩ B
LEFT JOIN ：A 全部 + A∩B 对应的 B
RIGHT JOIN：B 全部 + A∩B 对应的 A
```

---

5. 一个常见坑：LEFT JOIN 后加 WHERE 条件

```sql
SELECT s.name, c.class_name
FROM students s
LEFT JOIN classes c ON s.class_id = c.id
WHERE c.class_name = '一班';
```

这个查询看起来像 `LEFT JOIN`，但 `WHERE c.class_name = '一班'` 会过滤掉右表为 `NULL` 的行，结果只剩张三，效果接近 `INNER JOIN`。

如果本意是“保留所有学生，只显示一班信息”，应该把条件放到 `ON` 里：

```sql
SELECT s.name, c.class_name
FROM students s
LEFT JOIN classes c
  ON s.class_id = c.id
 AND c.class_name = '一班';
```

这样所有学生都会保留，匹配不上一班的显示 `NULL`。

---

6. 多表连接示例

三张表：学生、班级、学校。

```sql
SELECT s.name, c.class_name, sch.school_name
FROM students s
INNER JOIN classes c ON s.class_id = c.id
INNER JOIN schools sch ON c.school_id = sch.id;
```

理解方式：先 `students` 和 `classes` 连接，再把结果和 `schools` 连接。每个 `JOIN` 都是一次“按条件拼表”，可以链式继续写。

---

总结

- `INNER JOIN`：只要匹配上的，取交集。
- `LEFT JOIN`：左表全保留，右表匹配不上补 `NULL`。
- `RIGHT JOIN`：右表全保留，左表匹配不上补 `NULL`。
- 连接条件写在 `ON`，过滤条件写在 `WHERE`；在 `LEFT JOIN` 中要特别注意 `WHERE` 对右表字段的过滤会改变“保留左表全部行”的效果。
- 多表连接就是多个 `JOIN` 依次拼接，理解好每一次连接保留哪边，就不会乱。

### 4.1.6 子查询

子查询是嵌套在另一个 SQL 语句中的 `SELECT` 语句，又称嵌套查询。

```sql
-- 单行子查询（返回一条记录）
SELECT * FROM students
WHERE sage > (SELECT AVG(sage) FROM students);

-- 多行子查询（返回多条记录，配合 IN / ANY / ALL）
SELECT * FROM students
WHERE cno IN (SELECT cno FROM courses WHERE cname = '计算机');

-- FROM 子句中的子查询（派生表，必须有别名）
SELECT t.ssex, t.avg_age
FROM (SELECT ssex, AVG(sage) AS avg_age FROM students GROUP BY ssex) AS t;
```

- 单行子查询用比较运算符（`=`、`>` 等）；
- 多行子查询用 `IN`、`ANY`、`ALL`；
- 子查询的执行顺序：先内层后外层。

### 4.1.7 合并查询结果：`UNION`

```sql
SELECT sname FROM students WHERE ssex = '男'
UNION
SELECT sname FROM teachers WHERE ssex = '男';

SELECT sname FROM students
UNION ALL
SELECT sname FROM teachers;
```

- `UNION`：合并结果并**自动去重**；
- `UNION ALL`：合并结果**保留重复行**，效率更高；
- 合并规则：两个查询的**列数必须相同**，对应列的数据类型应兼容；最终列名取第一个查询的列名；
- `ORDER BY` / `LIMIT` 只能出现在最后一条查询语句中。

## 考点提示

- 高频考点：`SELECT` 完整语法顺序、`WHERE` 与 `HAVING` 的区别、`GROUP BY` 与聚合函数配合。
- 易错点：`LIKE` 中 `%`（多个字符）与 `_`（一个字符）的区别；空值判断用 `IS NULL`。
- 左连接保留左表全部记录，右连接保留右表全部记录——常以选择题形式考查。
- `UNION` 去重，`UNION ALL` 不去重。
