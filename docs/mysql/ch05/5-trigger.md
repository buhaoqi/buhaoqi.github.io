---
title: 触发器
description: 介绍触发器的基本概念、作用与使用原则，触发器的分类（BEFORE/AFTER、INSERT/UPDATE/DELETE），以及创建、删除和应用方法。
keywords: [MySQL, 触发器, TRIGGER, BEFORE, AFTER, INSERT, UPDATE, DELETE, NEW, OLD, 对口升学]
sidebar_label: 5.5 触发器
sidebar_position: 5
slug: /mysql/ch05/5-trigger
tags: [MySQL, 第五章, 数据库对象管理, 对口升学]
---

## 知识点

四要素：触发时间、触发地点、触发事件、触发程序体

通过一个完整案例，逐步掌握触发器的创建、执行、修改、查看和删除。

这次我们以一个**学生成绩管理系统**为例，模拟学校管理学生成绩的场景。

最终实现以下功能：

1. 新增学生成绩时，自动记录操作日志。
2. 修改学生成绩时，自动记录修改前后的成绩。
3. 删除学生成绩时，自动保存被删除的成绩信息。
4. 在修改成绩之前，自动检查成绩是否合法。
5. 学会创建、查看和删除触发器。

通过这个案例，你不仅能学会触发器的 SQL 语法，还能真正理解触发器为什么存在、什么时候使用。

### **一、什么是触发器？**

触发器（Trigger）是 MySQL 中的一种特殊数据库对象。

**当指定的数据操作事件发生时，MySQL 会自动执行预先定义好的 SQL 语句。**

例如：

假设学生成绩表中有一条记录：

| 学生姓名 | 课程名称    | 成绩 |
| -------- | ----------- | ---- |
| 张三     | MySQL数据库 | 85   |

现在老师将张三的成绩从 85 分修改为 95 分。

我们希望数据库自动完成两件事情：

- 将成绩修改为 95 分。
- 自动记录修改前的成绩 85 分和修改后的成绩 95 分。

如果没有触发器，就需要程序员在业务代码中手动编写记录日志的 SQL。

如果使用触发器，只要执行 UPDATE，MySQL 就会自动记录日志。

**触发器的工作过程**

**执行 UPDATE 语句**

将张三的成绩从 85 修改为 95

**自动触发 AFTER UPDATE**

MySQL 自动执行触发器中的 SQL

**自动写入成绩日志表**

修改前： **85**

修改后： **95**

### **二、准备案例数据**

首先创建数据库：

```sql
CREATE DATABASE school_trigger_db;

USE school_trigger_db;
```

我们准备三张数据表。

#### **第一步：创建学生表**

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    gender CHAR(2),
    age INT
);
```

插入测试数据：

```sql
INSERT INTO students (name, gender, age)
VALUES
('张三', '男', 18),
('李四', '女', 19),
('王五', '男', 20);
```

查询：

```sql
SELECT * FROM students;
```

结果：

| id   | name | gender | age  |
| ---- | ---- | ------ | ---- |
| 1    | 张三 | 男     | 18   |
| 2    | 李四 | 女     | 19   |
| 3    | 王五 | 男     | 20   |

#### **第二步：创建课程表**

```sql
CREATE TABLE courses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_name VARCHAR(50) NOT NULL
);
```

插入数据：

```sql
INSERT INTO courses (course_name)
VALUES
('MySQL数据库'),
('Python程序设计'),
('计算机基础');
```

#### **第三步：创建成绩表**

```sql
CREATE TABLE scores (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    score DECIMAL(5,2),

    FOREIGN KEY (student_id)
        REFERENCES students(id),

    FOREIGN KEY (course_id)
        REFERENCES courses(id)
);
```

插入成绩：

```sql
INSERT INTO scores (student_id, course_id, score)
VALUES
(1, 1, 85),
(1, 2, 90),
(2, 1, 88),
(2, 3, 92),
(3, 2, 78),
(3, 3, 95);
```

查询：

```sql
SELECT * FROM scores;
```

目前，我们已经准备好学生、课程和成绩三张表。

### **三、认识触发器的六种类型**

在动手创建触发器之前，先认识它的分类。

触发器有两个分类维度：

**1. 按触发时机分类**

| 类型   | 含义               |
| ------ | ------------------ |
| BEFORE | 在数据操作之前触发 |
| AFTER  | 在数据操作之后触发 |

**2. 按触发事件分类**

| 类型   | 含义           |
| ------ | -------------- |
| INSERT | 插入数据时触发 |
| UPDATE | 修改数据时触发 |
| DELETE | 删除数据时触发 |

两个维度组合，就得到六种触发器：

| 触发器类型    | 触发时机     |
| ------------- | ------------ |
| BEFORE INSERT | 插入数据之前 |
| AFTER INSERT  | 插入数据之后 |
| BEFORE UPDATE | 修改数据之前 |
| AFTER UPDATE  | 修改数据之后 |
| BEFORE DELETE | 删除数据之前 |
| AFTER DELETE  | 删除数据之后 |

记忆方法：

- BEFORE：先触发，再执行数据操作。
- AFTER：先执行数据操作，再触发。

**注意：MySQL 使用行级触发器，即 FOR EACH ROW。每影响一行数据，触发器就执行一次。**

### **四、第一项实战：BEFORE INSERT**

**实战 1** ：插入成绩之前，自动检查成绩是否合法。



#### **1. 需求分析**

学生成绩必须在 0～100 分之间。

如果有人试图插入 120 分或者 -10 分的成绩，我们希望数据库拒绝这次操作。

#### **2. 创建触发器**

```sql
DELIMITER //

CREATE TRIGGER before_score_insert
BEFORE INSERT ON scores
FOR EACH ROW
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        SET NEW.score = 0;
    END IF;
END //
DELIMITER ;
```

逐行理解：

| 代码                    | 作用                      |
| ----------------------- | ------------------------- |
| DELIMITER //            | 将语句结束符临时改为 `//` |
| CREATE TRIGGER          | 创建触发器                |
| before_score_insert     | 触发器名称                |
| BEFORE INSERT           | 插入之前触发              |
| ON scores               | 关联 scores 表            |
| FOR EACH ROW            | 每插入一行执行一次        |
| NEW.score               | 获取即将插入的成绩        |
| IF                      | 判断成绩是否合法          |
| END IF                  | 结束条件判断              |

MySQL 触发器里，`FOR EACH ROW` 不是只有它，但**在标准 MySQL（InnoDB）里你实际能用的就这一个**。

语法上触发器的触发粒度分两类：
1. **`FOR EACH ROW`**：行级触发器。每修改一行，触发器执行一次，MySQL 唯一支持的。
2. **`FOR EACH STATEMENT`**：语句级触发器。一条 SQL 不管改多少行，只触发一次。
   - MySQL **不支持**这个写法，写上去会报错；PostgreSQL、Oracle 等数据库才有。

补充考点：
- MySQL 触发器定义必须写 `FOR EACH ROW`，不能省略，也没有别的可选粒度；
- 后面跟 `BEFORE / AFTER INSERT / UPDATE / DELETE`，这些是触发时机和事件，不是用来替换 `FOR EACH ROW` 的选项。

简答版：MySQL 触发器仅支持 `FOR EACH ROW`（行级），不支持语句级 `FOR EACH STATEMENT`。

需要我出一道判断题给学生吗？

这里使用了一个重要关键字：`NEW`。

`NEW.score` 表示即将插入的新成绩。

#### **3. 测试触发器**

先测试合法成绩：

```sql
INSERT INTO scores (student_id, course_id, score)
VALUES (1, 3, 95);
```

预期成功

再测试非法成绩：

```sql
INSERT INTO scores (student_id, course_id, score)
VALUES (1, 3, 120);
```

预期失败

MySQL 会返回类似错误：

```sql
ERROR 1644 (45000):
成绩必须在0到100之间
```

这说明触发器成功阻止了非法数据进入数据库。

注意：这里选择的是拒绝非法数据，而不是自动修改成绩。这样可以避免把错误数据悄悄改成另一个数值。

### **五、第二项实战：AFTER INSERT**

实战 2 ：新增成绩之后，自动记录操作日志。

#### **1. 创建成绩操作日志表**

每次新增成绩，我们都希望记录：

- 成绩记录 ID。
- 学生 ID。
- 课程 ID。
- 新增的成绩。
- 操作类型。
- 操作时间。

创建日志表：

```sql
CREATE TABLE score_logs (
    id INT PRIMARY KEY AUTO_INCREMENT,
    score_id INT,
    student_id INT,
    course_id INT,
    old_score DECIMAL(5,2),
    new_score DECIMAL(5,2),
    operation VARCHAR(20),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

其中：

- `old_score`：修改前的成绩。
- `new_score`：修改后的成绩。
- `operation`：记录操作类型。

#### **2. 创建 AFTER INSERT 触发器**

```sql
DELIMITER //

CREATE TRIGGER after_score_insert
AFTER INSERT ON scores
FOR EACH ROW
BEGIN
    INSERT INTO score_logs (
        score_id,
        student_id,
        course_id,
        new_score,
        operation
    )
    VALUES (
        NEW.id,
        NEW.student_id,
        NEW.course_id,
        NEW.score,
        'INSERT'
    );
END //

DELIMITER ;
```

这里重点理解：

```sql
AFTER INSERT ON scores
```

表示向 scores 表插入数据之后，自动执行触发器。

```sql
NEW.id
NEW.student_id
NEW.course_id
NEW.score
```

表示获取刚刚插入的那条成绩记录中的数据。

#### **3. 测试触发器**

执行：

```sql
INSERT INTO scores (student_id, course_id, score)
VALUES (2, 2, 96);
```

然后查询日志表：

```sql
SELECT * FROM score_logs;
```

结果示例：

| id   | score_id | student_id | course_id | new_score | operation |
| ---- | -------- | ---------- | --------- | --------- | --------- |
| 1    | 8        | 2          | 2         | 96        | INSERT    |

我们只执行了一条 INSERT 语句，却自动向另一张表插入了一条日志。

这就是触发器的自动执行机制。

### **六、第三项实战：BEFORE UPDATE**



实战 3：修改成绩之前，自动检查成绩是否合法。



#### **1. 需求分析**

现在老师想修改学生成绩。

例如：

张三的 MySQL 成绩原来是 85 分，现在想修改成 95 分。

但是，如果有人把成绩修改为 150 分，就应该拒绝这次修改。

#### **2. 创建触发器**

```sql
DELIMITER //

CREATE TRIGGER before_score_update
BEFORE UPDATE ON scores
FOR EACH ROW
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '成绩必须在0到100之间';
    END IF;
END //

DELIMITER ;
```

这段代码与 BEFORE INSERT 非常相似。

区别在于：

```sql
BEFORE UPDATE ON scores
```

表示在修改成绩之前触发。

#### **3. 测试触发器**

先测试合法修改：

```sql
UPDATE scores
SET score = 95
WHERE student_id = 1
AND course_id = 1;
```

执行成功。

再测试非法修改：

```sql
UPDATE scores
SET score = 150
WHERE student_id = 1
AND course_id = 1;
```

执行失败，MySQL 返回成绩不合法的错误。

#### **4. 理解 OLD 和 NEW**

这里我们需要认识两个非常重要的关键字：

- `OLD`：表示修改之前的数据。
- `NEW`：表示修改之后的新数据。

例如：

```sql
UPDATE scores
SET score = 95
WHERE id = 1;
```

假设原来的成绩是 85 分：

| 表达式    | 值   | 含义             |
| --------- | ---- | ---------------- |
| OLD.score | 85   | 修改之前的成绩   |
| NEW.score | 95   | 准备修改成的成绩 |

注意：

在 BEFORE UPDATE 触发器中，可以使用：

```sql
SET NEW.score = 100;
```

修改即将写入的新成绩。

而 OLD 是原始数据，只能读取，不能修改。

### **七、第四项实战：AFTER UPDATE**



实战 4：修改成绩之后，自动记录修改前后的成绩。

这是本案例最重要的一个实战。

#### **1. 需求分析**

假设老师修改了张三的成绩：

- 原成绩：85 分。
- 新成绩：95 分。

我们希望自动记录：

| 学生ID | 修改前成绩 | 修改后成绩 | 操作   |
| ------ | ---------- | ---------- | ------ |
| 1      | 85         | 95         | UPDATE |

#### **2. 创建触发器**

```sql
DELIMITER //

CREATE TRIGGER after_score_update
AFTER UPDATE ON scores
FOR EACH ROW
BEGIN
    IF OLD.score <> NEW.score THEN
        INSERT INTO score_logs (
            score_id,
            student_id,
            course_id,
            old_score,
            new_score,
            operation
        )
        VALUES (
            OLD.id,
            NEW.student_id,
            NEW.course_id,
            OLD.score,
            NEW.score,
            'UPDATE'
        );
    END IF;
END //

DELIMITER ;
```

逐步理解：

**第一步：判断成绩是否发生变化。**

```sql
IF OLD.score <> NEW.score THEN
```

如果新旧成绩不相等，就说明成绩发生了变化。

**第二步：向日志表插入记录。**

```sql
INSERT INTO score_logs (...)
VALUES (...);
```

将原成绩和新成绩保存下来。

**第三步：结束条件判断。**

```sql
END IF;
```

#### **3. 测试触发器**

先查询张三原来的成绩：

```sql
SELECT * FROM scores
WHERE student_id = 1
AND course_id = 1;
```

假设成绩为 85 分。

执行修改：

```sql
UPDATE scores
SET score = 95
WHERE student_id = 1
AND course_id = 1;
```

查看日志：

```sql
SELECT * FROM score_logs
WHERE operation = 'UPDATE';
```

预期结果：

| score_id | student_id | old_score | new_score | operation |
| -------- | ---------- | --------- | --------- | --------- |
| 1        | 1          | 85        | 95        | UPDATE    |

这样就实现了成绩修改历史记录功能。

注意：如果 UPDATE 语句将成绩设置为原来的值，触发器仍然会执行，但因为 OLD.score 等于 NEW.score，所以不会插入日志。

### **八、第五项实战：BEFORE DELETE**



实战 5：删除成绩之前，自动备份原始成绩。



#### **1. 需求分析**

假设老师误删了一条学生成绩。

为了避免数据丢失，我们希望在删除之前，先把原始数据保存到历史记录表。

#### **2. 创建成绩备份表**

```sql
CREATE TABLE deleted_scores (
    id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    score DECIMAL(5,2),
    deleted_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### **3. 创建 BEFORE DELETE 触发器**

```sql
DELIMITER //

CREATE TRIGGER before_score_delete
BEFORE DELETE ON scores
FOR EACH ROW
BEGIN
    INSERT INTO deleted_scores (
        id,
        student_id,
        course_id,
        score
    )
    VALUES (
        OLD.id,
        OLD.student_id,
        OLD.course_id,
        OLD.score
    );
END //

DELIMITER ;
```

重点：

```sql
BEFORE DELETE ON scores
```

表示删除成绩之前触发。

```sql
OLD.id
OLD.student_id
OLD.course_id
OLD.score
```

表示读取即将被删除的原始数据。

为什么这里使用 OLD？

因为 DELETE 操作只有 OLD，没有 NEW。

#### **4. 测试触发器**

删除一条成绩：

```sql
DELETE FROM scores
WHERE student_id = 3
AND course_id = 2;
```

查询备份表：

```sql
SELECT * FROM deleted_scores;
```

预期结果：

| id   | student_id | course_id | score |
| ---- | ---------- | --------- | ----- |
| 5    | 3          | 2         | 78    |

原始成绩虽然已经从 scores 表中删除，但是在删除之前，触发器已经将其保存到了 deleted_scores 表。

### **九、第六项实战：AFTER DELETE**



实战 6：删除成绩之后，自动记录删除日志。



前面我们已经学习了 BEFORE DELETE，它是在删除之前执行备份。

现在我们学习 AFTER DELETE。

#### **1. 创建触发器**

```sql
DELIMITER //

CREATE TRIGGER after_score_delete
AFTER DELETE ON scores
FOR EACH ROW
BEGIN
    INSERT INTO score_logs (
        score_id,
        student_id,
        course_id,
        old_score,
        operation
    )
    VALUES (
        OLD.id,
        OLD.student_id,
        OLD.course_id,
        OLD.score,
        'DELETE'
    );
END //

DELIMITER ;
```

#### **2. 测试触发器**

执行：

```
DELETE FROM scores
WHERE student_id = 2
AND course_id = 3;
```

查询日志：

```
SELECT * FROM score_logs
WHERE operation = 'DELETE';
```

预期结果：

| score_id | student_id | course_id | old_score | operation |
| -------- | ---------- | --------- | --------- | --------- |
| 4        | 2          | 3         | 92        | DELETE    |

删除成绩之后，系统自动记录了被删除的数据。

#### **3. 对比 BEFORE DELETE 和 AFTER DELETE**

| 对比项目 | BEFORE DELETE | AFTER DELETE   |
| -------- | ------------- | -------------- |
| 执行时机 | 删除之前      | 删除之后       |
| OLD      | 可以使用      | 可以使用       |
| NEW      | 不可使用      | 不可使用       |
| 典型用途 | 删除前备份    | 删除后记录日志 |

两种触发器都能读取被删除的数据，但执行时机不同。

### **十、OLD 和 NEW 的使用规则总结**

这是触发器最重要的考试知识点，建议重点记忆。

| 触发事件 | OLD      | NEW      |
| -------- | -------- | -------- |
| INSERT   | 不可使用 | 可以使用 |
| UPDATE   | 可以使用 | 可以使用 |
| DELETE   | 可以使用 | 不可使用 |

记忆口诀：

> 插入只有 NEW，删除只有 OLD，修改 OLD 和 NEW 都有。

再看一个完整对照：

| 触发器        | OLD.score            | NEW.score      |
| ------------- | -------------------- | -------------- |
| BEFORE INSERT | 不可用               | 即将插入的成绩 |
| AFTER INSERT  | 不可用               | 已插入的成绩   |
| BEFORE UPDATE | 原来的成绩           | 即将修改的成绩 |
| AFTER UPDATE  | 修改前的成绩         | 修改后的成绩   |
| BEFORE DELETE | 即将删除的成绩       | 不可用         |
| AFTER DELETE  | 已删除记录的原始成绩 | 不可用         |

注意：OLD 和 NEW 是触发器中访问数据行的特殊引用，不是普通变量。

### **十一、触发器的查看、修改和删除**

掌握了创建和使用，接下来学习触发器的管理操作。

#### **1. 查看当前数据库中的所有触发器**

```
SHOW TRIGGERS;
```

如果只想查看 scores 表上的触发器：

```
SHOW TRIGGERS LIKE 'scores';
```

#### **2. 查看触发器的详细定义**

```
SHOW CREATE TRIGGER after_score_update;
```

可以查看触发器的完整 SQL 定义。

#### **3. 修改触发器**

MySQL 没有通用的 `ALTER TRIGGER` 语法用于直接修改触发器定义。

通常采用删除旧触发器，再重新创建的方式。

例如：

```
-- 删除原来的触发器
DROP TRIGGER after_score_update;
```

然后重新执行 CREATE TRIGGER 创建新的触发器。

#### **4. 删除触发器**

基本语法：

```
DROP TRIGGER 触发器名称;
```

例如：

```
DROP TRIGGER after_score_insert;
```

如果触发器可能不存在，可以使用：

```
DROP TRIGGER IF EXISTS after_score_insert;
```

#### **5. 查看数据库中的触发器信息**

还可以查询系统数据库：

```
SELECT
    TRIGGER_NAME,
    EVENT_MANIPULATION,
    EVENT_OBJECT_TABLE,
    ACTION_TIMING
FROM INFORMATION_SCHEMA.TRIGGERS
WHERE TRIGGER_SCHEMA = DATABASE();
```

字段含义：

| 字段               | 含义         |
| ------------------ | ------------ |
| TRIGGER_NAME       | 触发器名称   |
| EVENT_MANIPULATION | 触发事件     |
| EVENT_OBJECT_TABLE | 关联的数据表 |
| ACTION_TIMING      | 触发时机     |

### **十二、触发器使用中的注意事项**

实际开发和考试中，还需要掌握以下知识点。

#### **1. MySQL 触发器是行级触发器**

创建触发器时必须使用：

```
FOR EACH ROW
```

例如：

```
UPDATE scores
SET score = 90
WHERE student_id = 1;
```

如果这条 UPDATE 语句修改了 3 行记录，那么对应的 UPDATE 触发器就会执行 3 次。

#### **2. TRUNCATE 不会触发 DELETE 触发器**

下面两条 SQL 有区别：

```
DELETE FROM scores;
```

会逐行删除记录，因此会触发 DELETE 触发器。

```
TRUNCATE TABLE scores;
```

不会触发 DELETE 触发器。

#### **3. 触发器不能主动结束事务**

触发器中不能使用：

```
COMMIT;
ROLLBACK;
```

触发器的操作与触发它的 SQL 语句处于同一个事务中。

例如，AFTER UPDATE 触发器写入日志失败，对于 InnoDB 表，触发它的 UPDATE 语句也会失败，相关修改会回滚。

#### **4. 不能通过触发器修改正在被触发操作使用的表**

例如：

在 scores 表的 AFTER UPDATE 触发器中，再次执行：

```
UPDATE scores
SET score = 100;
```

会产生错误。

MySQL 不允许触发器修改正在被调用它的语句使用的表。

#### **5. 触发器不能替代所有业务逻辑**

触发器适合处理：

- 数据校验。
- 操作日志。
- 数据备份。
- 简单的数据维护。

但复杂的业务流程，例如订单支付、用户权限管理、课程购买等，仍然应该主要由后端程序处理。

### **十三、触发器六种类型对照表**

将前面的六个实战放在一起，方便复习。

| 类型          | 触发时机 | 典型应用           |
| ------------- | -------- | ------------------ |
| BEFORE INSERT | 插入之前 | 检查成绩是否合法   |
| AFTER INSERT  | 插入之后 | 记录新增日志       |
| BEFORE UPDATE | 修改之前 | 检查修改后的成绩   |
| AFTER UPDATE  | 修改之后 | 记录修改前后的成绩 |
| BEFORE DELETE | 删除之前 | 备份被删除的数据   |
| AFTER DELETE  | 删除之后 | 记录删除日志       |

### **十四、课后实操练习**

建议按照下面的顺序，在 MySQL 命令行或者 Navicat 中亲自操作。

**触发器实操任务清单**

0/11

**1****.** **创建学生表、课程表和成绩表**

CREATE TABLE、FOREIGN KEY

**2****.** **创建成绩日志表和成绩备份表**

CREATE TABLE

**3****.** **创建 BEFORE INSERT 触发器**

检查成绩是否合法

**4****.** **测试插入合法成绩和非法成绩**

INSERT、SIGNAL

**5****.** **创建 AFTER INSERT 触发器**

自动记录新增日志

**6****.** **创建 BEFORE UPDATE 触发器**

修改前检查成绩

**7****.** **创建 AFTER UPDATE 触发器**

记录 OLD 和 NEW

**8****.** **创建 BEFORE DELETE 触发器**

删除前备份数据

**9****.** **创建 AFTER DELETE 触发器**

删除后记录日志

**10****.** **查看六种触发器**

SHOW TRIGGERS

**11****.** **删除一个触发器**

DROP TRIGGER

重置练习进度

### **十五、知识检测：5 道练习题**

**触发器知识检测**

0/5 已作答

**1****.** **MySQL 触发器中，哪个关键字表示数据修改之前的旧值？**

A. NEW

B. OLD

C. BEFORE

D. AFTER

**2****.** **执行 INSERT 操作时，触发器可以使用哪个特殊关键字？**

A. OLD

B. NEW

C. OLD 和 NEW 都可以

D. 都不可以

**3****.** **如果要在修改成绩之前检查成绩是否超过 100 分，应该使用哪种触发器？**

A. AFTER INSERT

B. BEFORE UPDATE

C. AFTER DELETE

D. BEFORE DELETE

**4****.** **FOR EACH ROW 表示什么？**

A. 每执行一条 SQL 语句触发一次

B. 每影响一行数据触发一次

C. 每个数据库触发一次

D. 每张表触发一次

**5****.** **下面哪条语句不会触发 DELETE 触发器？**

A. DELETE FROM scores

B. DELETE FROM scores WHERE id=1

C. TRUNCATE TABLE scores

D. DELETE FROM scores WHERE `score<60`

提交答案

### **十六、最终知识框架**

#### **MySQL 触发器知识体系**

**触发器 Trigger**

指定数据操作发生时自动执行

**触发时机**

- BEFORE
- AFTER

**触发事件**

- INSERT
- UPDATE
- DELETE

**特殊关键字**

- OLD
- NEW

**管理操作**

- CREATE TRIGGER
- SHOW TRIGGERS
- DROP TRIGGER

**建议：** 触发器这部分不要一开始就背六种语法。真正理解六种触发器的区别，而不只是记住六个 SQL 语法。先理解「新增、修改、删除」三个事件，再理解「之前、之后」两个时机，最后通过 OLD 和 NEW 分析数据变化。



官方参考：[MySQL 8.4 官方文档：Using Triggers](https://dev.mysql.com/doc/refman/8.4/en/triggers.html?utm_source=chatgpt.com)。

## 触发器语法

**创建**：

```sql
CREATE TRIGGER 触发器名
{BEFORE | AFTER} {INSERT | UPDATE | DELETE}
ON 表名
FOR EACH ROW
BEGIN
    -- 触发器体
END;
```

> `FOR EACH ROW` 表示**行级触发**，即每影响一行就执行一次触发器体（MySQL 仅支持行级触发）。

**示例 1**：插入学生时自动记录日志

```sql
DELIMITER //
CREATE TRIGGER tri_stu_insert AFTER INSERT ON students
FOR EACH ROW
BEGIN
    INSERT INTO stu_log (sno, action, log_time)
    VALUES (NEW.sno, 'INSERT', NOW());
END //
DELIMITER ;
```

**示例 2**：删除学生前备份到历史表

```sql
DELIMITER //
CREATE TRIGGER tri_stu_delete BEFORE DELETE ON students
FOR EACH ROW
BEGIN
    INSERT INTO stu_history (sno, sname)
    VALUES (OLD.sno, OLD.sname);
END //
DELIMITER ;
```

**查看触发器**：

```sql
SHOW TRIGGERS;

SHOW TRIGGERS LIKE 'scores';

SHOW CREATE TRIGGER 触发器名;
SELECT * FROM information_schema.TRIGGERS;
```

**删除触发器**：

```sql
DROP TRIGGER [IF EXISTS] [数据库名.]触发器名;
```

> 删除表时，该表上的触发器也会被自动删除。

## 考点提示

- 高频考点：触发器的六个类型组合（BEFORE/AFTER × INSERT/UPDATE/DELETE）；`NEW` 与 `OLD` 的含义。
- 易错点：`INSERT` 触发器中只有 `NEW`，`DELETE` 触发器中只有 `OLD`，`UPDATE` 两者都有。
- 触发器是**自动执行**的，不能用 `CALL` 调用；`FOR EACH ROW` 表示行级触发。



## **MySQL 中 DELIMITER $$ 的含义详解**

在学习 MySQL 存储过程、函数和触发器时，经常会看到这样的代码：

```
DELIMITER $$

CREATE PROCEDURE test_proc()
BEGIN
    SELECT 'Hello MySQL';
END $$

DELIMITER ;
```

很多初学者会疑惑：

- `DELIMITER` 是什么？
- `$$` 又代表什么？
- 为什么创建存储过程时需要修改分隔符？
- 为什么最后还要执行 `DELIMITER ;`？

今天我们通过实例，一步一步理解。

## **一、首先理解：什么是 SQL 语句结束符？**

在 MySQL 中，我们通常使用分号 `;` 表示一条 SQL 语句结束。

例如：

```
SELECT * FROM students;
```

MySQL 客户端看到分号，就知道这条 SQL 语句已经输入完成，可以发送给服务器执行。

再看两条 SQL：

```
SELECT * FROM students;

SELECT * FROM courses;
```

这里的两个分号分别表示两条 SQL 语句结束。

**普通 SQL 语句的执行过程**

`SELECT * FROM students;`

遇到分号 ;

语句结束

MySQL 客户端提交 SQL

这套规则对于普通 SQL 语句没有任何问题。

但是，当我们编写存储过程或者触发器时，就会出现一个问题。

## **二、为什么创建存储过程需要修改分隔符？**

我们先看一个存储过程：

```
CREATE PROCEDURE test_proc()
BEGIN
    SELECT 'Hello MySQL';
    SELECT 'Hello Trigger';
END;
```

你可能觉得这段代码没有问题。

但是，如果在 MySQL 命令行客户端中直接输入这段代码，会发生什么？

问题出在这里：

```
SELECT 'Hello MySQL';
```

MySQL 客户端看到第一个分号 `;`，就可能认为整条 SQL 已经结束了。

于是它会提前提交：

```
CREATE PROCEDURE test_proc()
BEGIN
    SELECT 'Hello MySQL';
```

这显然不是完整的存储过程定义。

后面的：

```
SELECT 'Hello Trigger';
END;
```

也会被当作其他独立输入的内容，导致语法错误。

**问题的根源：存储过程内部也使用分号结束 SQL 语句，而 MySQL 客户端又使用分号判断整个 SQL 输入是否结束。**

两者发生了冲突。

## **三、DELIMITER $$ 到底是什么意思？**

`DELIMITER` 是 MySQL 客户端提供的一个命令，用于修改语句结束符。

例如：

```
DELIMITER $$
```

它的意思是：

**将当前客户端识别的语句结束符，从默认的分号&#x20;**`;`**&#x20;修改为双美元符号&#x20;**`$$`**。**

注意：

`$$` 只是我们自定义的结束符，并没有特殊的 SQL 语法含义。

你也可以使用其他符号，例如：

```
DELIMITER //
```

或者：

```
DELIMITER //
```

它们都可以实现相同的目的。

### **1. 使用 DELIMITER $$ 创建存储过程**

正确写法：

```
DELIMITER $$

CREATE PROCEDURE test_proc()
BEGIN
    SELECT 'Hello MySQL';
    SELECT 'Hello Trigger';
END $$

DELIMITER ;
```

现在逐步理解。

**第一步：修改结束符。**

```
DELIMITER $$
```

告诉 MySQL 客户端：

以后遇到 `$$` 才表示整条输入结束。

**第二步：编写存储过程。**

```
CREATE PROCEDURE test_proc()
BEGIN
    SELECT 'Hello MySQL';
    SELECT 'Hello Trigger';
END $$
```

此时：

- 第一个分号：结束存储过程内部的第一条 SELECT。
- 第二个分号：结束存储过程内部的第二条 SELECT。
- `END $$`：结束整个 CREATE PROCEDURE 定义。

客户端不会因为遇到内部的分号而提前提交。

**第三步：恢复默认结束符。**

```
DELIMITER ;
```

将结束符恢复为默认的分号。

这样以后就可以正常执行普通 SQL 语句了。

## **四、用图理解 DELIMITER $$ 的工作原理**

## **修改前与修改后**

**默认状态**

结束符

;

`SELECT 1;`

客户端认为输入结束

**执行 DELIMITER $$ 之后**

结束符

$$

`SELECT 1;`

分号不再结束整段输入，只是存储过程内部的 SQL 结束符。

`END $$`

客户端遇到 $$，才提交完整定义。

**执行 DELIMITER ; 之后**

结束符

;

恢复正常 SQL 输入模式。

这里需要特别注意：

`DELIMITER` 是 MySQL 命令行客户端的命令，不是发送给 MySQL 服务器执行的 SQL 语句。

因此，不能把它当作普通 SQL 语句写进程序的 SQL 执行接口中。

## **五、触发器中为什么也要使用 DELIMITER $$？**

你之前学习了 MySQL 触发器，我们再用触发器举一个例子。

需求：新增学生时，自动向日志表插入一条记录。

```
DELIMITER $$

CREATE TRIGGER after_student_insert
AFTER INSERT ON students
FOR EACH ROW
BEGIN
    INSERT INTO student_logs (
        student_id,
        operation
    )
    VALUES (
        NEW.id,
        '新增学生'
    );
END $$

DELIMITER ;
```

这里为什么需要修改分隔符？

因为触发器内部有一条 INSERT 语句：

```
INSERT INTO student_logs (...)
VALUES (...);
```

它使用分号结束。

如果不修改分隔符，在 MySQL 命令行客户端中输入时，就可能在这个分号处提前结束整个触发器定义。

所以需要：

```
DELIMITER $$
```

让客户端一直等到 `END $$` 才提交完整的触发器定义。

## **六、DELIMITER 常见写法对比**

除了 `$$`，还有其他写法。

| 写法             | 含义        |
| -------------- | --------- |
| `DELIMITER ;`  | 使用默认分号    |
| `DELIMITER $$` | 使用双美元符号   |
| `DELIMITER //` | 使用双斜杠     |
| `DELIMITER //` | 同样可以使用双斜杠 |

实际开发中，最常见的是：

```
DELIMITER $$
```

和：

```
DELIMITER //
```

两种没有本质区别，选择一种即可。

## **七、DELIMITER 使用中的注意事项**

### **1. DELIMITER 不需要写在存储过程内部**

正确：

```
DELIMITER $$

CREATE PROCEDURE test()
BEGIN
    SELECT 1;
END $$

DELIMITER ;
```

错误：

```
CREATE PROCEDURE test()
BEGIN
    DELIMITER $$
    SELECT 1;
END;
```

因为 DELIMITER 是客户端命令，不属于存储过程内部的 SQL 语法。

### **2. 创建完成后，建议恢复默认分隔符**

```
DELIMITER ;
```

避免后续普通 SQL 语句无法按照预期结束。

### **3. 不同客户端对 DELIMITER 的支持不同**

- MySQL 命令行客户端：支持。
- MySQL Workbench：支持在 SQL 脚本中使用。
- Navicat：通常会自动处理存储过程和触发器的定义，也支持相关脚本分隔符设置，具体取决于执行方式。
- Python、Java 等程序通过数据库驱动执行 SQL：通常不使用 DELIMITER，而是将完整的 CREATE PROCEDURE 或 CREATE TRIGGER 定义作为一条 SQL 发送。

## **八、知识总结**

## **DELIMITER 核心知识**

**1. 默认分隔符**

`;`

普通 SQL 语句默认使用分号结束。

**2. 修改分隔符**

`DELIMITER $$`

将客户端识别的结束符修改为 `$$`。

**3. 为什么修改？**

存储过程、函数、触发器内部包含多条 SQL 语句，内部也需要使用分号。

**4. 恢复默认分隔符**

`DELIMITER ;`

恢复普通 SQL 语句的结束规则。

## **九、课堂小测试**

**DELIMITER 知识检测**

0/5 已作答

**1. MySQL 默认使用什么符号作为语句结束符？**

A. $$

B. //

C. ;

D. #

**2. DELIMITER $$ 的作用是什么？**

A. 创建一个名为 $$ 的变量

B. 修改客户端识别的语句结束符为 $$

C. 告诉服务器创建存储过程

D. 结束当前数据库连接

**3. 存储过程内部的 SELECT 语句通常使用什么结束？**

A. $$

B. ;

C. //

D. END

**4. 执行完存储过程定义后，通常使用什么命令恢复默认分隔符？**

A. DELIMITER $$

B. DELIMITER //

C. DELIMITER ;

D. RESET DELIMITER

**5. DELIMITER 是什么类型的命令？**

A. 普通 SQL 语句

B. MySQL 客户端命令

C. 存储过程

D. 触发器

提交答案

**最后用一句话记住：**

`DELIMITER $$` 并不是让 MySQL 服务器改变 SQL 语法，而是告诉 MySQL 客户端：**暂时不要把分号当作整段 SQL 的结束标志，等遇到&#x20;**`$$`**&#x20;再提交完整语句。**

这就是它在存储过程、函数和触发器中经常出现的原因。



## new

在 MySQL 触发器中，`NEW` 是一个**特殊关键字（伪记录）**，用于引用即将插入或更新的数据行中的字段值。

你可以把它理解为：**NEW 代表新数据行。**

### **1. NEW\.score 是什么意思？**

例如，你之前创建的触发器：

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

假设执行：

```
INSERT INTO scores (student_id, score)
VALUES (1, 120);
```

此时：

- `NEW.student_id` 表示即将插入的新记录中的 student_id。
- `NEW.score` 表示即将插入的新记录中的 score。
- `NEW.score = 120`，所以触发器判断条件成立。
- `SET NEW.score = 0`，将新记录的成绩修改为 0。

最终数据库存储的是 0。

### **2. NEW 和 OLD 有什么区别？**

MySQL 触发器中有两个重要的特殊关键字：

| 关键字 | 含义   | 使用场景          |
| --- | ---- | ------------- |
| NEW | 新数据行 | INSERT、UPDATE |
| OLD | 原数据行 | UPDATE、DELETE |

例如，更新成绩：

```
UPDATE scores
SET score = 90
WHERE id = 1;
```

在 UPDATE 触发器中：

- `OLD.score`：修改之前的成绩。
- `NEW.score`：修改之后准备保存的成绩。

### **3. 不同操作中 NEW 和 OLD 的使用**

| 触发器事件         | NEW  | OLD  |
| ------------- | ---- | ---- |
| BEFORE INSERT | 可以使用 | 不可用  |
| AFTER INSERT  | 可以使用 | 不可用  |
| BEFORE UPDATE | 可以使用 | 可以使用 |
| AFTER UPDATE  | 可以使用 | 可以使用 |
| BEFORE DELETE | 不可用  | 可以使用 |
| AFTER DELETE  | 不可用  | 可以使用 |

### **4. 特别注意**

在 MySQL 中：

- `BEFORE INSERT` 和 `BEFORE UPDATE` 中，可以通过 `SET NEW.字段名 = 值` 修改即将保存的数据。
- `AFTER INSERT` 和 `AFTER UPDATE` 中，不能再通过 `SET NEW` 修改数据。

**记忆技巧：**

- `NEW`：新值，修改后准备保存的值。
- `OLD`：旧值，修改前已经存在的值。

这两个关键字是 MySQL 触发器中非常重要的知识点。


## BEGIN 和 END

在 MySQL 触发器中，`BEGIN` 和 `END` 用于**标记一组 SQL 语句的开始和结束**，可以理解为程序设计语言中的代码块。

你可以把它们理解为：`BEGIN` 开始执行一段程序，`END` 表示这段程序结束。

### **1. BEGIN 和 END 分别是什么意思？**

看一下你的触发器代码：

```
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        SET NEW.score = 0;
    END IF;
END //
```

这里有两组 BEGIN 和 END：

**第一组：**

```
BEGIN
    ...
END
```

表示触发器的主体程序块。

也就是说，触发器被触发后，需要执行的 SQL 语句都写在这个代码块里面。

**第二组：**

```
IF ... THEN
    ...
END IF;
```

表示 IF 条件判断语句的开始和结束。

当条件成立时，执行 THEN 后面的语句。

### **2. 用流程图理解**

**BEGIN**

触发器程序开始

**IF 条件判断**

NEW\.score 小于 0 或大于 100？

是

SET NEW\.score = 0

否

不修改成绩

**END IF**

条件判断结束

**END**

触发器程序结束

### **3. 为什么有两个 END？**

因为它们结束的是不同的结构：

| 关键字    | 作用       |
| ------ | -------- |
| BEGIN  | 开始触发器程序块 |
| END    | 结束触发器程序块 |
| IF     | 开始条件判断   |
| END IF | 结束条件判断   |

注意：`END IF` 必须写在 `END` 之前，因为 IF 是里面的小代码块，BEGIN 是外面的大代码块。

### **4. BEGIN 和 END 是必须的吗？**

如果触发器只有一条简单 SQL 语句，可以不使用 `BEGIN ... END`。

例如：

```
CREATE TRIGGER test_trigger
BEFORE INSERT ON scores
FOR EACH ROW
SET NEW.score = 0;
```

但是，如果需要使用 IF、多个 SQL 语句等复合逻辑，就需要使用 `BEGIN ... END`。

**教学记忆：**

- `BEGIN ... END`：界定复合语句块。
- `IF ... END IF`：界定条件判断结构。
- `DELIMITER //`：临时修改 MySQL 客户端的语句结束符，方便完整输入触发器定义。

这三个知识点建议放在一起讲解，学生比较容易理解 MySQL 触发器的语法结构。