---
title: 任务一 数据类型
description: 算法与程序设计《C#》项目三 C#的语言基础 任务一 数据类型知识点总结。介绍C#值类型（整数类型8种、实数类型3种、字符类型、布尔类型、结构类型、枚举类型）和引用类型（object、string），以及类型转换（隐式转换、显式转换、Parse方法、Convert类、装箱与拆箱）。
keywords: [C#, 数据类型, 值类型, 引用类型, 整数类型, sbyte, byte, short, int, long, float, double, decimal, char, bool, 结构类型, struct, 枚举类型, enum, object, string, 类型转换, 隐式转换, 显式转换, Parse, Convert, 装箱, 拆箱, 对口升学]
sidebar_label: 任务一 数据类型
sidebar_position: 1
slug: /csharp/proj3/task1-data-types
tags: [C#, 项目三, 任务一, 对口升学]
---

## 一、数据类型分类

C#中的数据类型分为引用类型和值类型，其划分依据是数据类型中的存储内容。值类型是直接存储值，引用类型存储的是对值的引用。

```
C# 数据类型
├── 值类型
│   ├── 简单类型
│   │   ├── 整数类型
│   │   ├── 实数类型
│   │   ├── 字符类型
│   │   └── 布尔类型
│   └── 复杂类型
│       ├── 结构类型
│       └── 枚举类型
└── 引用类型
    ├── 类（对象类型、字符串类型）
    ├── 接口
    ├── 委托
    └── 数组
```

## 二、值类型

### 1.整数类型有哪8种？

| 类型标识符 | 说明 | 占用位数 | 取值范围 |
|---|---|---|---|
| sbyte | 带符号字节型 | 8 | `-2^7` ~ `2^7-1` |
| byte | 无符号字节型 | 8 | `0` ~ `2^8-1` |
| short | 带符号短型 | 16 | `-2^15` ~ `2^15-1` |
| ushort | 无符号短型 | 16 | `0` ~ `2^16-1` |
| int | 带符号整型 | 32 | `-2^31` ~ `2^31-1` |
| uint | 无符号整型 | 32 | `0` ~ `2^32-1` |
| long | 带符号长整型 | 64 | `-2^63` ~ `2^63-1` |
| ulong | 无符号长整型 | 64 | `0` ~ `2^64-1` |

> 所占的二进制位数越多，表示的数值的取值范围越大。

### 2.实数类型有哪3种？

| 类型标识符 | 说明 | 占用位数 | 精度 | 取值范围 |
|---|---|---|---|---|
| float | 单精度浮点数 | 32 | 6~7位数字 | `±(1.5×10^-45 ~ 3.4×10^38)` |
| double | 双精度浮点数 | 64 | 15~16位数字 | `±(5.0×10^-324 ~ 1.7×10^308)` |
| decimal | 固定精度的浮点数 | 128 | 28~29位数字 | `±(1.0×10^-28 ~ 7.9×10^28)` |

- 一般情况下，包含小数点的数值默认为double类型
- 数值后添加 `f` 或 `F` 强制指定为float类型
- 数值后添加 `m` 或 `M` 强制指定为decimal类型

```csharp
float theMySum = 9.27f;
decimal myMoney = 1.12m;
```

decimal类型非常适合金融和货币方面的计算。
>
> 实数，简单说就是数轴上所有点对应的数。它把我们平时用的各种数统一起来，包括：
> 
> - 有理数：整数（如 -3、0、5）、分数（如 1/2、-3/4）、有限小数和无限循环小数（如 0.333…）
> - 无理数：无限不循环小数，如 √2 ≈ 1.414…、π ≈ 3.14159…
> 
> 所以实数集 = 有理数 + 无理数，通常记作 ℝ。实数与虚数合起来构成复数。
>
> 一句话总结：实数就是日常生活中用来度量长度、重量、时间等连续量的那类数，是数轴上所有点的总称。
> 
> 整数是实数的一个子集，实数范围大得多。
> 整数是"一个个孤立"的数，实数是"连成一片"的数。整数只是实数轴上稀疏分布的一些点。
> "实数"和"小数"不是并列的两类数，而是数与写法的关系。但日常语境里说"小数"，通常指非整数的小数，

### 3.字符类型是什么？

字符类型主要用来存储单个字符，采用Unicode字符集表示形式，占用16位（两字节）内存空间。标识符是char。

它本质上是一个 16 位无符号整数（UTF-16 代码单元），而不是一个完整的“字符”。

```csharp
char ch1 = 'a';
```

> 注意：
> 1.char 支持递增递减（如 c++），但 char + char 或 char + int 的结果类型是 int，不会自动变回 char。需要显式转换：

```csharp
char a = 'A';
// char b = a + 1;        // 编译错误
char b = (char)(a + 1);   // 正确，得到 'B'
```

> 2.转换不对称：char 可以隐式转换为 ushort、int、uint、long、ulong、float、double、decimal 等数值类型。但反过来，没有任何类型能隐式转成 char，必须显式强转。这意味着把整数赋给 char 时，必须写 (char)65 这样的转换
> 3. 默认值是`\0`(空字符) 不是空格。

### 4.布尔类型是什么？

1. 用途：用于表示逻辑真(True)和逻辑假(False)的两个值。
2. 语法：`bool 变量名 = 值;`
3. 注意：布尔值不会发生隐式数据类型转换。bool类型不能直接转换为int类型。例如 `int a = (2 < 3)` 在C#中是不允许的。

```csharp
Console.WriteLine(True + 1);
```

### 5.简单类型的系统别名

简单类型对应的.NET Framework系统类型别名

| C#类型 | .NET Framework类型 | C#类型 | .NET Framework类型 |
|---|---|---|---|
| bool | System.Boolean | uint | System.UInt32 |
| byte | System.Byte | long | System.Int64 |
| sbyte | System.SByte | ulong | System.UInt64 |
| decimal | System.Decimal | object | System.Object |
| double | System.Double | short | System.Int16 |
| float | System.Single | ushort | System.UInt16 |
| int | System.Int32 | string | System.String |

注意：
1. 布尔值不存在隐式或显示转换。不能与整数相互转换。
2. 默认值是false
3. 任何比较表达式的结果都是布尔类型

### 6.枚举类型（enum）

什么是枚举

- **枚举**：一一列举、逐个列举。
- 枚举是一种**数据类型**。
- 本质：**给一组整数赋予有意义的名字**，形成一种新的数据类型。
- 应用场景：**经常用在分支语句（if / switch）中**，让条件判断更直观、可读性更强。

> ⚠️ 命名规范：枚举名和成员名建议使用**帕斯卡命名法**（PascalCase，每个单词首字母大写）。
> ⚠️ 定义位置：枚举要定义在**命名空间下**，不要定义在 `Main()` 方法内。



语法

```csharp
enum 枚举名
{
    成员1,
    成员2,
    成员3
}
```



基本示例

```csharp
// 定义枚举类型
enum Season // Season 为枚举名
{
    Spring = 0, // Spring 为成员
    Summer = 1,
    Autumn = 2,
    Winter = 3
}

// 使用枚举
Season jj1 = Season.Spring;
Console.WriteLine("第一个季节是{0},对应的常量值是{1}", jj1, (int)jj1);
```



枚举值的默认规则

```csharp
// C# 会自动给枚举成员分配整数值
enum Season
{
    Spring,   // 0
    Summer,   // 1
    Autumn,   // 2
    Winter    // 3
}

Console.WriteLine((int)Season.Spring); // 0
Console.WriteLine((int)Season.Summer); // 1
Console.WriteLine((int)Season.Autumn); // 2
```

也可以**不连续指定**：

```csharp
enum Level
{
    Easy = 1,
    Medium = 5,
    Hard = 10
}
```

**规则总结：**
1. `enum` 是声明枚举类型的关键字。
2. 枚举名和枚举成员推荐使用**帕斯卡命名法**。
3. 默认情况下，第 1 个枚举成员的值取 **0**，后面的每一个按 **1 递增**。
4. 如果没有指定后续成员的值，则会在前一个成员的基础上 **加 1**。



常见应用：配合 switch 判断

枚举最大的价值之一，就是让程序判断条件更加直观。枚举常在 `if` 和 `switch` 中应用。

**练习：判断用户选择的方向（Direction：Up、Down、Left、Right）**

```csharp
enum Direction
{
    Up,
    Down,
    Left,
    Right
}

Direction dir = Direction.Up;

switch (dir)
{
    case Direction.Up:
        Console.WriteLine("向上移动");
        break;

    case Direction.Down:
        Console.WriteLine("向下移动");
        break;

    case Direction.Left:
        Console.WriteLine("向左移动");
        break;

    case Direction.Right:
        Console.WriteLine("向右移动");
        break;
}
```



总结

| 知识点 | 说明 |
|---|---|
| `enum` | 定义枚举类型的关键字 |
| `Week.Monday` | 访问枚举成员的写法 |
| 默认从 0 开始 | 第 1 个成员为 0，之后逐个 +1；也可手动指定整数值 |
| `(int)` | 枚举转换成整数 |
| `ToString()` | 枚举转换成字符串 |



测试题

**1. C# 定义枚举类型使用哪个关键字？**
- class
- **enum** ✅
- struct
- int

**2. 下面枚举中，Tuesday 默认对应多少？**
```csharp
enum Week { Monday, Tuesday, Wednesday }
```
- 0
- **1** ✅
- 2
- 3

**3. 下面代码输出什么？**
```csharp
enum Color { Red = 5, Green, Blue }
Console.WriteLine((int)Color.Blue);
```
- 5
- 6
- **7** ✅
- 0

> 解析：Red=5，Green 未指定则在前一个基础上 +1 = 6，Blue = 7。

**4. 哪种写法正确？**
- Week day = Monday;
- int day = Week.Monday;
- **Week day = Week.Monday;** ✅
- Week day = "Monday";

**5. 枚举转换为字符串，常用哪个方法？**
- ToInt()
- **ToString()** ✅
- ParseInt()
- ConvertString()

---

易错点提醒

1. 枚举**不能定义在 `Main()` 方法内部**，要定义在命名空间下（类外面）。
2. 访问枚举成员必须带枚举名：`Direction.Up`，不能直接写 `Up`。
3. 枚举变量赋值时，等号右边必须是**枚举名.成员名**，不能是字符串或裸整数（除非强制转换）。
4. `(int)` 强制转换可取得枚举成员对应的整数值；`ToString()` 或直接输出可得到成员名字符串。

### 7.Struct

定义

- `struct` 是一种**自定义数据类型**，也叫**结构类型/结构体**。
- 可以理解为**轻量级的类**：存储的是**值**而非引用，通常存储在栈上。
- 作用：把多个相关数据组织在一起，形成一种新的数据类型。
- 组织结构需要：**花括号 `{}`**，成员可包括**字段、属性、构造函数、方法**。

> 核心特征：**值类型**，赋值即复制，变量的值保存在栈内存区域。

为什么使用结构体

**不使用结构体**（保存一个学生信息）：

```csharp
string name = "张三";
int age = 18;
double score = 95.5;
```

三个独立变量，100 个学生就要管理大量变量，非常麻烦。

**使用结构体**：

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;
}
```

理解为：我们自己定义了一种新的数据类型 `Student`，它由三个相关数据成员组成。定义后即可像 `int`、`string` 一样使用。

声明格式

```csharp
struct 结构类型名称
{
    [字段访问修饰符] 数据类型 字段1;
    [字段访问修饰符] 数据类型 字段2;
    ...
    [字段访问修饰符] 数据类型 字段n;
}
```

创建和使用结构体变量

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;
}

class Program
{
    static void Main()
    {
        Student stu1;              // 创建结构体变量

        stu1.name = "张三";        // 给成员赋值
        stu1.age = 18;
        stu1.score = 95.5;

        Console.WriteLine(stu1.name);   // 输出成员
        Console.WriteLine(stu1.age);
        Console.WriteLine(stu1.score);
    }
}
```

输出：

```
张三
18
95.5
```

**三个重要知识点：**
1. `struct Student`：定义结构体。
2. `Student stu1`：创建结构体变量。
3. `stu1.name`：用 **`.` 运算符**访问结构体成员。

结构体可以创建多个变量

```csharp
Student stu1;
Student stu2;
Student stu3;

stu1.name = "张三"; stu1.age = 18; stu1.score = 95;
stu2.name = "李四"; stu2.age = 19; stu2.score = 88;
stu3.name = "王五"; stu3.age = 18; stu3.score = 92;
```

三个变量属于同一种 `Student` 类型，但各自保存独立的数据。

结构体可以包含方法

可以。结构体既能包含数据，也能包含**操作这些数据的方法**。

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;

    public void ShowInfo()
    {
        Console.WriteLine("姓名：" + name);
        Console.WriteLine("年龄：" + age);
        Console.WriteLine("成绩：" + score);
    }
}

Student stu1;
stu1.name = "张三";
stu1.age = 18;
stu1.score = 95;
stu1.ShowInfo();
```

输出：

```
姓名：张三
年龄：18
成绩：95
```

结构体可以使用构造函数

构造函数用于：**创建结构体变量时初始化成员数据**。

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;

    public Student(string n, int a, double s)
    {
        name = n;
        age = a;
        score = s;
    }
}

Student stu1 = new Student("张三", 18, 95.5);

Console.WriteLine(stu1.name);
Console.WriteLine(stu1.age);
Console.WriteLine(stu1.score);
```

输出：

```
张三
18
95.5
```

> ⚠️ 注意：结构体的实例构造函数必须确保**所有实例字段在构造函数正常返回前都得到赋值**。

结构体 vs 数组

| 对比 | 数组 | 结构体 |
|---|---|---|
| 主要作用 | 存储一组数据 | 组织多个相关成员 |
| 数据类型 | 通常是同一种类型 | 可以是不同类型 |
| 访问方式 | 下标 `[]` | 成员名 `.` |
| 示例 | `int[] scores` | `Student stu` |

```csharp
int[] scores = { 90, 85, 95 };   // 数组：把多个成绩放在一起
```

```csharp
struct Student                   // 结构体：把一个学生的姓名、年龄、成绩组织在一起
{
    public string name;
    public int age;
    public double score;
}
```

结构体 vs 类（重点）

`struct` 和 `class` 都可以定义自己的数据类型，**最重要的区别**：

- **Struct（结构体）**：**值类型**，赋值时通常**复制整个值**。
- **Class（类）**：**引用类型**，赋值时**复制对象引用**，两个变量可以指向同一个对象。

**1. 结构体赋值**

```csharp
struct Student
{
    public int age;
}

Student stu1;
stu1.age = 18;

Student stu2 = stu1;
stu2.age = 20;

Console.WriteLine(stu1.age);  // 18
Console.WriteLine(stu2.age);  // 20
```

原因：`stu2 = stu1` 复制了 stu1 中的值，修改 stu2 不影响 stu1。

**2. 类赋值**

```csharp
class Student
{
    public int age;
}

Student stu1 = new Student();
stu1.age = 18;

Student stu2 = stu1;
stu2.age = 20;

Console.WriteLine(stu1.age);  // 20
Console.WriteLine(stu2.age);  // 20
```

原因：stu1 和 stu2 引用的是同一个对象，修改 stu2.age 会影响 stu1.age。

> 补充：值类型和引用类型的区别，不等于简单的栈和堆区别。结构体也可以作为类的字段或数组元素存储在其他对象内部。

---

知识点总结

| 知识点 | 关键语法 | 重要程度 |
|---|---|---|
| 定义结构体 | `struct Student` | 必须掌握 |
| 创建变量 | `Student stu` | 必须掌握 |
| 访问成员 | `stu.name` | 必须掌握 |
| 成员赋值 | `stu.age = 18` | 必须掌握 |
| 定义方法 | `public void ShowInfo()` | 必须掌握 |
| 构造函数 | `Student(...)` | 建议掌握 |
| 结构体赋值 | `stu2 = stu1` | 必须掌握 |
| 值类型特征 | 赋值复制值 | 必须掌握 |

**一句话总结**：Struct 是值类型，用来把多个相关的数据和操作组织成一个整体；Class 是引用类型，可以通过对象引用共享同一个对象。

---

快速上手路径

1. 写一个 `Point` struct，包含 X、Y 两个属性，体验赋值复制。
2. 给它加一个 `readonly` 方法，观察编译器行为。
3. 改成 `readonly struct`，感受不可变设计的约束。
4. 对比用 `class` 实现同样功能，体会“改一个变量是否影响另一个”的差异。

---

入门测试

**1. C# 使用哪个关键字定义结构体？**
- class
- **struct** ✅
- enum
- void

**2. 如何访问结构体 stu 中的 age 成员？**
- stu[age]
- stu->age
- **stu.age** ✅
- stu(age)

**3. 结构体属于哪一种数据类型？**
- 引用类型
- **值类型** ✅
- 字符串类型
- 数组类型


## 引用类型基础

### 1. object 类型

- `object` 是 C# 中**所有类型**（值类型和引用类型）的**基类**，所有类型都直接或间接继承自 `object`。
- 一个 `object` 类型的变量**可以赋任何类型的值**。
- `object` 关键字是 `System.Object` 类的别名。

```csharp
int x = 100;
object obj1;              // 定义 obj1 对象
obj1 = x;
object obj2 = "China";    // 定义 obj2 对象并赋初值
```

### 2. string 类型

- `string` 表示一个 **Unicode 字符序列**，专门用于字符串操作。
- `string` 是 `System.String` 类的别名，**`string` 和 `String` 在 C# 中等同**。

---

## 值类型 vs 引用类型

| 对比项 | 值类型 | 引用类型 |
|---|---|---|
| 存储内容 | 直接存储其值 | 存储对值的引用 |
| 内存位置 | 栈中操作 | 堆中分配存储单元 |
| 内存分配时机 | 编译时分配，占用预定长度字节数 | 程序运行中动态分配 |
| 性能 | 访问速度快 | 内存开销大、访问速度稍慢 |

> 类比：引用类型类似于银行账户——钱在银行里，住户手中持有存折，取钱需凭存折到银行支取。

---

## 类型转换总览

C# 类型转换分为两大类：

| 类别 | 特点 | 常见方式 |
|---|---|---|
| **隐式转换** | 编译器自动完成，保证安全 | 小范围 → 大范围 |
| **显式转换** | 需手写转换代码，编译器不保证安全 | 括号强转、`Parse`、`Convert`、`TryParse` |

**转换口诀：**
- 小范围转大范围 → **隐式转换**
- 数值类型互相转换 → **强制转换**
- 字符串确定合法 → **Parse**
- 多种类型需要转换 → **Convert**
- 用户输入不确定 → **TryParse**

---

## 隐式类型转换

**定义**：由编译器自动完成的转换，不需要手写转换代码。编译器保证安全。

**规则**：**小范围转大范围**。只要类型 A 的范围属于类型 B，就可以隐式转换为类型 B。

```csharp
int a = 100;
double b = a;
Console.WriteLine(b);  // 100
```

**C# 支持的隐式转换：**

- 小范围整数 → 大范围整数：`byte → short → int → long → float/double/decimal` 等
- 整数 → 浮点类型：`int → float/double/decimal`
- 派生类 → 基类（引用类型）
- `char → int`（因为 char 本质是 16 位无符号整数）

| 源类型 | 目标类型 |
|---|---|
| sbyte | short、int、long、float、double、decimal |
| byte | short、ushort、int、uint、long、ulong、float、double、decimal |
| short | int、long、float、double、decimal |
| ushort | int、uint、long、ulong、float、double、decimal |
| int | long、float、double、decimal |
| uint | long、ulong、float、double、decimal |
| long | float、double、decimal |
| ulong | float、double、decimal |
| char | ushort、int、uint、long、ulong、float、double、decimal |
| float | double |

---

### 显式类型转换

**定义**：需要手写转换代码的类型转换。编译器不保证安全，需要自己负责。

**转换规则**：通常用强制类型转换运算符 `(目标类型)` 或交给方法完成。

```csharp
double d = 3.14;
int i = (int)d;          // double → int，显式转换，小数部分被截断，i = 3

long big = 10000000000;
int small = (int)big;    // long → int，可能溢出
```

### 1. 括号强转（大转小）

**用途**：用于向下转型和拆箱。从范围较大或精度较高的类型转向范围较小或精度较低的类型时，必须使用括号强转。

- 浮点转整数：`(int)3.14` → 3，**小数部分被截断**（不是四舍五入）
- 大范围整数转小范围整数：`(int)longValue`，可能发生溢出或截断
- 整数转 char：char 没有预定义的隐式转换，必须显式强转，如 `(char)65`
- 浮点类型之间：除 `float → double` 是隐式外，其他方向（如 `double → float`）都需要强转

**① 数值类型之间**

```csharp
double d = 3.14;
int i = (int)d;              // 3，小数部分截断（不是四舍五入）

double a = 3.99;
int b = (int)a;              // 3，直接截断小数部分

int a2 = 300;
byte b2 = (byte)a2;          // 44（默认非 checked 上下文）
// byte 范围是 0～255，超出范围后发生数值回绕

long big = 10000000000L;
int small = (int)big;        // 溢出，结果不是预期值，且默认不抛异常

float f = 3.14f;
double d2 = f;               // float → double 是隐式，不需要括号
float f2 = (float)d2;        // double → float 需要强转，可能丢精度

int n = 65;
char c = (char)n;            // 'A'，整数转 char 必须显式
int back = c;                // char → int 是隐式，不需要括号
```

**② 引用类型向下转型**

```csharp
class Animal { }
class Dog : Animal { }

Animal a = new Dog();
Dog d = (Dog)a;              // 基类 → 派生类，必须强转，运行时成功

Animal a2 = new Animal();
Dog d2 = (Dog)a2;            // 运行时抛出 InvalidCastException
```

**③ 拆箱**

```csharp
object obj = 42;             // 装箱
int x = (int)obj;            // 拆箱，必须显式强转

object obj2 = "hello";
int y = (int)obj2;           // 运行时抛 InvalidCastException
```

---

### 装箱与拆箱

**（1）装箱转换**：将一个值类型的数据**隐式**地转换成一个对象类型的数据。即创建一个 `object` 类型的实例，并把该值类型的值复制给这个 `object` 实例。

```csharp
int i = 10;
object obj = i;            // 装箱（隐式）
object obj2 = (object)i;   // 装箱（显式）
```

**（2）拆箱转换**：将一个引用类型的数据**显式**地转换成一个值类型数据。

```csharp
int i = 10;
object obj = i;            // 装箱
int j = (int)obj;          // 拆箱（必须显式转换）
```

> ⚠️ 拆箱转换**必须执行显式转换**，这是它与装箱转换的不同之处；并且执行拆箱操作时，要符合**类型一致**的原则。

---

### 字符串转数值的三种方法

### 1. `Parse()`：字符串转数字

**定义**：专用于将字符串解析为指定数值类型，解析失败时抛出异常，成功时直接返回转换后的值。

**格式**：`数值类型名称.Parse(字符串表达式)`

```csharp
int k = int.Parse("200");
float x = float.Parse("200.0");
```

> ⚠️ `int.Parse("200.0")` 会报错，因为 `"200.0"` 的格式不符合 int 类型。

**解析规则：**

- 字符串里面一定是合法数字时，使用 `Parse`。
- "合法数字"不是看起来像数字，而是**符合目标数据类型所要求的数字格式**。例如 `"123.45"` 对 `int.Parse()` 不合法，但对 `double.Parse()` 合法。

**以 `int.Parse()` 为例的合法性判断：**

| 字符串 | 是否合法 | 原因 |
|---|---|---|
| `"123"` | 合法 | 正整数 |
| `"-123"` | 合法 | 负整数 |
| `"0"` | 合法 | 零 |
| `"123.5"` | 不合法 | 包含小数点 |
| `"abc"` | 不合法 | 包含字母 |
| `"12abc"` | 不合法 | 数字和字母混合 |
| `""` | 不合法 | 空字符串 |
| `"12 34"` | 不合法 | 数字中间有空格 |

**执行过程（合法字符串）：**

```csharp
string str = "123";
int num = int.Parse(str);
Console.WriteLine(num + 10);  // 133
```

1. `"123"` 是字符串。
2. `int.Parse()` 检查字符串内容。
3. 发现符合整数格式。
4. 转换成整数 123。

**不合法字符串：**

```csharp
string str = "abc";
int num = int.Parse(str);   // 抛出 FormatException 异常
```

**① 基本用法：字符串转数值**

```csharp
int a = int.Parse("123");           // 123
double b = double.Parse("3.14");    // 3.14
decimal c = decimal.Parse("19.99"); // 19.99m
bool d = bool.Parse("true");        // true（不区分大小写）
```

**② 带格式的解析**

`Parse` 有重载可以指定数字样式和区域文化：

```csharp
// 允许千位分隔符
int n = int.Parse("1,234", NumberStyles.AllowThousands);  // 1234

// 指定文化（小数点符号不同）
double d = double.Parse("3,14", CultureInfo.GetCultureInfo("de-DE")); // 3.14

// 十六进制
int hex = int.Parse("FF", NumberStyles.HexNumber);        // 255
```

**③ 枚举解析**

```csharp
enum Color { Red, Green, Blue }

Color c1 = Enum.Parse<Color>("Red");              // Color.Red
Color c2 = (Color)Enum.Parse(typeof(Color), "2"); // 按数值解析，得到 Blue
```

**④ 日期时间解析**

```csharp
DateTime dt = DateTime.Parse("2024-01-15");           // 2024/1/15
DateTime dt2 = DateTime.Parse("2024-01-15 14:30:00");
```

**⑤ 失败时抛异常（需要捕获）**

```csharp
try
{
    int x = int.Parse("abc");          // 抛 FormatException
}
catch (FormatException)
{
    Console.WriteLine("格式错误");
}

try
{
    int y = int.Parse(null);           // 抛 ArgumentNullException
}
catch (ArgumentNullException)
{
    Console.WriteLine("输入为 null");
}

try
{
    int z = int.Parse("999999999999"); // 超出 int 范围，抛 OverflowException
}
catch (OverflowException)
{
    Console.WriteLine("数值溢出");
}
```

**⑥ 常见错误写法**

```csharp
// 错误：Parse 只接受 string，不能传 int
// int x = int.Parse(123);        // 编译错误

// 错误：字符串含内部空格
// int y = int.Parse("1 2");      // FormatException

// 错误：空字符串
// int z = int.Parse("");         // FormatException
```

---

### 2. `TryParse()`：安全转换（最推荐掌握）

**定义**：转换失败**不会抛出格式异常**，而是返回 `false`。

```csharp
string s = "123";
int.TryParse(s, out int a);
```

**如何判断字符串是否合法？**

```csharp
string str = "123";

if (int.TryParse(str, out int num))
{
    Console.WriteLine("转换成功：" + num);
}
else
{
    Console.WriteLine("输入的不是合法整数！");
}
```

假设用户输入 `"abc"`：程序不会抛出格式异常，而是进入 `else`。

**用户输入年龄的典型场景：**

```csharp
Console.WriteLine("请输入年龄：");
string str = Console.ReadLine();

int age;

if (int.TryParse(str, out age))
{
    Console.WriteLine("你的年龄是：" + age);
}
else
{
    Console.WriteLine("输入的不是合法整数！");
}
```

**重点理解 `int.TryParse(str, out age)` 的两个作用：**

1. 尝试将 `str` 转换成 `int`。
2. 转换成功返回 `true`，并把结果赋值给 `age`；失败返回 `false`，`age` 为 `0`。

> ✅ **用户输入的数据不确定时，优先使用 `TryParse`。**

**与 `Parse` 对比：**

```csharp
// Parse：失败抛异常，适合确信格式正确的场景
int a = int.Parse("123");

// TryParse：失败返回 false，不抛异常，适合用户输入
if (int.TryParse(userInput, out int b))
{
    Console.WriteLine($"解析成功：{b}");
}
else
{
    Console.WriteLine("输入无效");
}
```

---

### 3. `Convert` 类：通用转换

**核心特点**：提供一组**静态方法**，用于在 .NET 基类型之间进行转换，并且对 `null` 的处理比 `Parse` 更宽容（通常返回默认值而非抛异常）。

**命名规律**：按"目标类型"命名，核心形式是 `To目标类型(源值)`。

**常见方法分类：**

| 类别 | 方法示例 | 说明 |
|---|---|---|
| 数值类型转换 | `ToInt32`、`ToInt64`、`ToDouble`、`ToDecimal`、`ToByte` | 转指定数值类型 |
| 布尔与字符 | `ToBoolean`、`ToChar` | 数值非零为 `true`；字符串只认 `"True"`/`"False"` |
| 字符串与日期 | `ToString`、`ToDateTime` | `ToString(255, 16)` 得 `"ff"`；`null` 返回 `DateTime.MinValue` |
| 进制转换 | `Convert.ToInt32("FF", 16)` | 十六进制转十进制得 `255` |
| Base64 编码 | `ToBase64String`、`FromBase64String` | 字节数组与 Base64 互转 |
| 动态与通用 | `ChangeType`、`GetTypeCode`、`IsDBNull` | 运行时按 `Type` 转换、获取 `TypeCode`、判断数据库空值 |

**① 数值类型互转**

```csharp
double d = 23.15;
int i = Convert.ToInt32(d);        // 23（四舍五入，不是截断）
long l = Convert.ToInt64(12534);   // 12534
decimal dec = Convert.ToDecimal(12534); // 12534m

// 缩小转换可能溢出
try
{
    byte b = Convert.ToByte(10000); // 超出 byte 范围
}
catch (OverflowException)
{
    Console.WriteLine("数值超出 byte 范围");
}
```

> ⚠️ `Convert.ToInt32(23.15)` 结果是 `23`，但 `Convert.ToInt32(23.5)` 会得到 `24`（**银行家舍入**，中点取偶数），这与括号强转的**截断**行为不同。

**② 字符串转数值**

```csharp
int a = Convert.ToInt32("123");      // 123
double b = Convert.ToDouble("3.14"); // 3.14

// 与 int.Parse 的关键差异：null 不抛异常
int c = Convert.ToInt32(null);       // 返回 0，而不是抛 ArgumentNullException

// 格式错误仍然抛异常
try
{
    int d2 = Convert.ToInt32("abc"); // FormatException
}
catch (FormatException)
{
    Console.WriteLine("格式无效");
}
```

**③ 转换为布尔值**

```csharp
// 数值：非零为 true，零为 false
bool b1 = Convert.ToBoolean(1);     // true
bool b2 = Convert.ToBoolean(0);     // false
bool b3 = Convert.ToBoolean(-24);   // true

// 字符串：只认 "True" / "False"（忽略大小写和首尾空格）
bool b4 = Convert.ToBoolean("true");   // true
bool b5 = Convert.ToBoolean("False");  // false

// 字符串 "1" 或 "0" 会抛 FormatException
try
{
    bool b6 = Convert.ToBoolean("1"); // FormatException
}
catch (FormatException)
{
    Console.WriteLine("字符串必须是 True 或 False");
}

// null 返回 false
bool b7 = Convert.ToBoolean(null);  // false
```

**④ 转换为字符串（含进制转换）**

```csharp
string s1 = Convert.ToString(123);      // "123"
string s2 = Convert.ToString(null);     // ""（空字符串，不抛异常）

// 进制转换
string hex = Convert.ToString(255, 16); // "ff"（十六进制）
string bin = Convert.ToString(5, 2);    // "101"（二进制）

// 反向：从指定进制字符串转回整数
int fromHex = Convert.ToInt32("FF", 16); // 255
int fromBin = Convert.ToInt32("101", 2); // 5
```

**⑤ 转换为日期时间**

```csharp
DateTime dt1 = Convert.ToDateTime("2024-01-15");
DateTime dt2 = Convert.ToDateTime("05/01/1996");
DateTime dt3 = Convert.ToDateTime("Tue Apr 28, 2009");

// null 不抛异常，返回最小值
DateTime dtNull = Convert.ToDateTime(null); // DateTime.MinValue

// 格式错误抛 FormatException
try
{
    DateTime bad = Convert.ToDateTime("not a date");
}
catch (FormatException)
{
    Console.WriteLine("日期格式无效");
}
```

**⑥ Convert 与 Parse / 强转的关键差异**

| 场景 | `Convert` | `Parse` | 括号强转 |
|---|---|---|---|
| `null` 转 `int` | 返回 `0` | 抛 `ArgumentNullException` | 不适用 |
| `null` 转 `string` | 返回 `""` | 不适用 | 不适用 |
| `double` 转 `int` | 四舍五入 | 不适用 | 截断小数 |
| 字符串格式错误 | 抛 `FormatException` | 抛 `FormatException` | 不适用（编译错误） |

---

### 四种转换方法对比

| 方法 | 主要用途 | 转换失败 |
|---|---|---|
| `(int)` | 数值类型之间转换 | 可能截断或溢出 |
| `int.Parse()` | 字符串转整数 | 抛出异常 |
| `Convert.ToInt32()` | 多种类型转整数 | 可能抛出异常，null 转 0 |
| `int.TryParse()` | 字符串安全转整数 | 返回 false |

不同目标类型也有对应的方法：

```csharp
int.Parse("123");
double.Parse("3.14");
float.Parse("3.14");
decimal.Parse("3.14");
bool.Parse("true");
```

---

### 小测验

**1. 已知 `double a = 3.14`，需要将它转换成 int，直接去掉小数部分。**
- A. int.Parse(a)
- **B. (int)a** ✅
- C. Convert.ToInt32(a)
- D. int.TryParse(a, out b)

> 解析：括号强转是截断；`Convert.ToInt32` 是四舍五入。

**2. 用户通过 `Console.ReadLine()` 输入年龄，无法确定输入的内容是否合法。**
- A. int.Parse()
- B. (int)
- **C. int.TryParse()** ✅
- D. Convert.ToInt32()

> 解析：输入不确定时用 `TryParse`，失败不抛异常。

**3. 已知 `string str = "123"`，确定字符串是合法整数，需要转换成 int。**
- **A. int.Parse(str)** ✅
- B. (int)str
- C. str.ToInt()
- D. int.TryParse(str)

> 解析：字符串确定合法用 `Parse`；`(int)str` 编译错误；`TryParse` 也可以用但不是最直接。

**4. `Convert.ToInt32(3.5)` 的结果是什么？**
- A. 3
- **B. 4** ✅
- C. 3.5
- D. 报错

> 解析：`Convert.ToInt32` 采用银行家舍入，3.5 中点取偶数 → 4。

**5. `Convert.ToInt32(null)` 的结果是什么？**
- A. 报错
- B. null
- **C. 0** ✅
- D. -1

> 解析：`Convert` 对 `null` 宽容处理，返回默认值 0；而 `int.Parse(null)` 会抛 `ArgumentNullException`。

---

### 核心要点回顾

1. **object** 是所有类型的基类，可赋任何类型的值。
2. **string** 是 `System.String` 的别名，与 `String` 等同。
3. **值类型**存值在栈，**引用类型**存引用在堆。
4. **隐式转换**：小范围 → 大范围，编译器自动完成。
5. **显式转换**：括号强转（截断/溢出）、`Parse`（抛异常）、`Convert`（对 null 宽容）、`TryParse`（返回 bool，不抛异常）。
6. **装箱**：值类型 → object（隐式）；**拆箱**：object → 值类型（必须显式，且类型一致）。
7. **`Convert.ToInt32` 与 `(int)` 的区别**：前者四舍五入，后者截断。
8. **用户输入不确定 → 优先 `TryParse`**。
## 引用类型基础

### 1. object 类型

- `object` 是 C# 中**所有类型**（值类型和引用类型）的**基类**，所有类型都直接或间接继承自 `object`。
- 一个 `object` 类型的变量**可以赋任何类型的值**。
- `object` 关键字是 `System.Object` 类的别名。

```csharp
int x = 100;
object obj1;              // 定义 obj1 对象
obj1 = x;
object obj2 = "China";    // 定义 obj2 对象并赋初值
```

### 2. string 类型

- `string` 表示一个 **Unicode 字符序列**，专门用于字符串操作。
- `string` 是 `System.String` 类的别名，**`string` 和 `String` 在 C# 中等同**。

---

## 值类型 vs 引用类型

| 对比项 | 值类型 | 引用类型 |
|---|---|---|
| 存储内容 | 直接存储其值 | 存储对值的引用 |
| 内存位置 | 栈中操作 | 堆中分配存储单元 |
| 内存分配时机 | 编译时分配，占用预定长度字节数 | 程序运行中动态分配 |
| 性能 | 访问速度快 | 内存开销大、访问速度稍慢 |

> 类比：引用类型类似于银行账户——钱在银行里，住户手中持有存折，取钱需凭存折到银行支取。

---

## 类型转换总览

C# 类型转换分为两大类：

| 类别 | 特点 | 常见方式 |
|---|---|---|
| **隐式转换** | 编译器自动完成，保证安全 | 小范围 → 大范围 |
| **显式转换** | 需手写转换代码，编译器不保证安全 | 括号强转、`Parse`、`Convert`、`TryParse` |

**转换口诀：**
- 小范围转大范围 → **隐式转换**
- 数值类型互相转换 → **强制转换**
- 字符串确定合法 → **Parse**
- 多种类型需要转换 → **Convert**
- 用户输入不确定 → **TryParse**

---

## 隐式类型转换

**定义**：由编译器自动完成的转换，不需要手写转换代码。编译器保证安全。

**规则**：**小范围转大范围**。只要类型 A 的范围属于类型 B，就可以隐式转换为类型 B。

```csharp
int a = 100;
double b = a;
Console.WriteLine(b);  // 100
```

**C# 支持的隐式转换：**

- 小范围整数 → 大范围整数：`byte → short → int → long → float/double/decimal` 等
- 整数 → 浮点类型：`int → float/double/decimal`
- 派生类 → 基类（引用类型）
- `char → int`（因为 char 本质是 16 位无符号整数）

| 源类型 | 目标类型 |
|---|---|
| sbyte | short、int、long、float、double、decimal |
| byte | short、ushort、int、uint、long、ulong、float、double、decimal |
| short | int、long、float、double、decimal |
| ushort | int、uint、long、ulong、float、double、decimal |
| int | long、float、double、decimal |
| uint | long、ulong、float、double、decimal |
| long | float、double、decimal |
| ulong | float、double、decimal |
| char | ushort、int、uint、long、ulong、float、double、decimal |
| float | double |

---

### 显式类型转换

**定义**：需要手写转换代码的类型转换。编译器不保证安全，需要自己负责。

**转换规则**：通常用强制类型转换运算符 `(目标类型)` 或交给方法完成。

```csharp
double d = 3.14;
int i = (int)d;          // double → int，显式转换，小数部分被截断，i = 3

long big = 10000000000;
int small = (int)big;    // long → int，可能溢出
```

### 1. 括号强转（大转小）

**用途**：用于向下转型和拆箱。从范围较大或精度较高的类型转向范围较小或精度较低的类型时，必须使用括号强转。

- 浮点转整数：`(int)3.14` → 3，**小数部分被截断**（不是四舍五入）
- 大范围整数转小范围整数：`(int)longValue`，可能发生溢出或截断
- 整数转 char：char 没有预定义的隐式转换，必须显式强转，如 `(char)65`
- 浮点类型之间：除 `float → double` 是隐式外，其他方向（如 `double → float`）都需要强转

**① 数值类型之间**

```csharp
double d = 3.14;
int i = (int)d;              // 3，小数部分截断（不是四舍五入）

double a = 3.99;
int b = (int)a;              // 3，直接截断小数部分

int a2 = 300;
byte b2 = (byte)a2;          // 44（默认非 checked 上下文）
// byte 范围是 0～255，超出范围后发生数值回绕

long big = 10000000000L;
int small = (int)big;        // 溢出，结果不是预期值，且默认不抛异常

float f = 3.14f;
double d2 = f;               // float → double 是隐式，不需要括号
float f2 = (float)d2;        // double → float 需要强转，可能丢精度

int n = 65;
char c = (char)n;            // 'A'，整数转 char 必须显式
int back = c;                // char → int 是隐式，不需要括号
```

**② 引用类型向下转型**

```csharp
class Animal { }
class Dog : Animal { }

Animal a = new Dog();
Dog d = (Dog)a;              // 基类 → 派生类，必须强转，运行时成功

Animal a2 = new Animal();
Dog d2 = (Dog)a2;            // 运行时抛出 InvalidCastException
```

**③ 拆箱**

```csharp
object obj = 42;             // 装箱
int x = (int)obj;            // 拆箱，必须显式强转

object obj2 = "hello";
int y = (int)obj2;           // 运行时抛 InvalidCastException
```

---

### 装箱与拆箱

**（1）装箱转换**：将一个值类型的数据**隐式**地转换成一个对象类型的数据。即创建一个 `object` 类型的实例，并把该值类型的值复制给这个 `object` 实例。

```csharp
int i = 10;
object obj = i;            // 装箱（隐式）
object obj2 = (object)i;   // 装箱（显式）
```

**（2）拆箱转换**：将一个引用类型的数据**显式**地转换成一个值类型数据。

```csharp
int i = 10;
object obj = i;            // 装箱
int j = (int)obj;          // 拆箱（必须显式转换）
```

> ⚠️ 拆箱转换**必须执行显式转换**，这是它与装箱转换的不同之处；并且执行拆箱操作时，要符合**类型一致**的原则。

---

### 字符串转数值的三种方法

### 1. `Parse()`：字符串转数字

**定义**：专用于将字符串解析为指定数值类型，解析失败时抛出异常，成功时直接返回转换后的值。

**格式**：`数值类型名称.Parse(字符串表达式)`

```csharp
int k = int.Parse("200");
float x = float.Parse("200.0");
```

> ⚠️ `int.Parse("200.0")` 会报错，因为 `"200.0"` 的格式不符合 int 类型。

**解析规则：**

- 字符串里面一定是合法数字时，使用 `Parse`。
- "合法数字"不是看起来像数字，而是**符合目标数据类型所要求的数字格式**。例如 `"123.45"` 对 `int.Parse()` 不合法，但对 `double.Parse()` 合法。

**以 `int.Parse()` 为例的合法性判断：**

| 字符串 | 是否合法 | 原因 |
|---|---|---|
| `"123"` | 合法 | 正整数 |
| `"-123"` | 合法 | 负整数 |
| `"0"` | 合法 | 零 |
| `"123.5"` | 不合法 | 包含小数点 |
| `"abc"` | 不合法 | 包含字母 |
| `"12abc"` | 不合法 | 数字和字母混合 |
| `""` | 不合法 | 空字符串 |
| `"12 34"` | 不合法 | 数字中间有空格 |

**执行过程（合法字符串）：**

```csharp
string str = "123";
int num = int.Parse(str);
Console.WriteLine(num + 10);  // 133
```

1. `"123"` 是字符串。
2. `int.Parse()` 检查字符串内容。
3. 发现符合整数格式。
4. 转换成整数 123。

**不合法字符串：**

```csharp
string str = "abc";
int num = int.Parse(str);   // 抛出 FormatException 异常
```

**① 基本用法：字符串转数值**

```csharp
int a = int.Parse("123");           // 123
double b = double.Parse("3.14");    // 3.14
decimal c = decimal.Parse("19.99"); // 19.99m
bool d = bool.Parse("true");        // true（不区分大小写）
```

**② 带格式的解析**

`Parse` 有重载可以指定数字样式和区域文化：

```csharp
// 允许千位分隔符
int n = int.Parse("1,234", NumberStyles.AllowThousands);  // 1234

// 指定文化（小数点符号不同）
double d = double.Parse("3,14", CultureInfo.GetCultureInfo("de-DE")); // 3.14

// 十六进制
int hex = int.Parse("FF", NumberStyles.HexNumber);        // 255
```

**③ 枚举解析**

```csharp
enum Color { Red, Green, Blue }

Color c1 = Enum.Parse<Color>("Red");              // Color.Red
Color c2 = (Color)Enum.Parse(typeof(Color), "2"); // 按数值解析，得到 Blue
```

**④ 日期时间解析**

```csharp
DateTime dt = DateTime.Parse("2024-01-15");           // 2024/1/15
DateTime dt2 = DateTime.Parse("2024-01-15 14:30:00");
```

**⑤ 失败时抛异常（需要捕获）**

```csharp
try
{
    int x = int.Parse("abc");          // 抛 FormatException
}
catch (FormatException)
{
    Console.WriteLine("格式错误");
}

try
{
    int y = int.Parse(null);           // 抛 ArgumentNullException
}
catch (ArgumentNullException)
{
    Console.WriteLine("输入为 null");
}

try
{
    int z = int.Parse("999999999999"); // 超出 int 范围，抛 OverflowException
}
catch (OverflowException)
{
    Console.WriteLine("数值溢出");
}
```

**⑥ 常见错误写法**

```csharp
// 错误：Parse 只接受 string，不能传 int
// int x = int.Parse(123);        // 编译错误

// 错误：字符串含内部空格
// int y = int.Parse("1 2");      // FormatException

// 错误：空字符串
// int z = int.Parse("");         // FormatException
```

---

### 2. `TryParse()`：安全转换（最推荐掌握）

**定义**：转换失败**不会抛出格式异常**，而是返回 `false`。

```csharp
string s = "123";
int.TryParse(s, out int a);
```

**如何判断字符串是否合法？**

```csharp
string str = "123";

if (int.TryParse(str, out int num))
{
    Console.WriteLine("转换成功：" + num);
}
else
{
    Console.WriteLine("输入的不是合法整数！");
}
```

假设用户输入 `"abc"`：程序不会抛出格式异常，而是进入 `else`。

**用户输入年龄的典型场景：**

```csharp
Console.WriteLine("请输入年龄：");
string str = Console.ReadLine();

int age;

if (int.TryParse(str, out age))
{
    Console.WriteLine("你的年龄是：" + age);
}
else
{
    Console.WriteLine("输入的不是合法整数！");
}
```

**重点理解 `int.TryParse(str, out age)` 的两个作用：**

1. 尝试将 `str` 转换成 `int`。
2. 转换成功返回 `true`，并把结果赋值给 `age`；失败返回 `false`，`age` 为 `0`。

> ✅ **用户输入的数据不确定时，优先使用 `TryParse`。**

**与 `Parse` 对比：**

```csharp
// Parse：失败抛异常，适合确信格式正确的场景
int a = int.Parse("123");

// TryParse：失败返回 false，不抛异常，适合用户输入
if (int.TryParse(userInput, out int b))
{
    Console.WriteLine($"解析成功：{b}");
}
else
{
    Console.WriteLine("输入无效");
}
```

---

### 3. `Convert` 类：通用转换

**核心特点**：提供一组**静态方法**，用于在 .NET 基类型之间进行转换，并且对 `null` 的处理比 `Parse` 更宽容（通常返回默认值而非抛异常）。

**命名规律**：按"目标类型"命名，核心形式是 `To目标类型(源值)`。

**常见方法分类：**

| 类别 | 方法示例 | 说明 |
|---|---|---|
| 数值类型转换 | `ToInt32`、`ToInt64`、`ToDouble`、`ToDecimal`、`ToByte` | 转指定数值类型 |
| 布尔与字符 | `ToBoolean`、`ToChar` | 数值非零为 `true`；字符串只认 `"True"`/`"False"` |
| 字符串与日期 | `ToString`、`ToDateTime` | `ToString(255, 16)` 得 `"ff"`；`null` 返回 `DateTime.MinValue` |
| 进制转换 | `Convert.ToInt32("FF", 16)` | 十六进制转十进制得 `255` |
| Base64 编码 | `ToBase64String`、`FromBase64String` | 字节数组与 Base64 互转 |
| 动态与通用 | `ChangeType`、`GetTypeCode`、`IsDBNull` | 运行时按 `Type` 转换、获取 `TypeCode`、判断数据库空值 |

**① 数值类型互转**

```csharp
double d = 23.15;
int i = Convert.ToInt32(d);        // 23（四舍五入，不是截断）
long l = Convert.ToInt64(12534);   // 12534
decimal dec = Convert.ToDecimal(12534); // 12534m

// 缩小转换可能溢出
try
{
    byte b = Convert.ToByte(10000); // 超出 byte 范围
}
catch (OverflowException)
{
    Console.WriteLine("数值超出 byte 范围");
}
```

> ⚠️ `Convert.ToInt32(23.15)` 结果是 `23`，但 `Convert.ToInt32(23.5)` 会得到 `24`（**银行家舍入**，中点取偶数），这与括号强转的**截断**行为不同。

**② 字符串转数值**

```csharp
int a = Convert.ToInt32("123");      // 123
double b = Convert.ToDouble("3.14"); // 3.14

// 与 int.Parse 的关键差异：null 不抛异常
int c = Convert.ToInt32(null);       // 返回 0，而不是抛 ArgumentNullException

// 格式错误仍然抛异常
try
{
    int d2 = Convert.ToInt32("abc"); // FormatException
}
catch (FormatException)
{
    Console.WriteLine("格式无效");
}
```

**③ 转换为布尔值**

```csharp
// 数值：非零为 true，零为 false
bool b1 = Convert.ToBoolean(1);     // true
bool b2 = Convert.ToBoolean(0);     // false
bool b3 = Convert.ToBoolean(-24);   // true

// 字符串：只认 "True" / "False"（忽略大小写和首尾空格）
bool b4 = Convert.ToBoolean("true");   // true
bool b5 = Convert.ToBoolean("False");  // false

// 字符串 "1" 或 "0" 会抛 FormatException
try
{
    bool b6 = Convert.ToBoolean("1"); // FormatException
}
catch (FormatException)
{
    Console.WriteLine("字符串必须是 True 或 False");
}

// null 返回 false
bool b7 = Convert.ToBoolean(null);  // false
```

**④ 转换为字符串（含进制转换）**

```csharp
string s1 = Convert.ToString(123);      // "123"
string s2 = Convert.ToString(null);     // ""（空字符串，不抛异常）

// 进制转换
string hex = Convert.ToString(255, 16); // "ff"（十六进制）
string bin = Convert.ToString(5, 2);    // "101"（二进制）

// 反向：从指定进制字符串转回整数
int fromHex = Convert.ToInt32("FF", 16); // 255
int fromBin = Convert.ToInt32("101", 2); // 5
```

**⑤ 转换为日期时间**

```csharp
DateTime dt1 = Convert.ToDateTime("2024-01-15");
DateTime dt2 = Convert.ToDateTime("05/01/1996");
DateTime dt3 = Convert.ToDateTime("Tue Apr 28, 2009");

// null 不抛异常，返回最小值
DateTime dtNull = Convert.ToDateTime(null); // DateTime.MinValue

// 格式错误抛 FormatException
try
{
    DateTime bad = Convert.ToDateTime("not a date");
}
catch (FormatException)
{
    Console.WriteLine("日期格式无效");
}
```

**⑥ Convert 与 Parse / 强转的关键差异**

| 场景 | `Convert` | `Parse` | 括号强转 |
|---|---|---|---|
| `null` 转 `int` | 返回 `0` | 抛 `ArgumentNullException` | 不适用 |
| `null` 转 `string` | 返回 `""` | 不适用 | 不适用 |
| `double` 转 `int` | 四舍五入 | 不适用 | 截断小数 |
| 字符串格式错误 | 抛 `FormatException` | 抛 `FormatException` | 不适用（编译错误） |

---

### 四种转换方法对比

| 方法 | 主要用途 | 转换失败 |
|---|---|---|
| `(int)` | 数值类型之间转换 | 可能截断或溢出 |
| `int.Parse()` | 字符串转整数 | 抛出异常 |
| `Convert.ToInt32()` | 多种类型转整数 | 可能抛出异常，null 转 0 |
| `int.TryParse()` | 字符串安全转整数 | 返回 false |

不同目标类型也有对应的方法：

```csharp
int.Parse("123");
double.Parse("3.14");
float.Parse("3.14");
decimal.Parse("3.14");
bool.Parse("true");
```

---

### 小测验

**1. 已知 `double a = 3.14`，需要将它转换成 int，直接去掉小数部分。**
- A. int.Parse(a)
- **B. (int)a** ✅
- C. Convert.ToInt32(a)
- D. int.TryParse(a, out b)

> 解析：括号强转是截断；`Convert.ToInt32` 是四舍五入。

**2. 用户通过 `Console.ReadLine()` 输入年龄，无法确定输入的内容是否合法。**
- A. int.Parse()
- B. (int)
- **C. int.TryParse()** ✅
- D. Convert.ToInt32()

> 解析：输入不确定时用 `TryParse`，失败不抛异常。

**3. 已知 `string str = "123"`，确定字符串是合法整数，需要转换成 int。**
- **A. int.Parse(str)** ✅
- B. (int)str
- C. str.ToInt()
- D. int.TryParse(str)

> 解析：字符串确定合法用 `Parse`；`(int)str` 编译错误；`TryParse` 也可以用但不是最直接。

**4. `Convert.ToInt32(3.5)` 的结果是什么？**
- A. 3
- **B. 4** ✅
- C. 3.5
- D. 报错

> 解析：`Convert.ToInt32` 采用银行家舍入，3.5 中点取偶数 → 4。

**5. `Convert.ToInt32(null)` 的结果是什么？**
- A. 报错
- B. null
- **C. 0** ✅
- D. -1

> 解析：`Convert` 对 `null` 宽容处理，返回默认值 0；而 `int.Parse(null)` 会抛 `ArgumentNullException`。

---

### 核心要点回顾

1. **object** 是所有类型的基类，可赋任何类型的值。
2. **string** 是 `System.String` 的别名，与 `String` 等同。
3. **值类型**存值在栈，**引用类型**存引用在堆。
4. **隐式转换**：小范围 → 大范围，编译器自动完成。
5. **显式转换**：括号强转（截断/溢出）、`Parse`（抛异常）、`Convert`（对 null 宽容）、`TryParse`（返回 bool，不抛异常）。
6. **装箱**：值类型 → object（隐式）；**拆箱**：object → 值类型（必须显式，且类型一致）。
7. **`Convert.ToInt32` 与 `(int)` 的区别**：前者四舍五入，后者截断。
8. **用户输入不确定 → 优先 `TryParse`**。