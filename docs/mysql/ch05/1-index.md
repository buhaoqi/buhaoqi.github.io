---
title: 索引
description: 介绍索引的基本概念、分类（普通/唯一/主键/全文索引、单列/组合索引、聚簇/非聚簇索引），以及索引的创建与删除方法。
keywords: [MySQL, 索引, 普通索引, 唯一索引, 主键索引, 全文索引, 组合索引, 聚簇索引, CREATE INDEX, DROP INDEX, 对口升学]
sidebar_label: 5.1 索引
sidebar_position: 1
slug: /mysql/ch05/1-index
tags: [MySQL, 第五章, 数据库对象管理, 对口升学]
---

## 知识点

### 5.1.1 索引的基本概念

**索引**是帮助 MySQL 高效获取数据的**数据结构**，类似于书本的目录。

- **作用**：加快数据查询速度、加速表连接、减少排序和分组的时间、保证数据唯一性；
- **原理**：通过额外的有序数据结构（B+Tree、Hash 等）建立键值与记录位置的映射，避免全表扫描；
- **优点**：显著提高查询效率；
- **缺点**：占用额外存储空间；降低插入、修改、删除的速度（需同步维护索引）。

> 索引不是越多越好，应根据查询需求在经常用于**查询条件（WHERE）、连接（ON）、排序（ORDER BY）**的字段上建立。

### 5.1.2 索引的分类

#### （1）按功能分类

| 类型 | 说明 |
| --- | --- |
| **普通索引** | 最基本的索引，无唯一性限制，允许重复和 NULL |
| **唯一索引** | 索引列的值必须唯一，但允许 NULL；创建 UNIQUE 约束时自动建立 |
| **主键索引** | 特殊的唯一索引，不允许 NULL；创建 PRIMARY KEY 时自动建立，一个表只有一个 |
| **全文索引** | 用于大文本字段的全文搜索（`FULLTEXT`），主要配合 `MATCH ... AGAINST` 使用 |

#### （2）按字段数量分类

- **单列索引**：只基于一个字段建立；
- **组合索引（复合索引）**：基于多个字段建立，查询时遵循**最左前缀原则**。

#### （3）按存储组织方式分类

| 类型 | 说明 |
| --- | --- |
| **聚簇索引（Clustered Index）** | 索引与数据存储在同一棵 B+Tree 中，叶子节点存放完整行数据；InnoDB 以主键为聚簇索引，一个表只能有一个 |
| **非聚簇索引（辅助索引 / Secondary Index）** | 索引结构与数据分开存储，叶子节点存放的是指向数据行的指针（主键值）；一个表可有多个 |

### 5.1.3 索引的创建

```sql
-- （1）创建表时创建索引
CREATE TABLE students (
    sno CHAR(10) PRIMARY KEY,             -- 主键索引
    sname VARCHAR(20),
    sphone CHAR(11),
    INDEX idx_sname (sname),              -- 普通索引
    UNIQUE INDEX uk_phone (sphone),       -- 唯一索引
    INDEX idx_name_phone (sname, sphone)  -- 组合索引
);

-- （2）CREATE INDEX（不能创建主键索引）
CREATE INDEX idx_sname ON students(sname);

-- （3）CREATE UNIQUE INDEX
CREATE UNIQUE INDEX uk_phone ON students(sphone);

-- （4）ALTER TABLE ... ADD INDEX
ALTER TABLE students ADD INDEX idx_sname (sname);

-- （5）ALTER TABLE ... ADD UNIQUE INDEX
ALTER TABLE students ADD UNIQUE INDEX uk_phone (sphone);

-- （6）创建全文索引
CREATE FULLTEXT INDEX ft_intro ON students(intro);
-- 或 ALTER TABLE students ADD FULLTEXT INDEX ft_intro (intro);
```

**查看索引**：

```sql
SHOW INDEX FROM students;
SHOW INDEXES FROM students;
```

### 5.1.4 索引的删除

```sql
-- 方式一：DROP INDEX
DROP INDEX idx_sname ON students;

-- 方式二：ALTER TABLE ... DROP INDEX
ALTER TABLE students DROP INDEX idx_sname;

-- 删除主键索引（特殊）
ALTER TABLE students DROP PRIMARY KEY;
```

> 注意：`DROP INDEX 索引名 ON 表名` 必须指定表名；删除唯一索引和删除唯一约束在 MySQL 中都是 `DROP INDEX`。

## 考点提示

- 高频考点：索引的优缺点、索引分类、`CREATE INDEX` / `DROP INDEX` 语法。
- 易错点：聚簇索引一个表**只能有一个**（InnoDB 为主键），非聚簇索引可以有多个；`CREATE INDEX` 不能创建主键索引。
- 组合索引遵循"最左前缀原则"，常以简答题形式考查。


# **MySQL 索引常用语法总结**

MySQL 索引（Index）是帮助数据库快速查找数据的一种数据结构，可以提高数据查询效率。

下面按照**创建索引、查看索引、删除索引、修改索引、索引类型**几个方面整理常用 SQL 语法，适合作为数据库考试复习资料。

## **一、创建索引**

MySQL 常用索引创建方式有以下几种。

### **1. 创建普通索引（INDEX）**

```
CREATE INDEX 索引名称
ON 表名 (字段名);
```

示例：

```
CREATE INDEX idx_name
ON students (name);
```

作用：在 students 表的 name 字段上创建普通索引。

### **2. 创建唯一索引（UNIQUE）**

```
CREATE UNIQUE INDEX 索引名称
ON 表名 (字段名);
```

示例：

```
CREATE UNIQUE INDEX idx_email
ON students (email);
```

作用：创建唯一索引，要求索引列的值不能重复（允许存在 NULL，具体受字段定义及唯一约束规则影响）。

### **3. 创建主键索引（PRIMARY KEY）**

```
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);
```

### 4. 在已有表上添加主键：

```
ALTER TABLE students
ADD PRIMARY KEY (id);
```

注意：主键本身就是一种特殊的唯一索引，主键字段不允许 NULL。

### **5. 创建复合索引**

```
CREATE INDEX 索引名称
ON 表名 (字段1, 字段2);
```

示例：

```
CREATE INDEX idx_name_age
ON students (name, age);
```

作用：在 name 和 age 两个字段上创建组合索引。

### **6. 创建全文索引（FULLTEXT）**

```
CREATE FULLTEXT INDEX 索引名称
ON 表名 (字段);
```

示例：

```
CREATE FULLTEXT INDEX idx_content
ON articles (content);
```

作用：用于文本内容的全文检索。

### **7. 创建空间索引（SPATIAL）**

```
CREATE SPATIAL INDEX 索引名称
ON 表名 (location);
```

作用：用于空间数据类型的空间查询。

## **二、查看索引**

### **1. 查看表中的所有索引**

```
SHOW INDEX FROM 表名;
```

示例：

```
SHOW INDEX FROM students;
```

也可以使用：

```
SHOW KEYS FROM students;
```

两者作用相同。

### **2. 查看表结构**

```
DESC students;
```

或者：

```
SHOW CREATE TABLE students;
```

注意：`DESC` 主要查看字段结构和键属性，`SHOW INDEX` 可以查看更完整的索引信息。

## **三、删除索引**

### **1. 删除普通索引**

```
DROP INDEX 索引名称
ON 表名;
```

示例：

```
DROP INDEX idx_name
ON students;
```

### **2. 删除主键索引**

```
ALTER TABLE students
DROP PRIMARY KEY;
```

### **3. 删除唯一索引**

```
DROP INDEX idx_email
ON students;
```

注意：删除主键索引也就是删除主键约束。

## **四、修改索引**

MySQL 没有直接修改已有索引定义的通用 ALTER INDEX 语法。

通常采用先删除、再重新创建的方式。

例如：将原来的 name 单字段索引改为 name、age 组合索引。

```
-- 第一步：删除原索引
DROP INDEX idx_name ON students;

-- 第二步：创建组合索引
CREATE INDEX idx_name_age
ON students (name, age);
```

也可以使用 ALTER TABLE 添加索引：

```
ALTER TABLE students
ADD INDEX idx_name (name);
```

添加唯一索引：

```
ALTER TABLE students
ADD UNIQUE INDEX idx_email (email);
```

添加组合索引：

```
ALTER TABLE students
ADD INDEX idx_name_age (name, age);
```

## **五、索引常用语法速查表**

| 操作         | SQL 语法                           |
| ------------ | ---------------------------------- |
| 创建普通索引 | `CREATE INDEX`                     |
| 创建唯一索引 | `CREATE UNIQUE INDEX`              |
| 创建主键索引 | `PRIMARY KEY`                      |
| 创建组合索引 | `CREATE INDEX ... (字段1, 字段2)`  |
| 创建全文索引 | `CREATE FULLTEXT INDEX`            |
| 创建空间索引 | `CREATE SPATIAL INDEX`             |
| 查看索引     | `SHOW INDEX FROM 表名`             |
| 查看表结构   | `DESC 表名`                        |
| 删除普通索引 | `DROP INDEX ... ON 表名`           |
| 删除主键索引 | `ALTER TABLE ... DROP PRIMARY KEY` |
| 添加普通索引 | `ALTER TABLE ... ADD INDEX`        |
| 添加唯一索引 | `ALTER TABLE ... ADD UNIQUE INDEX` |

## **六、索引查询与性能分析**

除了索引的创建和删除，还需要掌握如何判断 SQL 是否使用了索引。

### **1. EXPLAIN 分析查询**

```
EXPLAIN
SELECT *
FROM students
WHERE name = '张三';
```

EXPLAIN 可以查看 MySQL 查询执行计划。

常见字段：

| 字段          | 含义           |
| ------------- | -------------- |
| id            | 查询序号       |
| select_type   | 查询类型       |
| table         | 查询的表       |
| type          | 访问类型       |
| possible_keys | 可能使用的索引 |
| key           | 实际使用的索引 |
| rows          | 预计扫描的行数 |
| Extra         | 额外信息       |

其中，`key` 字段可以帮助判断查询是否使用了索引。

### **2. 强制使用索引**

```
SELECT *
FROM students FORCE INDEX (idx_name)
WHERE name = '张三';
```

### **3. 忽略指定索引**

```
SELECT *
FROM students IGNORE INDEX (idx_name)
WHERE name = '张三';
```

这两种语法主要用于特殊查询优化和性能测试，不建议随意使用。

## **七、索引相关的重要知识点**

考试和实际开发中，还需要掌握以下概念：

| 索引类型 | 特点                       |
| -------- | -------------------------- |
| 普通索引 | 允许重复值                 |
| 唯一索引 | 不允许重复的非 NULL 索引值 |
| 主键索引 | 唯一且不允许 NULL          |
| 组合索引 | 多个字段共同组成索引       |
| 全文索引 | 用于文本全文检索           |
| 空间索引 | 用于空间数据检索           |

**特别注意三个知识点：**

1. 主键字段自动建立主键索引。
2. 创建外键时，MySQL 要求外键列具备适用的索引；必要时会自动创建。
3. 索引并不是越多越好，因为索引会占用存储空间，并增加 INSERT、UPDATE、DELETE 操作的维护成本。

**学习建议：** 对于数据库考试，优先掌握 `CREATE INDEX`、`CREATE UNIQUE INDEX`、`SHOW INDEX`、`DROP INDEX`、`ALTER TABLE ADD INDEX` 这五组语法，并能独立编写 SQL。