---
title: 事件
description: 介绍事件与事件调度器的基本概念、作用，事件的创建、修改、删除操作，以及事件调度器的启用与定时执行事件的应用。
keywords: [MySQL, 事件, EVENT, 事件调度器, event_scheduler, CREATE EVENT, ALTER EVENT, DROP EVENT, 定时任务, 对口升学]
sidebar_label: 5.6 事件
sidebar_position: 6
slug: /mysql/ch05/6-event
tags: [MySQL, 第五章, 数据库对象管理, 对口升学]
---



## 知识点

### 5.6.1 事件的基本概念

**事件（Event）**是 MySQL 在指定时间点或按一定时间周期**自动执行**的数据库对象，类似于操作系统中的定时任务（Linux 的 crontab、Windows 的计划任务）。

- 事件由**事件调度器（Event Scheduler）**这个后台线程负责管理和执行；
- 事件存储在数据库中，由服务器自动触发，不需要外部程序；
- 事件执行的是一条或多条 SQL 语句。

**事件调度器**：

```sql
-- 查看事件调度器状态
SHOW VARIABLES LIKE 'event_scheduler';

-- 启用
SET GLOBAL event_scheduler = ON;   -- 或 1

-- 关闭
SET GLOBAL event_scheduler = OFF;  -- 或 0
```

也可在配置文件中设置 `event_scheduler=ON`，使服务器启动时自动开启。

**事件的作用**：

1. 定时清理过期数据；
2. 定期汇总、统计并生成报表数据；
3. 定时同步、备份数据；
4. 周期性维护任务（如优化表）。

### 5.6.2 事件的操作

**创建事件**：

```sql
CREATE EVENT [IF NOT EXISTS] 事件名
ON SCHEDULE 调度规则
[ON COMPLETION [NOT] PRESERVE]
[ENABLE | DISABLE]
DO 事件体;
```

**调度规则**：

- `AT 时间点`：在某一时刻**执行一次**；
- `EVERY 时间间隔 [STARTS 开始时间] [ENDS 结束时间]`：按周期重复执行。

**示例 1**：一次性事件

```sql
CREATE EVENT evt_once
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 HOUR
DO INSERT INTO logs (msg, create_time) VALUES ('定时提醒', NOW());
```

**示例 2**：周期性事件（每天凌晨 2 点清理）

```sql
CREATE EVENT evt_clean
ON SCHEDULE EVERY 1 DAY STARTS '2026-11-29 02:00:00'
DO DELETE FROM logs WHERE create_time < DATE_SUB(NOW(), INTERVAL 30 DAY);
```

**示例 3**：带 BEGIN...END 的多语句事件

```sql
DELIMITER //
CREATE EVENT evt_stat
ON SCHEDULE EVERY 1 DAY
DO
BEGIN
    DELETE FROM daily_report WHERE report_date = CURDATE();
    INSERT INTO daily_report SELECT CURDATE(), COUNT(*) FROM students;
END //
DELIMITER ;
```

> `ON COMPLETION PRESERVE` 表示事件执行完后**保留**定义（默认执行完即删除，即 `NOT PRESERVE`）。

**修改事件**：

```sql
ALTER EVENT 事件名
ON SCHEDULE EVERY 2 DAY
ENABLE;    -- 或 DISABLE（禁用）
```

**删除事件**：

```sql
DROP EVENT [IF EXISTS] [数据库名.]事件名;
```

**查看事件**：

```sql
SHOW EVENTS;
SHOW CREATE EVENT 事件名;
SELECT * FROM information_schema.EVENTS;
```

## 考点提示

- 高频考点：事件是**定时自动执行**的数据库对象，由**事件调度器**管理；`ON SCHEDULE AT`（一次）与 `EVERY`（周期）的区别。
- 易错点：即使创建了事件，若 `event_scheduler = OFF`，事件也不会执行——常考判断题。
- 语法要点：`CREATE EVENT` / `ALTER EVENT` / `DROP EVENT`，`DO` 后跟事件体。


这次我们继续按照上次学习 MySQL 触发器的方式，采用**概念讲解 → 语法拆解 → 完整示例 → 实际执行 → 结果验证 → 动手练习**的顺序，逐步掌握 MySQL 的 Event（事件）。

我们继续沿用上次的考试成绩管理场景，例如：

- `scores`：学生成绩表。
- `score_logs`：成绩操作日志表。
- `students`：学生信息表。

这样，你学完 Event 后，就能把 MySQL 的触发器、存储过程和事件串联起来。

## **一、先理解：MySQL Event 是什么？**

MySQL Event，中文叫**事件**，可以理解为数据库内部的定时任务。

它可以按照指定的时间，自动执行 SQL 语句或存储过程。

例如：

| 业务需求       | Event 可以做什么 |
| ---------- | ----------- |
| 每天凌晨 2 点   | 清理过期日志      |
| 每天晚上 12 点  | 统计当天成绩      |
| 每月 1 日     | 生成上个月的成绩报表  |
| 每隔 5 分钟    | 检查需要处理的数据   |
| 每年 1 月 1 日 | 创建新一年的考试数据  |

### **1. Event 和 Trigger 有什么区别？**

这是首先需要理解的地方。

上次我们学习了 Trigger（触发器），它和 Event 都能自动执行 SQL，但触发条件完全不同。

| 对比       | Trigger 触发器          | Event 事件 |
| -------- | -------------------- | -------- |
| 触发方式     | 数据表发生指定操作            | 到达指定时间   |
| 触发条件     | INSERT、UPDATE、DELETE | 定时或周期性   |
| 是否需要人为操作 | 不需要                  | 不需要      |
| 是否可以定期执行 | 不可以直接定期执行            | 可以       |
| 典型用途     | 记录成绩修改日志             | 定期清理过期数据 |

举个例子：

**Trigger：**

当有人向 `scores` 表插入一条成绩时，自动向 `score_logs` 表写入日志。

```
INSERT INTO scores (student_id, course_id, score)
VALUES (1, 101, 90);
```

插入操作发生，触发器自动执行。

**Event：**

每天凌晨 2 点，自动删除 30 天以前的日志。

不需要有人操作数据库，只要时间到了，事件就会自动执行（前提是事件调度器已开启）。

记住一句话：

- Trigger：发生了某件事，就执行。
- Event：到了某个时间，就执行。

## **二、创建 Event 之前，先开启事件调度器**

这里有一个非常重要的知识点。

**创建了 Event，不代表它一定会执行。**

MySQL 有一个专门负责管理和执行事件的调度器，叫做 Event Scheduler（事件调度器）。

可以这样理解：

- Event：我们创建的定时任务。
- Event Scheduler：负责检查时间并执行任务的调度器。

### **1. 查看事件调度器状态**

执行：

```
SHOW VARIABLES LIKE 'event_scheduler';
```

可能得到：

```
+-----------------+-------+
| Variable_name   | Value |
+-----------------+-------+
| event_scheduler | OFF   |
+-----------------+-------+
```

这里：

- `ON`：事件调度器已开启。
- `OFF`：事件调度器已关闭。

如果显示 `OFF`，执行：

```
SET GLOBAL event_scheduler = ON;
```

然后重新检查：

```
SHOW VARIABLES LIKE 'event_scheduler';
```

如果显示 `ON`，说明开启成功。

注意：

`SET GLOBAL` 修改的是当前 MySQL 服务运行期间的全局设置。服务器重启后是否仍然开启，取决于 MySQL 的配置文件。

如果希望重启后也自动开启，可以在 MySQL 配置文件的 `[mysqld]` 部分添加：

```
event_scheduler=ON
```

然后重启 MySQL 服务。

官方参考：[MySQL Event Scheduler Configuration](https://dev.mysql.com/doc/refman/8.4/en/events-configuration.html?ff=nopfpls\&utm_source=chatgpt.com)。

## **三、掌握 CREATE EVENT 的基本语法**

这是本节最重要的语法。

```
CREATE EVENT 事件名称
ON SCHEDULE 时间安排
DO
    要执行的SQL语句;
```

我们逐个拆解。

| 关键字            | 含义       |
| -------------- | -------- |
| `CREATE EVENT` | 创建事件     |
| 事件名称           | 给事件起一个名字 |
| `ON SCHEDULE`  | 设置执行时间   |
| `DO`           | 指定要执行的操作 |

其中，`ON SCHEDULE` 有两种核心方式：

**第一种：AT，一次性执行。**

例如：10 分钟后执行一次。

```
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 10 MINUTE
```

**第二种：EVERY，周期性执行。**

例如：每隔 1 天执行一次。

```
ON SCHEDULE EVERY 1 DAY
```

记住：

- `AT`：执行一次。
- `EVERY`：重复执行。

这是 MySQL Event 最核心的两个时间调度方式。

[image](https://www.google.com/s2/favicons?domain=https://dev.mysql.com\&sz=32)

MySQL开发者专区+1



## **四、实战一：创建一个一次性 Event**

我们先不急着做复杂的定时任务。

先实现一个简单的功能：

**5 分钟后，自动向成绩日志表插入一条测试记录。**

假设 `score_logs` 表有以下字段：

```
id
score_id
student_id
course_id
new_score
operation
created_at
```

### **1. 创建一次性事件**

```
CREATE EVENT event_test_once
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 5 MINUTE
DO
    INSERT INTO score_logs (
        score_id,
        student_id,
        course_id,
        new_score,
        operation
    )
    VALUES (
        999,
        1,
        101,
        95,
        'EVENT'
    );
```

我们逐句理解。

**第一句：**

```
CREATE EVENT event_test_once
```

创建一个名为 `event_test_once` 的事件。

**第二句：**

```
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 5 MINUTE
```

含义：

- `CURRENT_TIMESTAMP`：当前日期和时间。
- `INTERVAL 5 MINUTE`：增加 5 分钟。
- `AT`：在指定时间执行一次。

例如当前时间是：

```
2026-12-13 21:00:00
```

那么事件将在：

```
2026-12-13 21:05:00
```

左右执行。

**第三句：**

```
DO
    INSERT INTO ...
```

表示到达指定时间后，自动执行 INSERT 操作。

### **2. 验证执行结果**

创建成功后，可以立即查询：

```
SELECT *
FROM score_logs
WHERE operation = 'EVENT';
```

刚创建时，可能没有记录。

5 分钟后，再执行一次：

```
SELECT *
FROM score_logs
WHERE operation = 'EVENT';
```

如果出现我们插入的测试数据，说明 Event 已经成功执行。

注意：这个事件默认执行一次后就会被自动删除。MySQL 也提供 `ON COMPLETION PRESERVE`，可以让一次性事件执行后继续保留定义，方便查看。

[image](https://www.google.com/s2/favicons?domain=https://dev.mysql.com\&sz=32)

MySQL开发者专区+1



## **五、实战二：创建一个周期性 Event**

掌握了一次性事件，我们继续学习更常用的周期性事件。

业务需求：

**每隔 1 分钟，自动向成绩日志表插入一条记录。**

### **1. 创建周期性事件**

```
CREATE EVENT event_test_repeat
ON SCHEDULE EVERY 1 MINUTE
DO
    INSERT INTO score_logs (
        score_id,
        student_id,
        course_id,
        new_score,
        operation
    )
    VALUES (
        999,
        1,
        101,
        95,
        'EVENT'
    );
```

这段代码和上面的代码非常相似。

唯一重要的区别是：

```
ON SCHEDULE EVERY 1 MINUTE
```

它表示每隔 1 分钟执行一次。

例如：

| 时间    | 执行情况 |
| ----- | ---- |
| 21:00 | 执行   |
| 21:01 | 执行   |
| 21:02 | 执行   |
| 21:03 | 执行   |
| 21:04 | 执行   |

这里要注意：事件执行时间可能有少量延迟，不应把它当成精确到秒的实时任务。

### **2. 增加开始时间和结束时间**

EVERY 还可以配合 `STARTS` 和 `ENDS` 使用。

例如：

```
CREATE EVENT event_limited
ON SCHEDULE
    EVERY 1 MINUTE
    STARTS CURRENT_TIMESTAMP + INTERVAL 1 MINUTE
    ENDS CURRENT_TIMESTAMP + INTERVAL 10 MINUTE
DO
    INSERT INTO score_logs (
        score_id,
        student_id,
        course_id,
        new_score,
        operation
    )
    VALUES (999, 1, 101, 95, 'EVENT');
```

分别理解：

| 语法               | 含义      |
| ---------------- | ------- |
| `EVERY 1 MINUTE` | 每分钟执行一次 |
| `STARTS`         | 指定开始时间  |
| `ENDS`           | 指定结束时间  |

这就相当于给定时任务设置了一个有效期。

[image](https://www.google.com/s2/favicons?domain=https://dev.mysql.com\&sz=32)

MySQL开发者专区+1

## **六、Event 的管理操作**

Event 创建之后，我们还需要知道如何查看、修改、暂停和删除。

这部分非常重要，实际开发中经常使用。

### **1. 查看当前数据库的所有 Event**

```
SHOW EVENTS;
```

也可以指定数据库：

```
SHOW EVENTS FROM buhaoqidb;
```

如果想查看某个事件的完整创建语句：

```
SHOW CREATE EVENT event_test_repeat;
```

### **2. 暂停 Event**

例如，我们不想让 `event_test_repeat` 继续执行：

```
ALTER EVENT event_test_repeat DISABLE;
```

这只是暂停，不会删除事件。

### **3. 重新启用 Event**

```
ALTER EVENT event_test_repeat ENABLE;
```

重新启用后，事件恢复按照原来的调度规则执行。

### **4. 修改 Event**

例如，将执行频率从每分钟修改为每小时：

```
ALTER EVENT event_test_repeat
ON SCHEDULE EVERY 1 HOUR;
```

### **5. 删除 Event**

```
DROP EVENT event_test_repeat;
```

如果不确定事件是否存在，可以使用：

```
DROP EVENT IF EXISTS event_test_repeat;
```

整理一下：

| 操作   | SQL                       |
| ---- | ------------------------- |
| 查看   | `SHOW EVENTS`             |
| 查看定义 | `SHOW CREATE EVENT`       |
| 暂停   | `ALTER EVENT ... DISABLE` |
| 启用   | `ALTER EVENT ... ENABLE`  |
| 修改   | `ALTER EVENT`             |
| 删除   | `DROP EVENT`              |

官方参考：[MySQL Event Syntax](https://dev.mysql.com/doc/refman/8.0/en/events-syntax.html?utm_source=chatgpt.com)。

## **七、进阶：Event 可以调用存储过程吗？**

答案是：可以。

这也是实际开发中非常推荐的一种组合方式。

例如，我们希望每天凌晨 2 点清理 30 天以前的成绩日志。

可以先创建一个存储过程：

```
DELIMITER //

CREATE PROCEDURE clean_old_score_logs()
BEGIN
    DELETE FROM score_logs
    WHERE created_at < NOW() - INTERVAL 30 DAY;
END //

DELIMITER ;
```

这个存储过程负责完成数据清理。

然后创建 Event：

```
CREATE EVENT event_clean_score_logs
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_DATE + INTERVAL 1 DAY + INTERVAL 2 HOUR
DO
    CALL clean_old_score_logs();
```

这样就实现了：

每天凌晨 2 点，MySQL 自动调用存储过程，清理 30 天以前的成绩日志。

这里涉及三个知识点：

- 存储过程：负责具体业务逻辑。
- Event：负责安排执行时间。
- `CALL`：负责调用存储过程。

这种设计可以让定时任务和业务逻辑分离，后期维护更加方便。

另外，如果 Event 中需要执行多条 SQL，也可以使用 `BEGIN ... END`，和我们上次学习触发器时的写法类似。此时需要使用 `DELIMITER` 修改语句结束符。

[image](https://www.google.com/s2/favicons?domain=https://dev.mysql.com\&sz=32)

MySQL开发者专区+1



## **八、你需要掌握的核心知识点**

到这里，我们已经学习了 MySQL Event 的基本用法。

建议把下面这张表保存下来：

| 知识点    | 语法                         |
| ------ | -------------------------- |
| 创建事件   | `CREATE EVENT`             |
| 一次性执行  | `ON SCHEDULE AT`           |
| 周期性执行  | `ON SCHEDULE EVERY`        |
| 设置开始时间 | `STARTS`                   |
| 设置结束时间 | `ENDS`                     |
| 执行 SQL | `DO`                       |
| 调用存储过程 | `DO CALL procedure_name()` |
| 查看事件   | `SHOW EVENTS`              |
| 修改事件   | `ALTER EVENT`              |
| 暂停事件   | `DISABLE`                  |
| 启用事件   | `ENABLE`                   |
| 删除事件   | `DROP EVENT`               |

## **九、动手练习：检验你是否真正掌握了 Event**

我们先做三道练习，不急着学习更复杂的内容。

**MySQL Event 基础测验**

3 道题

**1. 如果希望 MySQL 在 10 分钟后自动执行一次 UPDATE，应该使用哪个关键字？**

EVERY

AT

STARTS

ENDS

**2. 如果希望每隔 1 小时执行一次 SQL，应该怎么写？**

ON SCHEDULE AT 1 HOUR

ON SCHEDULE EVERY 1 HOUR

ON SCHEDULE STARTS 1 HOUR

ON SCHEDULE ENDS 1 HOUR

**3. 创建了 Event，但是它一直没有执行，最应该先检查什么？**

是否创建了 Trigger

是否开启 event_scheduler

是否创建了存储过程

是否执行了 DELIMITER

提交答案

## **十、接下来的学习安排**

我建议我们不要一次性把所有语法灌输给你，而是按照实际开发顺序继续。

1. **第一阶段：** 掌握 Event 基础语法（本节）。
2. **第二阶段：** 使用 `BEGIN ... END` 编写包含多条 SQL 的事件。
3. **第三阶段：** 掌握 `INTERVAL`、`STARTS`、`ENDS` 的时间计算。
4. **第四阶段：** 使用 Event + 存储过程，实现自动统计成绩。
5. **第五阶段：** 掌握 Event 的调试、查看和常见问题。

**我的建议：** 下一步我们实际操作 MySQL，创建一个每隔 1 分钟自动执行的 Event，观察数据库中的数据变化，再学习如何暂停和删除它。

这样你就不仅知道语法，还能真正理解 MySQL 的事件调度机制。