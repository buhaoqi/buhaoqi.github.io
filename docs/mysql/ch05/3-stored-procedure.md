---
title: 存储过程
description: 介绍存储过程的基本概念、特点与作用，存储过程的构成（过程体、IN/OUT/INOUT 参数、基本程序结构），以及创建、调用、修改和删除操作。
keywords: [MySQL, 存储过程, CREATE PROCEDURE, CALL, IN, OUT, INOUT, 过程体, DROP PROCEDURE, 对口升学]
sidebar_label: 5.3 存储过程
sidebar_position: 3
slug: /mysql/ch05/3-stored-procedure
tags: [MySQL, 第五章, 数据库对象管理, 对口升学]
---

## 知识点

### 5.3.1 存储过程的基本概念

**存储过程（Stored Procedure）**是一组**预编译并存储在数据库中的 SQL 语句集合**，通过指定名称调用执行。

- **特点**：预编译、可重复调用、存储在服务器端、可接受参数、可返回结果集；
- **作用**：
  1. 提高执行效率（预编译，减少网络传输）；
  2. 封装复杂业务逻辑，简化客户端程序；
  3. 增强安全性（通过权限控制调用）；
  4. 减少应用程序与数据库之间的交互次数；
  5. 便于维护和复用。

### 5.3.2 存储过程的构成

#### （1）存储过程体

存储过程体是包含在 `BEGIN ... END` 之间的一组 SQL 语句。当过程体只有一条语句时，`BEGIN ... END` 可省略。

#### （2）参数类型

| 参数类型 | 说明 |
| --- | --- |
| `IN` | **输入参数**（默认），调用时传入值，过程内部使用 |
| `OUT` | **输出参数**，过程内部赋值，调用后返回给调用者，初始值为 NULL |
| `INOUT` | **输入输出参数**，既可传入又可返回 |

#### （3）基本程序结构

```sql
DELIMITER //   -- 修改结束符，避免与过程体中的分号冲突

CREATE PROCEDURE 过程名([参数列表])
[特性 ...]
BEGIN
    -- 变量声明
    DECLARE 变量名 数据类型 [DEFAULT 默认值];
    -- 赋值
    SET 变量名 = 值;
    -- SQL 语句
    SELECT ... INTO 变量名 ...;
    -- 流程控制
    IF 条件 THEN 语句; [ELSEIF 条件 THEN 语句;] [ELSE 语句;] END IF;
    CASE ... WHEN ... THEN ... [ELSE ...] END CASE;
    WHILE 条件 DO 语句; END WHILE;
    REPEAT 语句; UNTIL 条件 END REPEAT;
    LOOP 语句; ... LEAVE 标签; END LOOP;
END //

DELIMITER ;    -- 恢复结束符
```

**示例**：

```sql
DELIMITER //
CREATE PROCEDURE proc_get_age(IN p_sno CHAR(10), OUT p_age INT)
BEGIN
    SELECT sage INTO p_age FROM students WHERE sno = p_sno;
END //
DELIMITER ;
```

### 5.3.3 存储过程的操作

**创建**：`CREATE PROCEDURE`（需 `CREATE ROUTINE` 权限）

**调用**：

```sql
CALL proc_get_age('001', @age);
SELECT @age;
```

**修改存储过程**：

```sql
ALTER PROCEDURE 过程名 [特性 ...];
-- 只能修改特性，不能修改过程体；
-- 若要修改过程体，需先 DROP 再 CREATE（或使用 CREATE OR REPLACE）。
```

**查看存储过程**：

```sql
SHOW PROCEDURE STATUS [WHERE Db = '数据库名'];
SHOW CREATE PROCEDURE 过程名;
```

**删除存储过程**：

```sql
DROP PROCEDURE [IF EXISTS] 过程名;
```

**常见特性**：`COMMENT '说明'`、`SQL SECURITY DEFINER/INVOKER`、`DETERMINISTIC`、`NO SQL`、`READS SQL DATA`、`MODIFIES SQL DATA`。

## 考点提示

- 高频考点：存储过程的概念与特点；`IN`、`OUT`、`INOUT` 三类参数的含义；`CALL` 调用语法。
- 易错点：`DELIMITER` 用于修改语句结束符，不是 SQL 标准语句；`ALTER PROCEDURE` **不能**修改过程体。
- `OUT` 参数在调用时用 `@变量名` 接收，常有代码填空题。


# **存储过程中的常用编程语句总结**

**存储过程（Stored Procedure）是一组预编译并存储在数据库中的 SQL 语句集合**，通过指定名称调用执行。

你可以在存储过程中实现：

- 声明变量、给变量赋值。
- 查询数据库，并将结果保存到变量。
- 使用 IF 判断条件。
- 使用 CASE 进行多分支判断。
- 使用 WHILE、LOOP 实现循环。
- 使用游标逐行处理查询结果。
- 使用事务控制数据的提交与回滚。
- 使用异常处理机制处理错误。

如果把存储过程理解成一个小程序，那么这些语句就是构成这个程序的基本工具。

## **一、先认识存储过程的基本结构**

一个最简单的存储过程：

```
DELIMITER //

CREATE PROCEDURE test_procedure()
BEGIN
    SELECT 'Hello MySQL';
END //

DELIMITER ;
```

调用：

```
CALL test_procedure();
```

输出：

```
Hello MySQL
```

先认识其中的几个关键语句：

| 语句               | 作用                   |
| ------------------ | ---------------------- |
| `DELIMITER //`     | 修改客户端的语句结束符 |
| `CREATE PROCEDURE` | 创建存储过程           |
| `BEGIN`            | 开始程序语句块         |
| `END`              | 结束程序语句块         |
| `CALL`             | 调用存储过程           |
| `DELIMITER ;`      | 恢复默认结束符         |

`BEGIN ... END` 相当于一个程序代码块，可以在里面编写多条 SQL 语句和编程语句。

## **二、变量声明：DECLARE**

这是学习存储过程最基础的编程语句之一。

### **1. 基本作用**

`DECLARE` 用于声明局部变量。

语法：

```
DECLARE 变量名 数据类型;
```

例如：

```
DECLARE v_name VARCHAR(50);
DECLARE v_age INT;
DECLARE v_score DECIMAL(5,2);
```

这里声明了三个变量：

| 变量      | 数据类型     | 用途     |
| --------- | ------------ | -------- |
| `v_name`  | VARCHAR(50)  | 保存姓名 |
| `v_age`   | INT          | 保存年龄 |
| `v_score` | DECIMAL(5,2) | 保存成绩 |

建议给局部变量统一加上 `v_` 前缀，方便和表字段区分。

### **2. 变量赋值：SET**

声明变量后，可以使用 `SET` 赋值。

```
SET v_name = '张三';
SET v_age = 18;
SET v_score = 95.5;
```

也可以使用表达式：

```
SET v_score = 90 + 5;
SET v_age = v_age + 1;
```

### **3. 完整示例**

```
DELIMITER //

CREATE PROCEDURE test_variable()
BEGIN
    -- 声明变量
    DECLARE v_name VARCHAR(50);
    DECLARE v_age INT;

    -- 变量赋值
    SET v_name = '张三';
    SET v_age = 18;

    -- 输出变量
    SELECT v_name AS 姓名, v_age AS 年龄;
END //

DELIMITER ;
```

调用：

```
CALL test_variable();
```

输出：

| 姓名 | 年龄 |
| ---- | ---- |
| 张三 | 18   |

**注意：** `DECLARE` 必须放在当前 `BEGIN ... END` 代码块的声明区域，通常要放在所有可执行语句之前。

## **三、查询并赋值：SELECT INTO**

这是你刚刚学习过的内容。

### **1. 基本语法**

```
SELECT 字段名
INTO 变量名
FROM 表名
WHERE 条件;
```

它的作用是：

从数据表中查询数据，并把查询结果赋值给变量。

### **2. 示例**

假设有一张成绩表：

```
scores
```

| id   | student_name | score |
| ---- | ------------ | ----- |
| 1    | 张三         | 90    |
| 2    | 李四         | 85    |
| 3    | 王五         | 78    |

创建存储过程：

```
DELIMITER //

CREATE PROCEDURE get_student_score(
    IN p_name VARCHAR(50)
)
BEGIN
    DECLARE v_score INT;

    SELECT score
    INTO v_score
    FROM scores
    WHERE student_name = p_name;

    SELECT v_score AS 成绩;
END //

DELIMITER ;
```

调用：

```
CALL get_student_score('张三');  -- 90
```

### **3. 三种赋值方式对比**

| 语句                                     | 作用             |
| ---------------------------------------- | ---------------- |
| `DECLARE v_score INT;`                   | 声明变量         |
| `SET v_score = 90;`                      | 直接赋值         |
| `SELECT score INTO v_score FROM scores;` | 查询数据库并赋值 |

## **四、参数：IN、OUT、INOUT**

存储过程可以通过参数与外部程序交换数据。

### **1. IN：输入参数**

外部传入数据，存储过程使用。

```
CREATE PROCEDURE test_in(
    IN p_age INT
)
```

例如：

```
CALL test_in(18);
```

这里的 18 就是传入的参数。

### **2. OUT：输出参数**

存储过程向外部返回数据。

```
DELIMITER //
CREATE PROCEDURE test_out(
    OUT p_result INT
)
BEGIN
    SET p_result = 100;
END//
DELIMITER ;
```

调用：

```
CALL test_out(@result);  -- @result ：用户变量，用来接收存储过程通过 OUT 参数返回的值。简单理解为：@result 是存储过程外部用来接收结果的一个变量。

SELECT @result; -- 100
```

### **3. INOUT：输入输出参数**

既可以接收外部传入的值，也可以将修改后的值返回。

```
CREATE PROCEDURE test_inout(
    INOUT p_num INT
)
BEGIN
    SET p_num = p_num + 10;
END
```

调用：

```
SET @num = 20;

CALL test_inout(@num);

SELECT @num;  -- 30
```

### **三种参数总结**

| 参数  | 作用       | 是否返回修改后的值 |
| ----- | ---------- | ------------------ |
| IN    | 输入       | 否                 |
| OUT   | 输出       | 是                 |
| INOUT | 输入和输出 | 是                 |

## **五、条件判断：IF ... ELSEIF ... ELSE**

条件判断是存储过程中最常用的编程语句之一。

### **1. 基本语法**

```
IF 条件1 THEN
    -- 条件1成立时执行
ELSEIF 条件2 THEN
    -- 条件2成立时执行
ELSE
    -- 其他情况执行
END IF;
```

注意：MySQL 存储过程使用 `END IF` 结束 IF 结构，不能只写 `END`。

### **2. 示例：判断学生成绩**

```
DELIMITER //

CREATE PROCEDURE check_score(
    IN p_score INT
)
BEGIN
    IF p_score >= 90 THEN
        SELECT '优秀' AS 等级;

    ELSEIF p_score >= 60 THEN
        SELECT '及格' AS 等级;

    ELSE
        SELECT '不及格' AS 等级;

    END IF;
END //

DELIMITER ;
```

调用：

```
CALL check_score(95); -- 优秀
CALL check_score(75); -- 及格
CALL check_score(50); -- 不及格
```

### **3. 常见条件运算符**

| 运算符        | 含义             | 示例                        |
| ------------- | ---------------- | --------------------------- |
| `=`           | 等于             | `age = 18`                  |
| `<>`          | 不等于           | `age <> 18`                 |
| `>`           | 大于             | `score > 60`                |
| `<`           | 小于             | `score < 60`                |
| `>=`          | 大于等于         | `score >= 60`               |
| `<=`          | 小于等于         | `score <= 60`               |
| `AND`         | 并且             | `age > 18 AND age < 30`     |
| `OR`          | 或者             | `score < 60 OR score > 100` |
| `NOT`         | 取反             | `NOT age = 18`              |
| `BETWEEN AND` | 范围判断         | `score BETWEEN 60 AND 100`  |
| `IN`          | 判断是否在集合中 | `age IN (18, 20)`           |
| `IS NULL`     | 判断是否为空     | `score IS NULL`             |

## **六、多分支判断：CASE**

`CASE` 也用于条件判断。

如果有多个固定选项，使用 CASE 往往比多个 IF 更直观。

### **1. 第一种写法：简单 CASE**

```
CASE 变量
    WHEN 值1 THEN
        -- 执行语句
    WHEN 值2 THEN
        -- 执行语句
    ELSE
        -- 默认执行
END CASE;
```

示例：

```
DELIMITER //

CREATE PROCEDURE get_weekday(
    IN p_day INT
)
BEGIN
    CASE p_day
        WHEN 1 THEN SELECT '星期一';
        WHEN 2 THEN SELECT '星期二';
        WHEN 3 THEN SELECT '星期三';
        WHEN 4 THEN SELECT '星期四';
        WHEN 5 THEN SELECT '星期五';
        WHEN 6 THEN SELECT '星期六';
        WHEN 7 THEN SELECT '星期日';
        ELSE SELECT '无效日期';
    END CASE;
END //

DELIMITER ;
```

调用：

```
CALL get_weekday(3); -- 星期三
```

### **2. 第二种写法：搜索 CASE**

这种写法可以进行复杂条件判断。

```
CASE
    WHEN 条件1 THEN
        -- 执行语句
    WHEN 条件2 THEN
        -- 执行语句
    ELSE
        -- 默认执行
END CASE;
```

例如：

```
CASE
    WHEN p_score >= 90 THEN
        SELECT '优秀';

    WHEN p_score >= 60 THEN
        SELECT '及格';

    ELSE
        SELECT '不及格';
END CASE;
```

### **IF 和 CASE 怎么选择？**

| 场景                       | 推荐           |
| -------------------------- | -------------- |
| 判断一个条件               | IF             |
| 判断多个复杂条件           | IF             |
| 根据一个变量匹配不同固定值 | CASE           |
| 根据多个范围进行判断       | IF 或搜索 CASE |

## **七、循环语句：WHILE**

循环可以让存储过程重复执行某些操作。

例如，重复插入数据、累计计算、批量处理记录等。

### **1. 基本语法**

```
WHILE 条件 DO

    -- 循环执行的语句

END WHILE;
```

意思是：

只要条件成立，就一直执行循环体。

条件不成立时，退出循环。

### **2. 示例：计算 1 到 10 的累加和**

```
DELIMITER //

CREATE PROCEDURE sum_numbers()
BEGIN
    -- 声明变量
    DECLARE v_num INT DEFAULT 1;
    DECLARE v_sum INT DEFAULT 0;

    -- 开始循环
    WHILE v_num <= 10 DO

        SET v_sum = v_sum + v_num;

        SET v_num = v_num + 1;

    END WHILE;

    -- 输出结果
    SELECT v_sum AS 总和;
END //

DELIMITER ;
```

调用：

```
CALL sum_numbers();
```

输出：

```
55
```

### **3. 理解循环过程**

| 循环次数 | v_num | v_sum |
| -------- | ----- | ----- |
| 初始值   | 1     | 0     |
| 1        | 1     | 1     |
| 2        | 2     | 3     |
| 3        | 3     | 6     |
| 4        | 4     | 10    |
| ...      | ...   | ...   |
| 10       | 10    | 55    |

最后：

```
v_num = 11
```

不再满足：

```
v_num <= 10
```

所以退出循环。

**特别注意：** 一定要在循环内部修改循环条件涉及的变量，否则可能产生死循环。

## **八、循环语句：REPEAT ... UNTIL**

REPEAT 也是循环语句。

它和 WHILE 最大的区别是：

- WHILE：先判断条件，再执行循环。
- REPEAT：先执行循环，再判断条件。

### **1. 基本语法**

```
REPEAT

    -- 循环执行的语句

UNTIL 退出条件
END REPEAT;
```

注意：`UNTIL` 后面的条件成立时，循环结束。

### **2. 示例：计算 1 到 10 的累加和**

```
DELIMITER //

CREATE PROCEDURE sum_numbers_repeat()
BEGIN
    DECLARE v_num INT DEFAULT 1;
    DECLARE v_sum INT DEFAULT 0;

    REPEAT

        SET v_sum = v_sum + v_num;

        SET v_num = v_num + 1;

    UNTIL v_num > 10

    END REPEAT;

    SELECT v_sum AS 总和;
END //

DELIMITER ;
```

调用：

```
CALL sum_numbers_repeat();
```

结果：

```
55
```

### **WHILE 和 REPEAT 对比**

| 对比         | WHILE       | REPEAT         |
| ------------ | ----------- | -------------- |
| 判断时机     | 先判断      | 后判断         |
| 最少执行次数 | 0 次        | 1 次           |
| 结束标志     | `END WHILE` | `END REPEAT`   |
| 结束条件     | 条件不成立  | UNTIL 条件成立 |

## **九、循环语句：LOOP**

`LOOP` 是一种更灵活的循环结构。

它本身没有循环条件，需要使用 `LEAVE` 主动退出。

### **1. 基本语法**

```
循环标签: LOOP

    -- 执行语句

    IF 退出条件 THEN
        LEAVE 循环标签;
    END IF;

END LOOP;
```

这里涉及一个新语句：

**LEAVE：退出指定的代码块或循环。**

### **2. 示例：计算 1 到 10 的累加和**

```
DELIMITER //

CREATE PROCEDURE sum_numbers_loop()
BEGIN
    DECLARE v_num INT DEFAULT 1;
    DECLARE v_sum INT DEFAULT 0;

    my_loop: LOOP

        IF v_num > 10 THEN
            LEAVE my_loop;
        END IF;

        SET v_sum = v_sum + v_num;

        SET v_num = v_num + 1;

    END LOOP my_loop;

    SELECT v_sum AS 总和;
END //

DELIMITER ;
```

结果同样是：

```
55
```

### **3. ITERATE：跳过本次循环**

`ITERATE` 类似其他编程语言中的 `continue`。

它的作用是：跳过当前循环剩余语句，直接进入下一轮循环。

例如：

```
DELIMITER //

CREATE PROCEDURE test_iterate()
BEGIN
    DECLARE v_num INT DEFAULT 0;

    my_loop: LOOP

        SET v_num = v_num + 1;

        IF v_num = 3 THEN
            ITERATE my_loop;
        END IF;

        SELECT v_num;

        IF v_num >= 5 THEN
            LEAVE my_loop;
        END IF;

    END LOOP my_loop;

END //

DELIMITER ;
```

输出的数字是：

```
1
2
4
5
```

因为当 `v_num = 3` 时，执行了 `ITERATE`，跳过了后面的 `SELECT v_num`。

### **三种循环总结**

| 循环   | 特点         | 退出方式       |
| ------ | ------------ | -------------- |
| WHILE  | 先判断条件   | 条件不成立     |
| REPEAT | 先执行再判断 | UNTIL 条件成立 |
| LOOP   | 无限循环结构 | LEAVE          |

## **十、流程控制：LEAVE 和 ITERATE**

这两个语句值得单独记忆。

| 语句      | 作用             | 类似 Python |
| --------- | ---------------- | ----------- |
| `LEAVE`   | 退出循环或代码块 | `break`     |
| `ITERATE` | 跳过本轮循环     | `continue`  |

注意：

`LEAVE` 和 `ITERATE` 都需要指定循环标签。

例如：

```
my_loop: LOOP

    IF v_num = 5 THEN
        LEAVE my_loop;
    END IF;

    IF v_num = 3 THEN
        ITERATE my_loop;
    END IF;

END LOOP my_loop;
```

## **十一、判断数据是否存在：EXISTS**

`EXISTS` 是 SQL 查询中的一个非常实用的条件判断方式，在存储过程中经常和 IF 组合使用。

### **1. 基本语法**

```
IF EXISTS (
    SELECT 1
    FROM 表名
    WHERE 条件
) THEN

    -- 数据存在时执行

ELSE

    -- 数据不存在时执行

END IF;
```

### **2. 示例：判断学生是否存在**

```
DELIMITER //

CREATE PROCEDURE check_student(
    IN p_name VARCHAR(50)
)
BEGIN
    IF EXISTS (
        SELECT 1
        FROM scores
        WHERE student_name = p_name
    ) THEN

        SELECT '学生存在' AS 查询结果;

    ELSE

        SELECT '学生不存在' AS 查询结果;

    END IF;
END //

DELIMITER ;
```

调用：

```
CALL check_student('张三');
```

这里的：

```
SELECT 1
```

不是查询学生的成绩，而是用来检查是否存在符合条件的记录。

只要找到一条符合条件的记录，`EXISTS` 就返回 TRUE。

**注意：** `EXISTS` 本身不是存储过程专属语句，它是 SQL 的条件表达式。

## **十二、异常处理：DECLARE ... HANDLER**

实际开发中，存储过程可能遇到各种错误。

例如：

- 查询不到数据。
- 主键重复。
- 插入数据违反约束。
- SQL 执行失败。

我们可以通过 `DECLARE ... HANDLER` 设置异常处理机制。

### **1. 基本语法**

```
DECLARE 处理方式 HANDLER FOR 错误条件
    执行语句;
```

常见处理方式：

| 处理方式 | 含义                              |
| -------- | --------------------------------- |
| CONTINUE | 处理后继续执行后面的语句          |
| EXIT     | 处理后退出当前 BEGIN...END 代码块 |

常见错误条件：

| 条件           | 含义             |
| -------------- | ---------------- |
| `NOT FOUND`    | 没有找到数据     |
| `SQLEXCEPTION` | SQL 执行发生异常 |
| `SQLWARNING`   | SQL 产生警告     |

### **2. 示例：查询不到学生时给出提示**

```
DELIMITER //

CREATE PROCEDURE get_student_name(
    IN p_id INT
)
BEGIN
    DECLARE v_name VARCHAR(50);

    -- 没有查询到数据时，继续执行
    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET v_name = '学生不存在';

    SELECT name
    INTO v_name
    FROM students
    WHERE id = p_id;

    SELECT v_name AS 学生姓名;
END //

DELIMITER ;
```

调用：

```
CALL get_student_name(999);
```

输出：

```
学生不存在
```

这里需要注意一个重要规则：

**DECLARE HANDLER 必须在当前代码块的其他可执行语句之前声明。**

例如：

```
BEGIN
    DECLARE v_name VARCHAR(50);

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET v_name = '不存在';

    -- 从这里开始编写普通 SQL 语句
END
```

## **十三、游标：CURSOR**

前面学习的 `SELECT INTO` 有一个限制：

查询结果最多只能有一行。

那么，如果查询结果有 100 行，想逐条处理怎么办？

这时候就需要使用游标（Cursor）。

游标可以理解为：**逐行读取查询结果的一种机制。**

### **1. 游标的基本使用步骤**

游标通常需要四个步骤：

| 步骤 | 语句           | 作用         |
| ---- | -------------- | ------------ |
| 1    | DECLARE CURSOR | 声明游标     |
| 2    | OPEN           | 打开游标     |
| 3    | FETCH          | 读取一行数据 |
| 4    | CLOSE          | 关闭游标     |

### **2. 完整示例：逐个读取学生姓名**

```
DELIMITER //

CREATE PROCEDURE get_all_students()
BEGIN
    -- 声明变量
    DECLARE v_name VARCHAR(50);

    -- 声明结束标志
    DECLARE done INT DEFAULT 0;

    -- 声明游标
    DECLARE cur_student CURSOR FOR
        SELECT name FROM students;

    -- 没有数据时设置结束标志
    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    -- 打开游标
    OPEN cur_student;

    -- 开始循环
    read_loop: LOOP

        -- 读取一行
        FETCH cur_student INTO v_name;

        -- 判断是否读取完毕
        IF done = 1 THEN
            LEAVE read_loop;
        END IF;

        -- 输出当前学生姓名
        SELECT v_name AS 学生姓名;

    END LOOP;

    -- 关闭游标
    CLOSE cur_student;

END //

DELIMITER ;
```

调用：

```
CALL get_all_students();
```

如果有三名学生，就会逐条读取并输出三条结果。

### **3. 游标需要记住的知识**

游标涉及的内容比较多，尤其是：

- `CURSOR`
- `OPEN`
- `FETCH`
- `CLOSE`
- `NOT FOUND`
- `HANDLER`

它通常与循环配合使用。

## **十四、事务控制：START TRANSACTION、COMMIT、ROLLBACK**

事务是数据库编程中非常重要的概念。

它主要解决一个问题：

**一组 SQL 语句要么全部成功，要么全部撤销，避免只执行了一部分。**

例如，银行转账：

张三给李四转账 100 元，需要执行两条 SQL：

1. 张三账户减少 100 元。
2. 李四账户增加 100 元。

如果第一步成功，第二步失败，就会产生数据问题。

这时就需要事务。

### **1. 三个基本语句**

| 语句                | 作用                       |
| ------------------- | -------------------------- |
| `START TRANSACTION` | 开始事务                   |
| `COMMIT`            | 提交事务，保存修改         |
| `ROLLBACK`          | 回滚事务，撤销未提交的修改 |

### **2. 示例：银行转账**

假设有一张账户表：

```
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    balance DECIMAL(10,2)
);
```

创建存储过程：

```
DELIMITER //

CREATE PROCEDURE transfer_money(
    IN p_from_id INT,
    IN p_to_id INT,
    IN p_amount DECIMAL(10,2)
)
BEGIN
    START TRANSACTION;

    -- 扣除转出账户金额
    UPDATE accounts
    SET balance = balance - p_amount
    WHERE id = p_from_id;

    -- 增加转入账户金额
    UPDATE accounts
    SET balance = balance + p_amount
    WHERE id = p_to_id;

    -- 提交事务
    COMMIT;

END //

DELIMITER ;
```

调用：

```
CALL transfer_money(1, 2, 100);
```

这里先不考虑账户余额不足、账户不存在等业务校验，重点理解事务的基本结构。

如果发生异常，我们还需要配合异常处理器执行 `ROLLBACK`。

例如：

```
DELIMITER //

CREATE PROCEDURE transfer_money(
    IN p_from_id INT,
    IN p_to_id INT,
    IN p_amount DECIMAL(10,2)
)
BEGIN
    -- 声明异常处理器
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    UPDATE accounts
    SET balance = balance - p_amount
    WHERE id = p_from_id;

    UPDATE accounts
    SET balance = balance + p_amount
    WHERE id = p_to_id;

    COMMIT;

END //

DELIMITER ;
```

这里新增了一个语句：

```
RESIGNAL;
```

它的作用是重新抛出当前捕获的异常，让调用者也能知道执行失败。

这样，如果事务中的 SQL 发生异常，就会：

1. 触发异常处理器。
2. 执行 `ROLLBACK`。
3. 撤销未提交的事务修改。
4. 通过 `RESIGNAL` 将异常重新抛出。

注意：事务要真正发挥作用，相关表必须使用支持事务的存储引擎，例如 InnoDB。

## **十五、主动抛出错误：SIGNAL**

有时候 SQL 本身没有发生错误，但业务条件不满足。

例如：

- 成绩不能超过 100 分。
- 转账金额不能小于等于 0。
- 学生不存在时不允许录入成绩。

这时候可以使用 `SIGNAL` 主动抛出错误。

### **1. 基本语法**

```
SIGNAL SQLSTATE '45000'
SET MESSAGE_TEXT = '错误提示信息';
```

`45000` 表示用户定义的异常。

### **2. 示例：限制成绩范围**

```
DELIMITER //

CREATE PROCEDURE add_score(
    IN p_name VARCHAR(50),
    IN p_score INT
)
BEGIN

    IF p_score < 0 OR p_score > 100 THEN

        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '成绩必须在0到100之间';

    END IF;

    INSERT INTO scores(student_name, score)
    VALUES (p_name, p_score);

END //

DELIMITER ;
```

调用：

```
CALL add_score('张三', 120);
```

MySQL 会返回类似这样的错误：

```
ERROR 1644 (45000):
成绩必须在0到100之间
```

因为执行了 `SIGNAL`，后面的 INSERT 不会继续执行。

## **十六、代码块嵌套：BEGIN ... END**

前面我们已经接触过：

```
BEGIN
    -- 语句
END
```

其实，`BEGIN ... END` 还可以嵌套使用。

例如：

```
BEGIN

    DECLARE v_score INT DEFAULT 90;

    IF v_score >= 60 THEN

        BEGIN
            DECLARE v_level VARCHAR(20);

            SET v_level = '及格';

            SELECT v_level;
        END;

    END IF;

END
```

这里有两个代码块：

- 外层 `BEGIN ... END`：存储过程主体。
- 内层 `BEGIN ... END`：IF 内部的代码块。

每个代码块都有自己的局部变量作用域。

例如，`v_level` 只在内层代码块中有效。

# **十七、常用语句总表**

到这里，我们已经把 MySQL 存储过程中常见的编程语句串联起来了。

下面这张表建议收藏，以后写存储过程可以随时查阅。

| 分类     | 语句                     | 主要作用         |
| -------- | ------------------------ | ---------------- |
| 基本结构 | `BEGIN ... END`          | 定义代码块       |
| 变量     | `DECLARE`                | 声明局部变量     |
| 变量     | `SET`                    | 给变量赋值       |
| 变量     | `SELECT INTO`            | 查询并赋值       |
| 参数     | `IN`                     | 输入参数         |
| 参数     | `OUT`                    | 输出参数         |
| 参数     | `INOUT`                  | 输入输出参数     |
| 条件     | `IF ... ELSEIF ... ELSE` | 条件判断         |
| 条件     | `CASE`                   | 多分支判断       |
| 条件     | `EXISTS`                 | 判断数据是否存在 |
| 循环     | `WHILE`                  | 条件循环         |
| 循环     | `REPEAT ... UNTIL`       | 先执行后判断     |
| 循环     | `LOOP`                   | 自定义循环       |
| 流程控制 | `LEAVE`                  | 退出代码块或循环 |
| 流程控制 | `ITERATE`                | 跳过当前循环     |
| 游标     | `DECLARE CURSOR`         | 声明游标         |
| 游标     | `OPEN`                   | 打开游标         |
| 游标     | `FETCH`                  | 读取游标数据     |
| 游标     | `CLOSE`                  | 关闭游标         |
| 异常处理 | `DECLARE HANDLER`        | 声明异常处理器   |
| 异常处理 | `SIGNAL`                 | 主动抛出异常     |
| 异常处理 | `RESIGNAL`               | 重新抛出异常     |
| 事务     | `START TRANSACTION`      | 开始事务         |
| 事务     | `COMMIT`                 | 提交事务         |
| 事务     | `ROLLBACK`               | 回滚事务         |

## **十八、建议按照这个顺序学习**

考虑到你已经学习过 MySQL 触发器、事件、存储过程和存储函数，我建议接下来按照以下顺序巩固，不必一次性全部掌握。

## **MySQL 存储过程学习路线**

1. **第一阶段：基础语法**

   优先掌握

   - BEGIN / END
   - DECLARE
   - SET
   - SELECT INTO
   - IN / OUT / INOUT

2. **第二阶段：条件判断**

   - IF / ELSEIF / ELSE
   - CASE
   - EXISTS
   - 常见条件运算符

3. **第三阶段：循环控制**

   - WHILE
   - REPEAT
   - LOOP
   - LEAVE
   - ITERATE

4. **第四阶段：数据库高级操作**

   - CURSOR
   - HANDLER
   - SIGNAL / RESIGNAL
   - 事务控制

5. **第五阶段：综合实战**

   将变量、查询、判断、循环、异常处理和事务组合起来，编写完整的业务存储过程。

## **十九、第一阶段动手练习**

先不要急着学习所有高级语句。建议先用最基础的语句完成下面这个练习。

**需求：编写一个存储过程，根据传入的学生姓名查询成绩，并判断成绩等级。**

要求：

1. 使用 `IN` 接收学生姓名。
2. 使用 `DECLARE` 声明成绩变量。
3. 使用 `SELECT INTO` 查询成绩。
4. 使用 `IF ... ELSEIF ... ELSE` 判断等级。
5. 使用 `SELECT` 输出姓名、成绩和等级。

预期结果：

| 姓名 | 成绩 | 等级   |
| ---- | ---- | ------ |
| 张三 | 95   | 优秀   |
| 李四 | 75   | 及格   |
| 王五 | 50   | 不及格 |

**你想采用哪种方式继续学习？**

按照学习路线，从第一阶段开始，逐条语句讲解并练习。

直接通过一个完整的学生成绩管理案例，逐步学习所有语句。

先整理一份包含语法、示例和注意事项的完整速查手册。

按这个方向继续学习

我的建议是采用第一种：**每次掌握一两个语句，先理解语法，再看完整示例，最后自己编写代码并运行验证。**这样学得更扎实。


# **MySQL 存储过程（Stored Procedure）从入门到掌握**

存储过程是 MySQL 中非常重要的编程功能。学习存储过程之前，你已经接触过 MySQL 的触发器，例如：

```
CREATE TRIGGER before_score_insert
BEFORE INSERT ON scores
FOR EACH ROW
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        SET NEW.score = 0;
    END IF;
END;
```

你会发现，触发器中已经出现了 `BEGIN`、`END`、`IF`、`SET` 等语法。

**存储过程和触发器有很多相似之处，但它们的执行方式不同：**

- 触发器：满足指定的数据操作条件时，自动执行。
- 存储过程：由用户主动调用，执行预先编写好的 SQL 程序。

我们采用循序渐进的方式学习，从创建一个简单的存储过程开始，逐步掌握变量、参数、条件判断、循环、游标、异常处理以及综合应用。

## **一、什么是存储过程？**

### **1.1 理解存储过程**

假设我们有一张学生成绩表 `scores`：

```
CREATE TABLE scores (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_name VARCHAR(50),
    score INT
);
```

插入一些测试数据：

```
INSERT INTO scores (student_name, score)
VALUES
('张三', 85),
('李四', 92),
('王五', 76);
```

现在，我们希望经常查询所有成绩。

最简单的方式是：

```
SELECT * FROM scores;
```

但是，如果我们希望把这条 SQL 语句保存起来，以后直接调用，就可以使用存储过程。

例如：

```
CREATE PROCEDURE get_all_scores()
BEGIN
    SELECT * FROM scores;
END;
```

这段代码创建了一个名为 `get_all_scores` 的存储过程。

调用它：

```
CALL get_all_scores();
```

MySQL 就会执行存储过程中的 SQL 语句。

### **1.2 存储过程有什么作用？**

| 作用     | 说明                   |
| ------ | -------------------- |
| 代码复用   | 将经常执行的 SQL 保存起来      |
| 减少重复编写 | 一次编写，多次调用            |
| 业务封装   | 将多条 SQL 组合成完整业务逻辑    |
| 参数传递   | 可以接收参数，处理不同的数据       |
| 流程控制   | 支持 IF、CASE、WHILE 等语句 |
| 数据处理   | 可以执行查询、插入、修改、删除      |

例如：

- 根据学生 ID 查询成绩。
- 根据学生成绩判断是否及格。
- 批量修改学生成绩。
- 计算班级平均分。
- 完成一系列数据库操作。

## **二、创建存储过程的基本语法**

这是整个知识体系中最重要的基础语法。

### **2.1 基本结构**

```
DELIMITER //

CREATE PROCEDURE 存储过程名称()
BEGIN
    -- SQL语句
    -- 其他SQL语句
END //

DELIMITER ;
```

我们逐个理解。

**① DELIMITER //**

修改 MySQL 客户端的语句结束符。

默认情况下，MySQL 使用分号 `;` 作为语句结束符。

但是，存储过程内部通常也有很多分号。

例如：

```
BEGIN
    SELECT * FROM scores;
    SELECT COUNT(*) FROM scores;
END
```

如果仍然使用默认的分号，MySQL 客户端可能会把内部的分号误认为整个创建语句的结束。

因此，我们暂时将结束符修改为 `//`。

**② CREATE PROCEDURE**

创建存储过程。

```
CREATE PROCEDURE get_all_scores()
```

其中：

- `CREATE`：创建。
- `PROCEDURE`：声明创建的是存储过程。
- `get_all_scores`：存储过程名称。
- `()`：参数列表，目前没有参数。

**③ BEGIN 和 END**

表示存储过程主体的开始和结束。

```
BEGIN
    SELECT * FROM scores;
END
```

可以把它理解为程序代码中的代码块。

**④ DELIMITER ;**

恢复默认结束符。

注意：`DELIMITER` 是 MySQL 客户端使用的命令，不是存储过程内部的 SQL 语句，也不会被保存到存储过程中。

### **2.2 创建并调用一个完整的存储过程**

```
DELIMITER //

CREATE PROCEDURE get_all_scores()
BEGIN
    SELECT * FROM scores;
END //

DELIMITER ;
```

执行后，存储过程就创建成功了。

调用：

```
CALL get_all_scores();
```



重点掌握

&#x20;创建存储过程使用 `CREATE PROCEDURE`，调用存储过程使用 `CALL`。



### **2.3 查看和删除存储过程**

查看当前数据库中的存储过程：

```
SHOW PROCEDURE STATUS
WHERE Db = DATABASE();
```

查看指定存储过程的定义：

```
SHOW CREATE PROCEDURE get_all_scores;
```

删除存储过程：

```
DROP PROCEDURE get_all_scores;
```

如果存储过程可能不存在，可以使用：

```
DROP PROCEDURE IF EXISTS get_all_scores;
```

## **三、存储过程中的变量**

变量是编写存储过程必须掌握的知识。

例如，我们希望在存储过程中保存一个学生的成绩，然后进行计算。

### **3.1 DECLARE 声明变量**

基本语法：

```
DECLARE 变量名 数据类型;
```

例如：

```
DECLARE v_score INT;
```

表示声明一个名为 `v_score` 的整数变量。

这里的 `v_` 只是我们给变量起名时采用的习惯，并不是 MySQL 强制要求的。

再看一个完整例子：

```
DELIMITER //

CREATE PROCEDURE test_variable()
BEGIN
    DECLARE v_score INT;

    SET v_score = 85;

    SELECT v_score;
END //

DELIMITER ;
```

调用：

```
CALL test_variable();
```

结果：

```
+---------+
| v_score |
+---------+
|      85 |
+---------+
```

### **3.2 SET 给变量赋值**

语法：

```
SET 变量名 = 值;
```

例如：

```
SET v_score = 90;
```

也可以使用表达式：

```
SET v_score = 80 + 10;
```

### **3.3 SELECT INTO 给变量赋值**

除了 `SET`，还可以通过查询结果给变量赋值。

例如：

```
DELIMITER //

CREATE PROCEDURE get_student_score()
BEGIN
    DECLARE v_score INT;

    SELECT score
    INTO v_score
    FROM scores
    WHERE student_name = '张三';

    SELECT v_score;
END //

DELIMITER ;
```

调用：

```
CALL get_student_score();
```

这里需要理解：

```
SELECT score
INTO v_score
FROM scores
WHERE student_name = '张三';
```

执行查询后，将查询到的 `score` 值赋给变量 `v_score`。

注意：这种写法要求查询结果最多只有一行。如果查询不到记录，变量不会被赋予新的查询结果；如果返回多行，则会产生错误。

### **3.4 一次声明多个变量**

```
DECLARE v_score INT;
DECLARE v_name VARCHAR(50);
DECLARE v_average DECIMAL(5,2);
```

也可以声明多个变量，但每个 `DECLARE` 都必须放在当前 `BEGIN ... END` 代码块中其他可执行语句之前。

变量的作用范围通常是声明它的 `BEGIN ... END` 代码块。

## **四、存储过程的参数**

前面的存储过程没有参数：

```
CREATE PROCEDURE get_all_scores()
```

这意味着每次调用时，它执行的都是相同的操作。

如果我们希望根据不同的学生姓名查询成绩，就需要使用参数。

MySQL 存储过程支持三种参数模式：

- `IN`：输入参数。
- `OUT`：输出参数。
- `INOUT`：输入输出参数。

这是存储过程非常重要的知识点。

### **4.1 IN 输入参数**

`IN` 表示调用存储过程时，向存储过程传递一个值。

基本语法：

```
CREATE PROCEDURE 存储过程名称(
    IN 参数名 数据类型
)
BEGIN
    -- 使用参数
END
```

**示例：根据学生姓名查询成绩。**

```
DELIMITER //

CREATE PROCEDURE get_score_by_name(
    IN p_name VARCHAR(50)
)
BEGIN
    SELECT *
    FROM scores
    WHERE student_name = p_name;
END //

DELIMITER ;
```

调用：

```
CALL get_score_by_name('张三');
```

结果：

```
+----+--------------+-------+
| id | student_name | score |
+----+--------------+-------+
|  1 | 张三         |    85 |
+----+--------------+-------+
```

再调用：

```
CALL get_score_by_name('李四');
```

结果就是李四的成绩。

**理解关键点：**

```
IN p_name VARCHAR(50)
```

- `IN`：输入参数。
- `p_name`：参数名称。
- `VARCHAR(50)`：参数的数据类型。

调用时：

```
CALL get_score_by_name('张三');
```

这里的 `'张三'` 就是传递给 `p_name` 的值。

### **4.2 OUT 输出参数**

`OUT` 表示存储过程执行完成后，将结果返回给调用者。

例如：我们希望根据学生姓名，查询他的成绩，并通过输出参数返回成绩。

语法：

```
CREATE PROCEDURE 存储过程名称(
    OUT 参数名 数据类型
)
BEGIN
    -- 给输出参数赋值
END
```

**示例：**

```
DELIMITER //

CREATE PROCEDURE get_score(
    IN p_name VARCHAR(50),
    OUT p_score INT
)
BEGIN
    SELECT score
    INTO p_score
    FROM scores
    WHERE student_name = p_name;
END //

DELIMITER ;
```

调用：

```
CALL get_score('张三', @result);
```

这里出现了一个新知识：

```
@result
```

它是 MySQL 用户变量。

用户变量可以在当前数据库连接中使用。

查看结果：

```
SELECT @result;
```

结果：

```
+---------+
| @result |
+---------+
|      85 |
+---------+
```

我们分析一下调用过程：

**OUT 参数的工作流程**

**调用存储过程**

`CALL get_score('张三', @result);`

**存储过程执行**

查询张三的成绩，得到 85

**OUT 参数返回结果**

`@result = 85`

**获取结果**

`SELECT @result;`

注意：如果查询不到学生，`SELECT ... INTO` 不会产生查询结果，输出参数可能保持为未赋值状态。实际开发时可以使用条件判断和异常处理来明确处理这种情况。

### **4.3 INOUT 输入输出参数**

`INOUT` 既可以接收调用者传入的值，也可以在存储过程内部修改它，然后返回修改后的值。

例如：将传入的数字乘以 2。

```
DELIMITER //

CREATE PROCEDURE double_number(
    INOUT p_num INT
)
BEGIN
    SET p_num = p_num * 2;
END //

DELIMITER ;
```

调用：

```
SET @num = 10;

CALL double_number(@num);

SELECT @num;
```

结果：

```
+------+
| @num |
+------+
|   20 |
+------+
```

整个过程：

1. 调用者传入 10。
2. 存储过程接收到 10。
3. 执行 `p_num = p_num * 2`。
4. 将修改后的 20 返回给调用者。

### **4.4 三种参数的区别**

| 参数模式  | 是否接收输入 | 是否返回输出 | 典型用途    |
| ----- | ------ | ------ | ------- |
| IN    | 是      | 否      | 查询指定学生  |
| OUT   | 否      | 是      | 返回学生成绩  |
| INOUT | 是      | 是      | 修改传入的数值 |

建议记住：

- `IN`：只进不出。
- `OUT`：只出不进。
- `INOUT`：既进又出。

## **五、存储过程中的条件判断**

前面学习触发器时，你已经接触过 `IF ... THEN`。

存储过程也支持条件判断。

主要有两种：

1. IF 条件判断。
2. CASE 条件判断。

### **5.1 IF 条件判断**

基本语法：

```
IF 条件 THEN
    SQL语句;
END IF;
```

如果需要判断多个条件：

```
IF 条件1 THEN
    SQL语句1;
ELSEIF 条件2 THEN
    SQL语句2;
ELSE
    SQL语句3;
END IF;
```

注意：MySQL 存储过程使用 `ELSEIF`，不是 `ELSE IF`。

**示例：根据成绩判断是否及格。**

```
DELIMITER //

CREATE PROCEDURE check_score(
    IN p_score INT
)
BEGIN
    IF p_score >= 60 THEN
        SELECT '及格' AS result;
    ELSE
        SELECT '不及格' AS result;
    END IF;
END //

DELIMITER ;
```

调用：

```
CALL check_score(85);
```

结果：

```
+--------+
| result |
+--------+
| 及格   |
+--------+
```

再调用：

```
CALL check_score(45);
```

结果：

```
+--------+
| result |
+--------+
| 不及格 |
+--------+
```

### **5.2 IF ... ELSEIF ... ELSE**

我们进一步增加成绩等级判断：

| 成绩     | 等级  |
| ------ | --- |
| 90～100 | 优秀  |
| 80～89  | 良好  |
| 60～79  | 及格  |
| 0～59   | 不及格 |

存储过程：

```
DELIMITER //

CREATE PROCEDURE get_score_level(
    IN p_score INT
)
BEGIN
    IF p_score < 0 OR p_score > 100 THEN
        SELECT '成绩无效' AS result;

    ELSEIF p_score >= 90 THEN
        SELECT '优秀' AS result;

    ELSEIF p_score >= 80 THEN
        SELECT '良好' AS result;

    ELSEIF p_score >= 60 THEN
        SELECT '及格' AS result;

    ELSE
        SELECT '不及格' AS result;

    END IF;
END //

DELIMITER ;
```

测试：

```
CALL get_score_level(95);
CALL get_score_level(85);
CALL get_score_level(70);
CALL get_score_level(50);
CALL get_score_level(120);
```

这里有一个重要细节：

```
ELSEIF p_score >= 90 THEN
```

为什么不写：

```
ELSEIF p_score >= 80 AND p_score < 90 THEN
```

因为 IF 是从上到下依次判断的。

当程序执行到第二个条件时，前面 `p_score >= 90` 的情况已经排除了，所以只需要判断是否大于等于 80。

### **5.3 CASE 条件判断**

CASE 也可以实现多条件分支。

基本语法：

```
CASE
    WHEN 条件1 THEN
        SQL语句1;

    WHEN 条件2 THEN
        SQL语句2;

    ELSE
        SQL语句3;
END CASE;
```

示例：

```
DELIMITER //

CREATE PROCEDURE get_score_level_case(
    IN p_score INT
)
BEGIN
    CASE
        WHEN p_score < 0 OR p_score > 100 THEN
            SELECT '成绩无效' AS result;

        WHEN p_score >= 90 THEN
            SELECT '优秀' AS result;

        WHEN p_score >= 80 THEN
            SELECT '良好' AS result;

        WHEN p_score >= 60 THEN
            SELECT '及格' AS result;

        ELSE
            SELECT '不及格' AS result;
    END CASE;
END //

DELIMITER ;
```

调用：

```
CALL get_score_level_case(88);
```

结果：

```
良好
```

**IF 和 CASE 怎么选择？**

- IF：适合简单条件判断和复杂逻辑分支。
- CASE：适合多个条件分支，代码结构比较清晰。

## **六、存储过程中的循环**

如果需要重复执行某些 SQL 语句，就需要使用循环。

MySQL 存储过程主要有三种循环结构：

1. WHILE。
2. REPEAT。
3. LOOP。

这是学习存储过程流程控制的重点。

### **6.1 WHILE 循环**

基本语法：

```
WHILE 条件 DO
    SQL语句;
END WHILE;
```

它的执行特点：

**先判断条件，再执行循环体。**

只要条件成立，就一直循环。

示例：输出 1～5。

```
DELIMITER //

CREATE PROCEDURE test_while()
BEGIN
    DECLARE v_num INT DEFAULT 1;

    WHILE v_num <= 5 DO

        SELECT v_num;

        SET v_num = v_num + 1;

    END WHILE;
END //

DELIMITER ;
```

调用：

```
CALL test_while();
```

执行过程：

\| 循环次数 | v_num | 是否满足 v_num  5

END REPEAT;\
END //

DELIMITER ;

````

调用：

```sql
CALL test_repeat();
````

同样输出 1～5。

注意：

```
UNTIL v_num > 5
```

这里条件成立时，循环结束。

这与 WHILE 的判断逻辑正好相反：

- WHILE：条件成立，继续循环。
- REPEAT：条件成立，结束循环。

### **6.3 LOOP 循环**

LOOP 是一种没有内置结束条件的循环结构。

基本语法：

```
循环标签: LOOP

    SQL语句;

    IF 退出条件 THEN
        LEAVE 循环标签;
    END IF;

END LOOP;
```

这里出现两个重要关键词：

- `LEAVE`：退出指定的循环或代码块。
- `ITERATE`：跳过本次循环剩余语句，进入下一次循环。

示例：输出 1～5。

```
DELIMITER //

CREATE PROCEDURE test_loop()
BEGIN
    DECLARE v_num INT DEFAULT 1;

    my_loop: LOOP

        SELECT v_num;

        SET v_num = v_num + 1;

        IF v_num > 5 THEN
            LEAVE my_loop;
        END IF;

    END LOOP my_loop;
END //

DELIMITER ;
```

这里：

```
my_loop: LOOP
```

给循环设置了一个标签 `my_loop`。

```
LEAVE my_loop;
```

表示退出这个循环。

### **6.4 三种循环的区别**

| 循环     | 判断时机   | 结束方式       |
| ------ | ------ | ---------- |
| WHILE  | 循环前判断  | 条件不成立      |
| REPEAT | 循环后判断  | UNTIL 条件成立 |
| LOOP   | 没有内置判断 | LEAVE 主动退出 |

**三种循环的执行流程**

**WHILE**

判断条件 → 执行循环体 → 返回判断

**REPEAT**

执行循环体 → 判断 UNTIL → 不成立则继续

**LOOP**

执行循环体 → 根据需要 LEAVE 或 ITERATE

### **6.5 ITERATE 跳过本次循环**

假设我们希望输出 1～10，但跳过数字 5。

```
DELIMITER //

CREATE PROCEDURE test_iterate()
BEGIN
    DECLARE v_num INT DEFAULT 0;

    my_loop: LOOP

        SET v_num = v_num + 1;

        IF v_num > 10 THEN
            LEAVE my_loop;
        END IF;

        IF v_num = 5 THEN
            ITERATE my_loop;
        END IF;

        SELECT v_num;

    END LOOP my_loop;
END //

DELIMITER ;
```

调用：

```
CALL test_iterate();
```

输出：

```
1
2
3
4
6
7
8
9
10
```

当 `v_num = 5` 时：

```
ITERATE my_loop;
```

直接跳过后面的：

```
SELECT v_num;
```

然后进入下一轮循环。

## **七、存储过程中的游标 CURSOR**

前面学习的 SELECT INTO 有一个限制：

查询结果最多只能返回一行。

那么，如果查询返回了 100 行，我们希望逐行处理，应该怎么办？

这就需要使用游标。

**游标（CURSOR）可以理解为一个指向查询结果集的指针，让我们逐行读取查询结果。**

### **7.1 游标的基本语法**

游标通常需要四个步骤：

1. DECLARE：声明游标。
2. OPEN：打开游标。
3. FETCH：读取一行数据。
4. CLOSE：关闭游标。

基本结构：

```
DECLARE 游标名称 CURSOR FOR
SELECT 查询语句;
```

打开：

```
OPEN 游标名称;
```

读取：

```
FETCH 游标名称 INTO 变量;
```

关闭：

```
CLOSE 游标名称;
```

### **7.2 实例：逐个读取学生成绩**

假设 `scores` 表中有多名学生。

我们希望逐行读取学生姓名和成绩。

```
DELIMITER //

CREATE PROCEDURE read_scores()
BEGIN
    DECLARE v_name VARCHAR(50);
    DECLARE v_score INT;

    DECLARE done INT DEFAULT 0;

    DECLARE score_cursor CURSOR FOR
        SELECT student_name, score
        FROM scores;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN score_cursor;

    read_loop: LOOP

        FETCH score_cursor INTO v_name, v_score;

        IF done = 1 THEN
            LEAVE read_loop;
        END IF;

        SELECT v_name AS student_name,
               v_score AS score;

    END LOOP;

    CLOSE score_cursor;
END //

DELIMITER ;
```

调用：

```
CALL read_scores();
```

我们重点理解几个新知识。

**① DECLARE 游标**

```
DECLARE score_cursor CURSOR FOR
    SELECT student_name, score
    FROM scores;
```

创建一个游标，查询学生姓名和成绩。

**② OPEN 打开游标**

```
OPEN score_cursor;
```

执行游标关联的查询，准备读取结果集。

**③ FETCH 读取数据**

```
FETCH score_cursor INTO v_name, v_score;
```

每执行一次，就读取下一行，并将结果分别赋值给：

- `v_name`
- `v_score`

**④ NOT FOUND**

```
DECLARE CONTINUE HANDLER FOR NOT FOUND
    SET done = 1;
```

这是异常处理机制的一部分。

当游标读取完所有数据，再次执行 FETCH 时，就会发生 `NOT FOUND` 条件。

这时将 `done` 设置为 1。

**⑤ LEAVE 退出循环**

```
IF done = 1 THEN
    LEAVE read_loop;
END IF;
```

如果已经没有数据，就退出循环。

**⑥ CLOSE 关闭游标**

```
CLOSE score_cursor;
```

读取结束后关闭游标，释放相关资源。

### **7.3 游标声明的顺序**

这是一个容易出错的地方。

在同一个 `BEGIN ... END` 代码块中，声明顺序必须遵循：

1. 局部变量 DECLARE。
2. 条件 DECLARE CONDITION。
3. 游标 DECLARE CURSOR。
4. 处理程序 DECLARE HANDLER。
5. 可执行语句。

例如：

```
BEGIN
    DECLARE v_num INT;
    DECLARE done INT DEFAULT 0;

    DECLARE my_cursor CURSOR FOR
        SELECT id FROM scores;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN my_cursor;

    -- 其他操作
END
```

不能在 `OPEN my_cursor` 之后再声明变量或游标。

## **八、存储过程中的异常处理**

编写存储过程时，可能会遇到各种错误。

例如：

- 查询不到数据。
- 插入数据时违反唯一约束。
- 数据库操作发生异常。
- 游标读取完毕。

MySQL 提供了 `DECLARE HANDLER` 处理这些情况。

### **8.1 HANDLER 的基本语法**

```
DECLARE 处理方式 HANDLER FOR 异常条件
    执行语句;
```

其中有三个重要概念。

**① 处理方式**

| 处理方式     | 含义                         |
| -------- | -------------------------- |
| CONTINUE | 处理异常后，继续执行后续语句             |
| EXIT     | 处理异常后，退出当前 BEGIN...END 代码块 |
| UNDO     | 语法上存在，但 MySQL 不支持          |

**② 异常条件**

常见条件：

| 条件           | 含义                |
| ------------ | ----------------- |
| NOT FOUND    | 没有找到数据            |
| SQLEXCEPTION | 发生 SQL 异常         |
| SQLWARNING   | 发生 SQL 警告         |
| SQLSTATE     | 根据 SQLSTATE 状态码处理 |
| MySQL 错误码    | 根据具体错误编号处理        |

### **8.2 CONTINUE 示例**

```
DELIMITER //

CREATE PROCEDURE test_handler()
BEGIN
    DECLARE CONTINUE HANDLER FOR SQLEXCEPTION
        SELECT '发生了SQL异常' AS message;

    INSERT INTO scores (student_name, score)
    VALUES ('张三', 200);

    SELECT '程序继续执行' AS message;
END //

DELIMITER ;
```

假设成绩字段允许任意整数，那么这条插入语句可能成功，因此不能保证触发异常。

为了更直观地测试，我们可以创建一个唯一约束：

```
ALTER TABLE scores
ADD UNIQUE KEY uk_student_name (student_name);
```

然后重复插入已经存在的学生姓名：

```
CALL test_handler();
```

此时插入操作会因为唯一约束而失败，触发 `SQLEXCEPTION`。

由于使用了 `CONTINUE`，处理异常之后，程序仍然会执行后面的 SELECT。

### **8.3 EXIT 示例**

```
DELIMITER //

CREATE PROCEDURE test_exit_handler()
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
        SELECT '发生异常，退出当前代码块' AS message;

    INSERT INTO scores (student_name, score)
    VALUES ('张三', 90);

    SELECT '这条语句可能不会执行' AS message;
END //

DELIMITER ;
```

如果插入操作违反唯一约束：

- 触发异常处理程序。
- 输出异常提示。
- 退出当前 `BEGIN ... END` 代码块。
- 后面的 SELECT 不再执行。

### **8.4 SIGNAL 主动抛出异常**

除了捕获异常，我们还可以主动产生异常。

使用：

```
SIGNAL SQLSTATE '45000'
SET MESSAGE_TEXT = '自定义错误信息';
```

例如，我们要求成绩必须在 0～100 之间：

```
DELIMITER //

CREATE PROCEDURE validate_score(
    IN p_score INT
)
BEGIN
    IF p_score < 0 OR p_score > 100 THEN

        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '成绩必须在0到100之间';

    END IF;

    SELECT '成绩合法' AS message;
END //

DELIMITER ;
```

测试：

```
CALL validate_score(85);
```

正常返回：

```
成绩合法
```

测试：

```
CALL validate_score(120);
```

MySQL 返回自定义异常：

```
ERROR 1644 (45000):
成绩必须在0到100之间
```

这里要注意：`SIGNAL` 抛出异常后，后续正常语句不会继续执行，除非有适用的异常处理程序捕获它。

## **九、存储过程中的事务处理**

事务也是存储过程的重要知识。

假设我们有一张账户表：

```
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    username VARCHAR(50),
    balance DECIMAL(10,2)
);
```

插入两条数据：

```
INSERT INTO accounts
VALUES
(1, '张三', 1000),
(2, '李四', 500);
```

现在张三要给李四转账 200 元。

这个操作包含两条 SQL：

第一步：张三扣除 200 元。

```
UPDATE accounts
SET balance = balance - 200
WHERE id = 1;
```

第二步：李四增加 200 元。

```
UPDATE accounts
SET balance = balance + 200
WHERE id = 2;
```

如果第一条执行成功，第二条执行失败，就会造成数据不一致。

因此，需要使用事务。

### **9.1 事务的基本语法**

```
START TRANSACTION;

-- 执行SQL操作

COMMIT;
```

如果发生错误：

```
ROLLBACK;
```

三个关键字：

| 关键字               | 含义   |
| ----------------- | ---- |
| START TRANSACTION | 开始事务 |
| COMMIT            | 提交事务 |
| ROLLBACK          | 回滚事务 |

### **9.2 使用事务编写转账存储过程**

```
DELIMITER //

CREATE PROCEDURE transfer_money(
    IN p_from_id INT,
    IN p_to_id INT,
    IN p_amount DECIMAL(10,2)
)
BEGIN

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    IF p_amount <= 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '转账金额必须大于0';
    END IF;

    START TRANSACTION;

    UPDATE accounts
    SET balance = balance - p_amount
    WHERE id = p_from_id
      AND balance >= p_amount;

    IF ROW_COUNT() = 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '账户不存在或余额不足';
    END IF;

    UPDATE accounts
    SET balance = balance + p_amount
    WHERE id = p_to_id;

    IF ROW_COUNT() = 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '收款账户不存在';
    END IF;

    COMMIT;

END //

DELIMITER ;
```

调用：

```
CALL transfer_money(1, 2, 200);
```

查询结果：

```
SELECT * FROM accounts;
```

预期结果：

| id | username | balance |
| -- | -------- | ------- |
| 1  | 张三       | 800.00  |
| 2  | 李四       | 700.00  |

如果发生异常：

```
ROLLBACK;
```

就会撤销当前事务中尚未提交的修改。

这里还有两个值得掌握的知识点：

**① ROW_COUNT()**

```
ROW_COUNT()
```

返回上一条 SQL 语句影响的行数。

例如：

```
UPDATE accounts
SET balance = balance - 200
WHERE id = 1;
```

如果成功修改了一行，`ROW_COUNT()` 通常返回 1。

如果没有修改任何行，则返回 0。

**② RESIGNAL**

```
RESIGNAL;
```

表示重新抛出当前捕获到的异常。

这样调用者也能知道存储过程执行失败，而不是仅仅在存储过程内部处理后就隐藏错误。

实际开发中还需要注意：

- 账户表应使用支持事务的 InnoDB 引擎。
- 转账时应考虑并发操作，避免两个事务同时修改同一账户造成余额问题。
- 账户扣款和收款应当在同一个事务内。
- 实际金融业务还需要处理死锁、重试和幂等性等问题。

## **十、存储过程中的嵌套代码块**

前面经常看到：

```
BEGIN
    ...
END
```

实际上，MySQL 允许在存储过程中嵌套多个代码块。

例如：

```
DELIMITER //

CREATE PROCEDURE test_nested()
BEGIN

    DECLARE v_num INT DEFAULT 10;

    BEGIN

        DECLARE v_score INT DEFAULT 85;

        SELECT v_score;

    END;

    SELECT v_num;

END //

DELIMITER ;
```

这里有两个代码块：

- 外层 BEGIN...END。
- 内层 BEGIN...END。

内层可以声明自己的局部变量。

内层代码块结束后，内层变量的作用范围也结束了。

例如，下面这段代码是错误的：

```
BEGIN

    BEGIN
        DECLARE v_score INT DEFAULT 85;
    END;

    SELECT v_score;

END
```

因为 `v_score` 只在内层代码块中有效。

这个知识在编写复杂的存储过程时非常有用。

## **十一、存储过程和存储函数的区别**

学习存储过程时，通常还会接触另一个概念：存储函数（Stored Function）。

两者都可以将 SQL 逻辑保存到数据库中，但它们的用途不同。

| 对比项目  | 存储过程             | 存储函数            |
| ----- | ---------------- | --------------- |
| 创建关键字 | CREATE PROCEDURE | CREATE FUNCTION |
| 调用方式  | CALL             | SELECT 或表达式     |
| 返回值   | 可通过 OUT 参数等返回    | 必须通过 RETURN 返回  |
| 参数模式  | IN、OUT、INOUT     | 只能使用 IN         |
| 主要用途  | 完成一系列业务操作        | 计算并返回一个值        |

例如，创建一个计算平方的存储函数：

```
DELIMITER //

CREATE FUNCTION calculate_square(
    p_num INT
)
RETURNS INT
DETERMINISTIC
BEGIN

    RETURN p_num * p_num;

END //

DELIMITER ;
```

调用：

```
SELECT calculate_square(5);
```

结果：

```
25
```

这里：

```
RETURNS INT
```

表示函数返回整数。

```
RETURN p_num * p_num;
```

表示返回计算结果。

```
DETERMINISTIC
```

表示相同的输入参数会产生相同的返回结果。

需要注意：存储函数的创建还受到 MySQL 二进制日志及相关权限配置的影响。

## **十二、综合实战：根据成绩自动更新成绩等级**

前面已经学习了：

- 创建存储过程。
- IN 输入参数。
- OUT 输出参数。
- DECLARE 声明变量。
- SELECT INTO 查询赋值。
- IF 条件判断。
- UPDATE 修改数据。

现在把这些知识组合起来，完成一个实际案例。

### **12.1 创建成绩表**

```
CREATE TABLE student_scores (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_name VARCHAR(50),
    score INT,
    grade VARCHAR(20)
);
```

插入测试数据：

```
INSERT INTO student_scores
(student_name, score)
VALUES
('张三', 95),
('李四', 85),
('王五', 70),
('赵六', 45);
```

### **12.2 创建存储过程**

需求：

传入学生 ID，查询成绩，根据成绩自动计算等级，并更新数据库。

等级规则：

| 成绩     | 等级  |
| ------ | --- |
| 90～100 | 优秀  |
| 80～89  | 良好  |
| 60～79  | 及格  |
| 0～59   | 不及格 |

存储过程：

```
DELIMITER //

CREATE PROCEDURE update_student_grade(
    IN p_student_id INT,
    OUT p_grade VARCHAR(20)
)
BEGIN

    DECLARE v_score INT;

    SELECT score
    INTO v_score
    FROM student_scores
    WHERE id = p_student_id;

    IF v_score >= 90 THEN

        SET p_grade = '优秀';

    ELSEIF v_score >= 80 THEN

        SET p_grade = '良好';

    ELSEIF v_score >= 60 THEN

        SET p_grade = '及格';

    ELSE

        SET p_grade = '不及格';

    END IF;

    UPDATE student_scores
    SET grade = p_grade
    WHERE id = p_student_id;

END //

DELIMITER ;
```

这里为了突出流程控制，暂时假设传入的学生 ID 一定存在，正式使用时还应处理查询不到学生的情况。

### **12.3 调用存储过程**

```
CALL update_student_grade(1, @grade);
```

查看输出参数：

```
SELECT @grade;
```

结果：

```
优秀
```

查看数据库：

```
SELECT * FROM student_scores;
```

张三的等级已经更新为优秀。

这就是一个完整的存储过程应用。

# **十三、MySQL 存储过程知识体系总结**

学到这里，我们可以把存储过程涉及的主要语法整理成一张知识地图。

## **MySQL 存储过程知识体系**

**CREATE PROCEDURE**

创建存储过程

**基础语法**

BEGIN / END

DELIMITER

CALL

DROP

**变量与参数**

DECLARE / SET

SELECT INTO

IN / OUT / INOUT

**流程控制**

IF / ELSEIF

CASE

WHILE / REPEAT / LOOP

LEAVE / ITERATE

**高级功能**

CURSOR

HANDLER

SIGNAL / RESIGNAL

事务处理

**综合应用**

查询、插入、更新、删除、批量处理、事务业务

## **十四、动手练习：检验是否真正掌握**

建议不要只看代码，而是亲自在 MySQL 中创建存储过程、调用并观察执行结果。

**存储过程练习题**

0/5 已作答

**第 1 题**

基础

编写一个存储过程，传入学生姓名，查询并返回该学生的成绩。

查看参考思路

**第 2 题**

基础

编写一个存储过程，传入成绩，通过 OUT 参数返回成绩等级。

查看参考思路

**第 3 题**

进阶

编写一个存储过程，将 1～100 之间所有偶数累加，并返回累加结果。

查看参考思路

**第 4 题**

进阶

编写一个存储过程，逐行读取成绩表中的学生姓名和成绩，并输出成绩大于等于 90 分的学生。

查看参考思路

**第 5 题**

综合

编写一个转账存储过程，要求余额不足时回滚，转账失败时返回异常。

查看参考思路

## **十五、建议的学习顺序**

如果是为了真正掌握 MySQL 存储过程，而不只是记住语法，我建议按下面的顺序学习：

| 阶段   | 学习内容              | 掌握目标     |
| ---- | ----------------- | -------- |
| 第一阶段 | 创建、调用、删除          | 独立创建存储过程 |
| 第二阶段 | 变量、IN、OUT、INOUT   | 掌握参数传递   |
| 第三阶段 | IF、CASE           | 编写条件判断   |
| 第四阶段 | WHILE、REPEAT、LOOP | 编写循环程序   |
| 第五阶段 | 游标 CURSOR         | 逐行处理查询结果 |
| 第六阶段 | HANDLER、SIGNAL    | 掌握异常处理   |
| 第七阶段 | 事务                | 编写完整业务逻辑 |

**我的建议：先不要急着背游标和异常处理。**

先把前三个阶段练熟，尤其是 `IN`、`OUT`、`DECLARE`、`SET`、`SELECT INTO` 和 `IF`。这些是绝大多数基础存储过程的核心。

接下来可以围绕你正在学习的数据库管理知识，采用一个小案例逐步开发：**学生成绩管理存储过程**，从查询成绩、判断等级，到批量更新、事务处理，每一步都编写代码并实际运行验证。


## 存储过程是不是函数？

不完全是。**存储过程（Stored Procedure）和函数（Function）是两种不同的数据库对象，但它们都可以理解为封装起来、能够重复使用的程序代码。**

你可以先这样理解：

- 存储过程：更像一个可以执行一系列操作的程序。
- 存储函数：更像一个接收参数、计算并返回结果的函数。

## **一、通过一个例子理解**

假设我们要计算一个数字的平方。

**1. 使用存储过程**

```
DELIMITER //

CREATE PROCEDURE calculate_square(
    IN p_num INT,
    OUT p_result INT
)
BEGIN
    SET p_result = p_num * p_num;
END //

DELIMITER ;
```

调用：

```
CALL calculate_square(5, @result);

SELECT @result;
```

结果：

```
25
```

注意：存储过程通过 `OUT` 参数返回结果。

**2. 使用存储函数**

```
DELIMITER //

CREATE FUNCTION calculate_square_func(
    p_num INT
)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN p_num * p_num;
END //

DELIMITER ;
```

调用：

```
SELECT calculate_square_func(5);
```

结果：

```
25
```

这里直接使用 `RETURN` 返回结果。

## **二、存储过程和函数的区别**

| 对比项目    | 存储过程         | 存储函数     |
| ------- | ------------ | -------- |
| 创建关键字   | PROCEDURE    | FUNCTION |
| 调用方式    | CALL         | SELECT   |
| 返回结果    | OUT 参数、结果集等  | RETURN   |
| 参数类型    | IN、OUT、INOUT | 只能 IN    |
| 是否必须返回值 | 不必须          | 必须       |
| 主要用途    | 执行业务操作       | 计算并返回结果  |

## **三、用生活中的例子理解**

假设你经营一家餐厅：

**存储过程：完成一道菜**

顾客下单 → 准备食材 → 烹饪 → 装盘 → 上菜。

它可以执行一系列操作，不一定只返回一个数值。

**存储函数：计算菜品价格**

输入菜品数量和单价 → 计算总价 → 返回总价。

它主要负责计算，并返回一个结果。

## **四、最重要的一个区别**

看下面两种调用方式：

```
-- 调用存储过程
CALL calculate_square(5, @result);

-- 调用存储函数
SELECT calculate_square_func(5);
```

记住：

**存储过程使用 CALL 调用，存储函数可以在 SQL 表达式中使用。**

不过，两者并不是完全互斥的。存储过程可以调用存储函数，存储函数也可以调用其他函数。

**学习建议：** 先掌握存储过程，再学习存储函数。因为存储过程涉及变量、参数、条件判断、循环、游标、事务和异常处理，能够帮助你建立完整的数据库程序设计思维。