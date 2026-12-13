---
title: 存储函数
description: 介绍存储函数的基本概念、特点与作用，创建、调用、修改和删除存储函数的方法，以及存储过程与存储函数的区别。
keywords: [MySQL, 存储函数, CREATE FUNCTION, RETURNS, RETURN, DROP FUNCTION, 存储过程区别, 对口升学]
sidebar_label: 5.4 存储函数
sidebar_position: 4
slug: /mysql/ch05/4-stored-function
tags: [MySQL, 第五章, 数据库对象管理, 对口升学]
---

## 知识点

### 5.4.1 存储函数的基本概念

**存储函数（Stored Function）**是存储在数据库中的一组 SQL 语句集合，**必须返回一个值**。

- **特点**：
  1. 用 `CREATE FUNCTION` 创建，用 `SELECT` 调用；
  2. 必须声明返回类型（`RETURNS`）并用 `RETURN` 返回一个值；
  3. 参数只能是 `IN` 类型（默认），不能指定 `OUT`/`INOUT`；
  4. 函数体中可以调用函数，但不能调用存储过程；
  5. 可像内置函数一样出现在 SQL 语句中。
- **作用**：封装计算逻辑、简化 SQL 语句、提高代码复用性。

### 5.4.2 存储函数的操作

**创建**：

```sql
DELIMITER //
CREATE FUNCTION 函数名([参数列表])
RETURNS 返回类型
[特性 ...]
BEGIN
    -- 函数体
    RETURN 返回值;
END //
DELIMITER ;
```

**示例**：

```sql
DELIMITER //
CREATE FUNCTION fn_age_group(p_age INT)
RETURNS VARCHAR(10)
DETERMINISTIC
BEGIN
    IF p_age >= 18 THEN
        RETURN '成年';
    ELSE
        RETURN '未成年';
    END IF;
END //
DELIMITER ;
```

**调用**：

```sql
SELECT fn_age_group(20);                       -- 直接调用
SELECT sname, fn_age_group(sage) FROM students; -- 在 SQL 语句中调用
```

> 存储函数用 `SELECT` 调用，这一点与存储过程用 `CALL` 调用不同。

**修改**：

```sql
ALTER FUNCTION 函数名 [特性 ...];
-- 只能修改特性，不能修改函数体
```

**查看**：

```sql
SHOW FUNCTION STATUS;
SHOW CREATE FUNCTION 函数名;
```

**删除**：

```sql
DROP FUNCTION [IF EXISTS] 函数名;
```

> 创建函数时若报错 `log_bin_trust_function_creators`，需先设置 `SET GLOBAL log_bin_trust_function_creators = 1;`（了解即可）。

### 5.4.3 存储过程与存储函数的区别

| 比较项 | 存储过程 | 存储函数 |
| --- | --- | --- |
| **调用方式** | 用 `CALL` 语句调用 | 用 `SELECT` 语句调用，可嵌入 SQL |
| **返回结果** | 可返回多个值（通过 `OUT`/`INOUT` 参数）或结果集，也可不返回 | **必须有且仅有一个返回值** |
| **参数类型** | 支持 `IN`、`OUT`、`INOUT` | 只有 `IN` 参数 |
| **返回类型声明** | 不需要 | 必须用 `RETURNS` 声明，用 `RETURN` 返回 |
| **在 SQL 中使用** | 不能直接出现在 SQL 语句中 | 可像内置函数一样出现在 SQL 中 |
| **应用场景** | 执行复杂操作、批量处理、多结果返回 | 计算并返回一个值、参与查询表达式 |
| **创建语句** | `CREATE PROCEDURE` | `CREATE FUNCTION` |

## 考点提示

- 高频考点：存储函数必须有返回值（`RETURNS` + `RETURN`），用 `SELECT` 调用。
- 易错点：存储函数**只能有 IN 参数**，不能像存储过程那样使用 OUT/INOUT。
- 存储过程 vs 存储函数的区别（调用方式、返回值、参数）是常考简答题，建议按上表记忆。

这次我们继续沿用之前学习 MySQL 触发器（Trigger）和事件（Event）的方式，逐步掌握 **MySQL 存储函数（Stored Function）**。

我会继续使用之前的学生成绩管理场景，通过实际 SQL 示例理解每个关键字，而不是单纯记忆语法。

这次重点掌握：

1. 什么是存储函数，和存储过程有什么区别？
2. 如何创建存储函数？
3. 如何定义参数和返回值？
4. 如何使用 `DECLARE`、`SET`、`RETURN`？
5. 如何使用 `IF`、`CASE`、`BEGIN ... END`？
6. 如何调用存储函数？
7. 如何修改和删除存储函数？
8. 实际项目中如何使用存储函数？

## **一、什么是 MySQL 存储函数？**

MySQL 存储函数（Stored Function），是保存在数据库中的一段 SQL 程序。

它可以接收参数，执行一些计算或业务逻辑，最后**必须返回一个结果**。

例如，我们有一个学生成绩表：

`scores`

| id | student_id | course_id | score |
| -- | ---------- | --------- | ----- |
| 1  | 101        | 1         | 95    |
| 2  | 102        | 1         | 82    |
| 3  | 103        | 1         | 58    |
| 4  | 104        | 1         | 76    |

现在我们有一个需求：

根据学生的成绩，自动判断成绩等级：

- 90～100：优秀
- 80～89：良好
- 60～79：及格
- 0～59：不及格

如果每次查询成绩，都要写一遍 `CASE WHEN`，代码就会比较重复。

我们可以把这段判断逻辑封装成一个存储函数。

以后只需要：

```
SELECT get_score_level(95);
```

返回：

```
优秀
```

再执行：

```
SELECT get_score_level(58);
```

返回：

```
不及格
```

这就是存储函数的核心价值：**把重复使用的计算逻辑封装起来，通过函数调用获得结果。**

## **二、存储函数和存储过程有什么区别？**

这是学习存储函数必须掌握的知识点。

我们之前已经学习过存储过程（Stored Procedure）。

它们看起来很相似，但用途不同。

| 对比          | 存储过程             | 存储函数            |
| ----------- | ---------------- | --------------- |
| 创建关键字       | CREATE PROCEDURE | CREATE FUNCTION |
| 是否必须返回值     | 不必须              | 必须              |
| 返回结果        | 可以通过 OUT 参数等方式   | 通过 RETURN       |
| 调用方式        | CALL             | 直接调用            |
| 能否用于 SELECT | 不能直接作为表达式调用      | 可以              |
| 主要用途        | 执行一系列业务操作        | 计算并返回一个值        |

举个例子：

**存储过程：**

```
CALL update_student_score(101, 95);
```

它可以负责更新学生成绩。

**存储函数：**

```
SELECT get_score_level(95);
```

它负责计算成绩等级并返回结果。

可以这样记忆：

- 存储过程：重点是执行一项任务。
- 存储函数：重点是计算并返回一个结果。

注意：这是一种便于理解的用途区分，并不是说存储过程不能计算，或者存储函数只能做简单计算。MySQL 存储函数还有一些执行限制，后面我们会讲。

## **三、创建第一个存储函数**

我们先从最简单的函数开始。

需求：

创建一个函数，传入学生成绩，返回成绩等级。

### **1. 基本语法**

```
CREATE FUNCTION 函数名称(参数)
RETURNS 返回值类型
BEGIN
    函数执行的SQL语句;

    RETURN 返回结果;
END
```

逐个理解：

| 关键字               | 含义         |
| ----------------- | ---------- |
| `CREATE FUNCTION` | 创建存储函数     |
| 函数名称              | 给函数起一个名字   |
| `参数`              | 函数接收的数据    |
| `RETURNS`         | 声明返回值的数据类型 |
| `BEGIN`           | 函数程序体开始    |
| `RETURN`          | 返回结果       |
| `END`             | 函数程序体结束    |

这里有一个重要区别：

存储过程可以没有返回值，但存储函数必须使用 `RETURNS` 声明返回值类型，并通过 `RETURN` 返回结果。

### **2. 创建成绩等级函数**

```
DELIMITER //

CREATE FUNCTION get_score_level(score INT)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    DECLARE result VARCHAR(20);

    IF score >= 90 THEN
        SET result = '优秀';

    ELSEIF score >= 80 THEN
        SET result = '良好';

    ELSEIF score >= 60 THEN
        SET result = '及格';

    ELSE
        SET result = '不及格';

    END IF;

    RETURN result;
END //

DELIMITER ;
```

这段代码比较重要，我们逐句拆解。

### **3. 理解 DELIMITER**

```
DELIMITER //
```

它的作用是：把 MySQL 客户端识别的语句结束符从默认的分号 `;` 改成 `//`。

为什么要修改？

因为函数内部有很多分号：

```
SET result = '优秀';
```

```
RETURN result;
```

如果不修改结束符，客户端可能会把函数内部的分号误认为整个 CREATE FUNCTION 语句已经结束。

所以我们使用：

```
DELIMITER //
```

创建完成后，再恢复：

```
DELIMITER ;
```

注意：`DELIMITER` 是 MySQL 客户端命令，不是存储函数内部的 SQL 语法。

### **4. 理解函数参数**

```
CREATE FUNCTION get_score_level(score INT)
```

这里：

- `get_score_level`：函数名称。
- `score`：参数名称。
- `INT`：参数数据类型。

当我们调用：

```
SELECT get_score_level(95);
```

数字 `95` 就会传递给参数 `score`。

可以把它理解为：

```
def get_score_level(score):    ...
```

这里有个小建议：实际开发中可以给参数加上 `p_` 前缀，避免和数据表字段重名。

例如：

```
CREATE FUNCTION get_score_level(p_score INT)
```

### **5. 理解 RETURNS**

```
RETURNS VARCHAR(20)
```

它表示函数最终返回一个字符串，最大长度为 20 个字符。

注意：

`RETURNS` 是声明返回值类型，而不是返回具体内容。

真正返回内容的是：

```
RETURN result;
```

### **6. 理解 DETERMINISTIC**

```
DETERMINISTIC
```

这是一个非常值得理解的关键字。

它表示：对于相同的输入参数，函数应该始终返回相同的结果。

例如：

```
SELECT get_score_level(95);
```

无论什么时候调用，只要输入是 95，结果都应该是：

```
优秀
```

所以我们的成绩等级函数属于确定性函数。

相反，如果函数内部使用：

```
RETURN RAND();
```

那么每次调用可能返回不同结果，就属于非确定性函数，应声明为：

```
NOT DETERMINISTIC
```

这里要注意，`DETERMINISTIC` 是函数特性的声明，不是 MySQL 自动检查并保证你的函数一定符合这个声明。

### **7. 理解 DECLARE**

```
DECLARE result VARCHAR(20);
```

它的意思是：

声明一个名为 `result` 的局部变量，数据类型为 `VARCHAR(20)`。

这个变量只在当前函数执行过程中使用。

例如：

```
SET result = '优秀';
```

就是给变量赋值。

可以把它理解成 Python：

```
result = '优秀'
```

注意：MySQL 中，局部变量必须在 `BEGIN` 后面的声明区域定义，也就是在其他可执行语句之前。

### **8. 理解 IF 和 ELSEIF**

```
IF score >= 90 THEN
    SET result = '优秀';

ELSEIF score >= 80 THEN
    SET result = '良好';

ELSEIF score >= 60 THEN
    SET result = '及格';

ELSE
    SET result = '不及格';

END IF;
```

这和我们之前学习触发器时的 IF 判断非常相似。

执行逻辑：

**传入成绩 score**

**score >= 90？**

是

优秀

否

**score >= 80？**

继续判断，直到匹配

- 80～89：良好
- 60～79：及格
- 0～59：不及格

### **9. 理解 RETURN**

```
RETURN result;
```

这是存储函数最核心的语句。

它有两个作用：

1. 把 `result` 的值返回给调用者。
2. 结束当前函数的执行。

例如，传入 95：

```
SELECT get_score_level(95);
```

函数内部判断：

```
score >= 90
```

条件成立：

```
SET result = '优秀';
```

最终执行：

```
RETURN result;
```

于是返回：

```
优秀
```

## **四、调用存储函数**

函数创建成功后，我们就可以调用它了。

### **1. 直接调用**

```
SELECT get_score_level(95);
```

返回：

```
优秀
```

再测试：

```
SELECT get_score_level(82);
```

返回：

```
良好
```

```
SELECT get_score_level(58);
```

返回：

```
不及格
```

### **2. 同时测试多个成绩**

```
SELECT
    get_score_level(95) AS level_1,
    get_score_level(82) AS level_2,
    get_score_level(58) AS level_3;
```

结果：

| level_1 | level_2 | level_3 |
| ------- | ------- | ------- |
| 优秀      | 良好      | 不及格     |

### **3. 在 SELECT 查询中使用函数**

这是存储函数特别有用的地方。

假设我们有之前使用的 `scores` 表。

```
SELECT
    id,
    student_id,
    course_id,
    score,
    get_score_level(score) AS score_level
FROM scores;
```

结果可能是：

| id | student_id | score | score_level |
| -- | ---------- | ----- | ----------- |
| 1  | 101        | 95    | 优秀          |
| 2  | 102        | 82    | 良好          |
| 3  | 103        | 58    | 不及格         |
| 4  | 104        | 76    | 及格          |

这意味着：

**我们不需要在数据库中额外保存成绩等级字段，就可以在查询时动态计算成绩等级。**

这也是存储函数在实际开发中的常见用途。

注意，如果查询大量数据，每一行都调用函数，会产生额外计算开销，因此也要考虑性能。

## **五、学习第二种判断方式：CASE**

除了 `IF`，MySQL 存储函数还可以使用 `CASE`。

我们用另一种方式重新编写成绩等级函数。

```
DELIMITER //

CREATE FUNCTION get_score_level_case(p_score INT)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    DECLARE result VARCHAR(20);

    CASE
        WHEN p_score >= 90 THEN
            SET result = '优秀';

        WHEN p_score >= 80 THEN
            SET result = '良好';

        WHEN p_score >= 60 THEN
            SET result = '及格';

        ELSE
            SET result = '不及格';
    END CASE;

    RETURN result;
END //

DELIMITER ;
```

调用：

```
SELECT get_score_level_case(95);
```

结果：

```
优秀
```

两种写法有什么区别？

| IF             | CASE           |
| -------------- | -------------- |
| 适合条件分支         | 适合多个条件分支       |
| IF、ELSEIF、ELSE | WHEN、THEN、ELSE |
| END IF 结束      | END CASE 结束    |

这里使用的是存储程序中的 CASE 语句形式，而不是 CASE 表达式。

## **六、存储函数的管理操作**

函数创建后，应该掌握如何查看和删除。

### **1. 查看当前数据库的函数**

```
SHOW FUNCTION STATUS
WHERE Db = DATABASE();
```

### **2. 查看函数创建语句**

```
SHOW CREATE FUNCTION get_score_level;
```

### **3. 删除函数**

```
DROP FUNCTION get_score_level;
```

为了避免函数不存在时报错：

```
DROP FUNCTION IF EXISTS get_score_level;
```

### **4. 修改函数**

这里要特别注意：

MySQL 没有直接通过 `ALTER FUNCTION` 修改函数主体的方式。

如果要修改函数内部的 SQL 逻辑，通常采用：

```
DROP FUNCTION IF EXISTS get_score_level;
```

然后重新执行：

```
CREATE FUNCTION get_score_level(...)
...
```

`ALTER FUNCTION` 主要用于修改函数的一些特性，而不是重新编写函数主体。

## **七、存储函数的几个重要限制**

存储函数并不是可以随意执行所有 SQL 的程序，实际开发中需要注意一些规则。

#### **1. 存储函数必须有返回值**

必须声明：

```
RETURNS VARCHAR(20)
```

并且执行路径必须能够通过 `RETURN` 返回结果。

#### **2. 不能直接返回一个查询结果集**

例如，不能像存储过程一样直接使用：

```
SELECT * FROM scores;
```

把整个查询结果集作为函数的返回结果。

存储函数适合返回一个标量值，例如整数、字符串、日期等。

#### **3. 不能在函数中随意使用事务控制语句**

例如，不能在存储函数中直接使用：

```
COMMIT;
```

或者：

```
ROLLBACK;
```

#### **4. 创建函数可能遇到权限问题**

如果 MySQL 开启了二进制日志，创建函数时可能出现类似错误：

```
ERROR 1418 (HY000)
```

这是因为 MySQL 对二进制日志环境下的存储函数创建有额外的安全要求。

可以先检查：

```
SHOW VARIABLES LIKE 'log_bin';
```

以及：

```
SHOW VARIABLES LIKE 'log_bin_trust_function_creators';
```

如果确实遇到相关权限错误，再根据服务器的安全配置处理，不建议为了方便直接修改生产数据库的安全设置。

## **八、进阶实战：完善成绩等级函数**

前面的函数还有一个小问题。

假设传入：

```
SELECT get_score_level(120);
```

它会返回：

```
优秀
```

这是不合理的，因为正常成绩应该在 0～100 之间。

另外，如果传入 `NULL`，前面函数的判断也会落入 ELSE，返回不及格。

我们现在完善一下。

```
DELIMITER //

CREATE FUNCTION get_score_level(p_score INT)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    DECLARE result VARCHAR(20);

    IF p_score IS NULL THEN
        SET result = '成绩为空';

    ELSEIF p_score < 0 OR p_score > 100 THEN
        SET result = '成绩无效';

    ELSEIF p_score >= 90 THEN
        SET result = '优秀';

    ELSEIF p_score >= 80 THEN
        SET result = '良好';

    ELSEIF p_score >= 60 THEN
        SET result = '及格';

    ELSE
        SET result = '不及格';

    END IF;

    RETURN result;
END //

DELIMITER ;
```

注意：这里需要先删除旧函数，或者使用其他函数名称，因为 MySQL 不允许直接创建同名函数覆盖原来的函数。

测试：

```
SELECT get_score_level(95);
SELECT get_score_level(82);
SELECT get_score_level(58);
SELECT get_score_level(120);
SELECT get_score_level(NULL);
```

预期结果：

| 输入   | 返回结果 |
| ---- | ---- |
| 95   | 优秀   |
| 82   | 良好   |
| 58   | 不及格  |
| 120  | 成绩无效 |
| NULL | 成绩为空 |

这就是一个相对完整的存储函数了。

## **九、存储函数、存储过程、触发器、事件的关系**

到目前为止，我们已经学习了 MySQL 的四个重要功能。

### **MySQL 自动化与程序逻辑**

**Trigger（触发器）**

当表发生 INSERT、UPDATE、DELETE 时自动触发。

数据操作驱动

**Event（事件）**

到达指定时间，自动执行 SQL 或存储过程。

时间驱动

**Procedure（存储过程）**

封装一系列 SQL 操作，完成一项业务任务。

任务执行

**Function（存储函数）**

封装计算逻辑，接收参数并返回结果。

结果计算

用一个实际业务来理解：

假设我们正在开发一个考试成绩管理系统。

- Trigger：学生成绩被修改时，自动记录修改日志。
- Event：每天凌晨自动统计考试成绩。
- Procedure：批量计算所有学生的考试成绩统计信息。
- Function：根据学生分数计算成绩等级。

四者可以相互配合，但各自有不同的职责。

## **十、动手练习**

我们通过三道题检验一下。

**存储函数知识测验**

3 道题

**1. 存储函数使用哪个关键字声明返回值类型？**

RETURN

RETURNS

OUT

RESULT

**2. 以下哪种方式可以直接在 SELECT 中调用存储函数？**

CALL get_score_level(95)

SELECT get_score_level(95)

EXEC get_score_level(95)

RUN get_score_level(95)

**3. 存储函数中，DECLARE 的主要作用是什么？**

声明局部变量

创建数据表

调用存储过程

删除函数

提交答案

### **下一步建议**

我建议下一步重点学习 **MySQL 存储函数中的变量、参数和数据查询**，尤其是：

- `DECLARE`：声明变量。
- `SET`：变量赋值。
- `SELECT ... INTO`：将查询结果保存到变量。
- `IN`、`OUT`、`INOUT`：理解它们与存储过程参数的区别。

其中，`SELECT ... INTO` 非常重要，因为它能让存储函数从数据库中读取数据，再进行计算。

例如：

```
SELECT AVG(score)
INTO avg_score
FROM scores
WHERE student_id = p_student_id;
```

这样就可以开发一个真正从成绩表读取数据、计算学生平均分并返回结果的函数。

这会是我们下一阶段非常值得掌握的内容。