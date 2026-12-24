---
title: 任务一 数据类型
description: 算法与程序设计《C#》项目三 C#的语言基础 任务一 数据类型知识点总结。介绍C#值类型（整数类型8种、实数类型3种、字符类型、布尔类型、结构类型、枚举类型）和引用类型（object、string），以及类型转换（隐式转换、显式转换、Parse方法、Convert类、装箱与拆箱）。
keywords: [C#, 数据类型, 值类型, 引用类型, 整数类型, sbyte, byte, short, int, long, float, double, decimal, char, bool, 结构类型, struct, 枚举类型, enum, object, string, 类型转换, 隐式转换, 显式转换, Parse, Convert, 装箱, 拆箱, 对口升学]
sidebar_label: 任务一 数据类型
sidebar_position: 1
slug: /csharp/proj3/task1-data-types
tags: [C#, 项目三, 任务一, 对口升学]
---

## 知识点

### 1.C#中的数据类型如何分类？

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

### 子任务一 值类型

### 2.整数类型有哪8种？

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

### 3.实数类型有哪3种？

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

> decimal类型非常适合金融和货币方面的计算。

### 4.字符类型是什么？

字符类型主要用来存储单个字符，采用Unicode字符集表示形式，占用16位（两字节）内存空间。标识符是char。

```csharp
char ch1 = 'a';
```

> 注意：`'a'` 表示一个字符，`"a"` 表示一个字符串（虽然只有一个字符，但由于使用双引号，所以是字符串而不是字符）。

### 5.布尔类型是什么？

布尔类型数据用于表示逻辑真和逻辑假，标识符是bool。只有两个值：`true`（真）和 `false`（假）。

> 注意：在C#中，bool类型不能直接转换为int类型。例如 `int a = (2 < 3)` 在C#中是不允许的。

### 6.简单类型对应的.NET Framework系统类型别名是什么？

| C#类型 | .NET Framework类型 | C#类型 | .NET Framework类型 |
|---|---|---|---|
| bool | System.Boolean | uint | System.UInt32 |
| byte | System.Byte | long | System.Int64 |
| sbyte | System.SByte | ulong | System.UInt64 |
| decimal | System.Decimal | object | System.Object |
| double | System.Double | short | System.Int16 |
| float | System.Single | ushort | System.UInt16 |
| int | System.Int32 | string | System.String |

### 7.Struct类型

Struct类型即：结构类型，也称结构体。

Struct 就是把多个相关的数据组织在一起，形成一种新的值类型。

假设我们要保存一个学生的信息。

如果不使用结构体：

```
string name = "张三";
int age = 18;
double score = 95.5;
```

这里有三个独立的变量。

如果有 100 个学生，就需要管理大量变量，非常麻烦。

这时候可以使用结构体。

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;
}
```

这段代码定义了一个名为 `Student` 的结构体。

可以理解为：我们自己定义了一种新的数据类型，叫作 `Student`。

一个 Student 由三个相关的数据成员组成。

定义结构体之后，就可以像使用 `int`、`string` 一样使用它。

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
        // 创建结构体变量
        Student stu1;

        // 给成员赋值
        stu1.name = "张三";
        stu1.age = 18;
        stu1.score = 95.5;

        // 输出成员
        Console.WriteLine(stu1.name);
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

这里有三个重要知识点：

1. `struct Student`：定义结构体。
2. `Student stu1`：创建结构体变量。
3. `stu1.name`：访问结构体中的成员。

注意：这里使用 `.` 运算符访问结构体成员。

快速掌握 C# 的 struct，核心只需抓住一点：它是值类型，赋值即复制。

结构类型是一种自定义类型，可以存储多个不同类型的数据。它是值类型，变量的值保存在栈内存区域。

**声明格式：**

```csharp
struct 结构类型名称
{
    [字段访问修饰符] 数据类型 字段1;
    [字段访问修饰符] 数据类型 字段2;
    ...
    [字段访问修饰符] 数据类型 字段n;
}
```
**如何创建结构体变量？**

定义结构体之后，就可以像使用 `int`、`string` 一样使用它。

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
        // 创建结构体变量
        Student stu1;

        // 给成员赋值
        stu1.name = "张三";
        stu1.age = 18;
        stu1.score = 95.5;

        // 输出成员
        Console.WriteLine(stu1.name);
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

这里有三个重要知识点：

1. `struct Student`：定义结构体。
2. `Student stu1`：创建结构体变量。
3. `stu1.name`：访问结构体中的成员。

注意：这里使用 `.` 运算符访问结构体成员。

**结构体可以创建多个变量**

这是结构体非常实用的地方。

例如，我们需要保存三个学生的信息：

```csharp
Student stu1;
Student stu2;
Student stu3;
```

分别赋值：

```csharp
stu1.name = "张三";
stu1.age = 18;
stu1.score = 95;

stu2.name = "李四";
stu2.age = 19;
stu2.score = 88;

stu3.name = "王五";
stu3.age = 18;
stu3.score = 92;
```

每个结构体变量都有自己独立的数据。

**三个 Student 变量**

**stu1**

张三

18岁

95分

**stu2**

李四

19岁

88分

**stu3**

王五

18岁

92分

三个变量属于同一种 Student 类型，但保存不同学生的数据。

**四、结构体可以包含方法吗？**

可以！

结构体不仅可以包含变量，还可以包含方法。

例如：

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;

    // 定义方法
    public void ShowInfo()
    {
        Console.WriteLine("姓名：" + name);
        Console.WriteLine("年龄：" + age);
        Console.WriteLine("成绩：" + score);
    }
}
```

调用方法：

```csharp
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

这里要理解：

**结构体可以同时包含数据和操作这些数据的方法。**

**结构体可以使用构造函数吗？**

可以。

构造函数的作用是：创建结构体变量时，初始化成员数据。

例如：

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;

    // 构造函数
    public Student(string n, int a, double s)
    {
        name = n;
        age = a;
        score = s;
    }
}
```

创建变量：

```csharp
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

这样就不需要创建变量之后，再逐个赋值了。

注意：在 C# 中，结构体的实例构造函数必须确保所有实例字段在构造函数正常返回前都得到赋值。

**结构体和数组有什么区别？**

结合前面学习枚举时讨论过的数组，这里再区分一下。

| 对比     | 数组             | 结构体           |
| -------- | ---------------- | ---------------- |
| 主要作用 | 存储一组数据     | 组织多个相关成员 |
| 数据类型 | 通常是同一种类型 | 可以是不同类型   |
| 访问方式 | 下标 `[]`        | 成员名 `.`       |
| 示例     | `int[] scores`   | `Student stu`    |

例如：

数组：

```csharp
int[] scores = { 90, 85, 95 };
```

结构体：

```csharp
struct Student
{
    public string name;
    public int age;
    public double score;
}
```

数组是把多个成绩放在一起。

结构体是把一个学生的姓名、年龄、成绩组织在一起。

**结构体和类有什么区别？**

这是学习结构体必须了解的知识点。

C# 中，`struct` 和 `class` 都可以定义自己的数据类型。

但是，它们最重要的区别是：

**Struct（结构体）**

值类型

赋值时，通常复制整个值。

**Class（类）**

引用类型

赋值时，复制对象引用，两个变量可以指向同一个对象。

看一个实际例子。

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

Console.WriteLine(stu1.age);
Console.WriteLine(stu2.age);
```

输出：

```
18
20
```

为什么？

因为 `stu2 = stu1` 复制了 stu1 中的值。

修改 stu2，不会影响 stu1。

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

Console.WriteLine(stu1.age);
Console.WriteLine(stu2.age);
```

输出：

```
20
20
```

为什么？

因为 stu1 和 stu2 引用的是同一个对象。

修改 stu2.age，stu1.age 也会发生变化。

补充：值类型和引用类型的区别，不等于简单的栈和堆区别。结构体也可以作为类的字段或数组元素存储在其他对象内部。

**初学者需要掌握的知识点总结**

| 知识点     | 关键语法                 | 重要程度 |
| ---------- | ------------------------ | -------- |
| 定义结构体 | `struct Student`         | 必须掌握 |
| 创建变量   | `Student stu`            | 必须掌握 |
| 访问成员   | `stu.name`               | 必须掌握 |
| 成员赋值   | `stu.age = 18`           | 必须掌握 |
| 定义方法   | `public void ShowInfo()` | 必须掌握 |
| 构造函数   | `Student(...)`           | 建议掌握 |
| 结构体赋值 | `stu2 = stu1`            | 必须掌握 |
| 值类型特征 | 赋值复制值               | 必须掌握 |

总结

**Struct 是值类型，用来把多个相关的数据和操作组织成一个整体；Class 是引用类型，可以通过对象引用共享同一个对象。**


快速上手路径：

1. 写一个 Point struct，包含 X、Y 两个属性，体验赋值复制。
2. 给它加一个 readonly 方法，观察编译器行为。
3. 改成 readonly struct，感受不可变设计的约束。
4. 对比用 class 实现同样功能，体会“改一个变量是否影响另一个”的差异。


**Struct 入门测试**

**1. C# 使用哪个关键字定义结构体？**
- class
- struct
- enum
- void

**2. 如何访问结构体 stu 中的 age 成员？**
- stu[age]
- stu->age
- stu.age
- stu(age)

**3. 结构体属于哪一种数据类型？**
- 引用类型
- 值类型
- 字符串类型
- 数组类型

### 8.枚举类型入门

定义：枚举就是给一组整数赋予有意义的名称。
原因：通过类型系统区分不同类别的数值，将一组相关常量组织成独立的数据类型。
语法：

```csharp
enum 枚举名
{
    成员1,
    成员2,
    成员3
}
```

示例：

```csharp
// 表示方向
enum Direction
{
    Up = 0,
    Down = 1,
    Left = 2,
    Right = 3
}

// 实际上，C# 会自动给枚举成员分配整数值
enum Season 
{ 
    Spring, 
    Summer, 
    Autumn, 
    Winter 
}

Console.WriteLine((int)Season.Spring); // 0
Console.WriteLine((int)Season.Summer); // 1
Console.WriteLine((int)Season.Autumn); // 2
Console.WriteLine("春季为：{0}  夏季为：{1}  秋季为：{2}  冬季为：{3}",cj1, xj2, qj3, dj4);


// 还可以不连续指定
enum Level
{
    Easy = 1,
    Medium = 5,
    Hard = 10
}
```

注意：
1. enum是声明枚举类型的关键字
2. 枚举名和枚举成员推荐使用帕斯卡命名法
3. 默认情况下，第1个枚举成员的值取0，后面的每一个按1递增。
4. 如果没有指定后续成员的值，则会在前一个成员的基础上加 1。

使用枚举：
```csharp
Direction dir = Direction.Up;
Console.WriteLine(dir);  // 输出Up
```

常见应用：

枚举最大的价值之一，就是让程序判断条件更加直观。枚举常在 if 和 switch 中的应用

1. 判断用户选择的方向：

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

总结：

1. enum：定义枚举类型。
2. Week.Monday：访问枚举成员。
3. 默认从 0 开始：可以自己指定整数值。
4. (int)：枚举转换成整数。
5. ToString()：枚举转换成字符串。

测试题：

```
1. C# 定义枚举类型使用哪个关键字？
- class
- enum
- struct
- int


2. 下面枚举中，Tuesday 默认对应多少？
enum Week { Monday, Tuesday, Wednesday }
- 0
- 1
- 2
- 3


3. 下面代码输出什么？
enum Color { Red=5, Green, Blue }
Console.WriteLine((int)Color.Blue);
- 5
- 6
- 7
- 0


4. 哪种写法正确？
- Week day = Monday;
- int day = Week.Monday;
- Week day = Week.Monday;
- Week day = "Monday";


5. 枚举转换为字符串，常用哪个方法？
- ToInt()
- ToString()
- ParseInt()
- ConvertString()
```

### 子任务二 引用类型

### 9.object类型是什么？

object是C#中所有类型（包括所有的值类型和引用类型）的基类，C#中的所有类型都直接或间接地从object类中继承而来。对于一个object类型的变量可以赋任何类型的值。

```csharp
int x = 100;
object obj1;        //定义obj1对象
obj1 = x;
object obj2 = "China";  //定义obj2对象并赋初值
```

> object关键字是System.Object类的别名。

### 10.string类型是什么？

string类型表示一个Unicode字符序列，专门用于对字符串进行操作。string是System.String类的别名，在C#中string和String类型是等同的。

### 子任务三 值类型与引用类型的区别

### 11.值类型与引用类型有什么区别？

- **值类型**：直接存储其值，在栈中操作，编译时分配内存空间，占用预定长的字节数，访问速度快
- **引用类型**：存储对值的引用，在堆中分配存储单元，程序运行中动态分配内存，内存开销大、访问速度稍慢

> 引用类型类似于银行账户的钱在银行里，住户手中持有存折，要想取钱，需要凭借存折在银行支取。

### 子任务四 类型转换

### 12.什么是隐式转换？

隐式转换是系统默认的不需要加以声明就可以进行的转换。编译器不需要对转换进行详细的检查就能安全地执行转换。

**规则：** 任何一个源类型A，只要取值范围包含在目标类型B中，就可以隐式转化为类型B。

**C#中支持的隐式转换（表3-4）：**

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

```csharp
int i = 5;
long j = i;        //隐式转换
double d1 = 12.5f; //隐式转换
```

### 13.什么是显式转换（强制转换）？

显式转换需要用户明确地指定要转换的类型。

**格式：** `(类型标识符)表达式`

```csharp
(int)1.23;     //把double类型的1.23转换成int类型，结果为1
(int)2.58m;    //结果为2
```

> 注意：从float、double、decimal到整数的转换将通过舍入得到最接近的整型值，如果超出目标类型范围则出现转换异常。例如 `(int)2e10f` 将产生溢出错误。

### 14.Parse方法如何使用？

Parse方法可以将特定格式的字符串转换为数值型。

**格式：** `数值类型名称.Parse(字符串表达式)`

```csharp
int k = int.Parse("200");
float x = float.Parse("200.0");
```

> 注意：`int.Parse("200.0")` 会报错，因为"200.0"的格式不符合int类型。

### 15.Convert类的方法如何使用？

Convert类提供了一些方法，将一种基本数据类型转换为另一种基本数据类型。

```csharp
int k;
k = Convert.ToInt32("97");
char c1 = Convert.ToChar(k);
float f = Convert.ToSingle(k);
```

> Convert类支持的转换类型几乎涵盖C#中所有的基础类型：Boolean、Char、SByte、Byte、Int16、Int32、Int64、UInt16、UInt32、UInt64、Single、Double、Decimal、DateTime和String。

### 16.什么是装箱和拆箱？

**（1）装箱转换：** 将一个值类型的数据隐式地转换成一个对象类型的数据。就是创建一个object类型的实例，并把该值类型的值复制给这个object实例。

```csharp
int i = 10;
object obj = i;        //装箱（隐式）
object obj2 = (object)i; //装箱（显式）
```

**（2）拆箱转换：** 将一个引用类型的数据显式地转换成一个值类型数据。

```csharp
int i = 10;
object obj = i;        //装箱
int j = (int)obj;      //拆箱（必须显式转换）
```

> 拆箱转换必须执行显式转换，这是它与装箱转换的不同之处，并且在执行拆箱操作时，要符合类型一致的原则。


## 数据类型转换

C# 类型转换的 4 种方式

1.**隐式转换**：即自动转换。不需要写转换代码，编译器自动完成。

适用情况：小范围转大范围。当目标类型能够容纳原类型的所有数值时，通常可以自动转换。

```csharp
int a = 100;

double b = a;

Console.WriteLine(b);  // 100
```

常见情况：

| 原类型    | 目标类型   | 是否可以隐式转换 |
| ------ | ------ | -------- |
| int    | long   | 可以       |
| int    | double | 可以       |
| int    | float  | 可以       |
| float  | double | 可以       |
| byte   | int    | 可以       |
| double | int    | 不可以      |

注意：这里的大小不仅仅是占用字节数，还涉及数值范围和精度。

记忆：**能安全转换，编译器就可能自动帮你转换。**

2.使用 `(目标类型)`括号强转

当你需要把一个数值类型转换成另一个数值类型，而且不能隐式转换时，使用强制类型转换。


```csharp
double a = 3.14;
int b = (int)a;  // 3
```

```csharp
double a = 3.99;

int b = (int)a;

Console.WriteLine(b);  // 3
```

注意：这里不是四舍五入，而是直接截断小数部分。

再看一个例子：

```csharp
int a = 100;

byte b = (byte)a;

Console.WriteLine(b);  // 100
```

但是：

```csharp
int a = 300;

byte b = (byte)a;

Console.WriteLine(b);  // 44（默认非 checked 上下文）
```

因为 byte 的范围是 0～255，超出范围后会发生数值回绕。

记忆：**数值类型之间需要手动转换，优先考虑强制类型转换。**


**3. int.Parse()：字符串转数字**

当你确定字符串里面一定是合法数字时，使用 Parse。


记住一句话：合法数字不是说它看起来像数字，而是说它符合目标数据类型的转换规则。 例如 "123.45" 对 int.Parse() 不合法，但对 double.Parse() 就是合法的。



```csharp
string str = "123";

int num = int.Parse(str);

Console.WriteLine(num + 10);  // 133
```

但是，如果字符串不是合法数字：

```csharp
string str = "abc";

int num = int.Parse(str);
```

程序就会抛出 `FormatException` 异常。

适用场景：

- 字符串内容确定是合法数字。
- 你希望转换失败时直接报告异常。

这里的合法数字，指的是：字符串里面的内容，符合目标数据类型所要求的数字格式，能够成功转换成对应的数值。

注意：字符串 "123" 本身还是字符串，并不是整数。只是它的内容符合整数的格式。

一、什么样的字符串是合法数字？

以 int.Parse() 为例：

|字符串 |是否合法|原因|
|---|---|---|
|"123" |合法|正整数|
|"-123"|合法 |负整数|
|"0" |合法  |零|
|"123.5" |不合法 |包含小数点|
|"abc"  |不合法 |包含字母|
|"12abc" |不合法 |数字和字母混合|
|""  |不合法 |空字符串|
|"12 34" |不合法 |数字中间有空格|

这里说的合法，是针对 int.Parse() 而言。


二、通过代码理解

情况1：合法字符串，可以成功转换。
string str = "123";

int num = int.Parse(str);

Console.WriteLine(num + 10);  // 133


执行过程：
1. "123" 是字符串。
2. int.Parse() 检查字符串内容。
3. 发现符合整数格式。
4. 转换成整数 123。
情况2：不合法字符串，转换失败。
string str = "abc";

int num = int.Parse(str);

Console.WriteLine(num);


运行时会发生异常：

FormatException：格式异常。

因为 "abc" 不符合整数格式。
三、那么，如何判断字符串是否合法？
这就要用到我们刚才学习的 TryParse()。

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

假设用户输入 "abc"：

程序不会因为转换失败而抛出格式异常，而是进入 else。


四、给你一个小练习
下面哪一个字符串可以成功执行 int.Parse()？
请选择正确答案：
"123.45"
"2026"
"Hello123"
"12 34"





4.**TryParse 转换**

安全转换

转换失败不会抛出格式异常，而是返回 false。

```csharp
string s = "123";

int.TryParse(s, out int a);
```

**5. Convert.ToInt32()：通用转换**

例如：

```csharp
string str = "123";

int num = Convert.ToInt32(str);

Console.WriteLine(num);
```

看起来和 Parse 很像，但它有一个非常重要的区别：

```csharp
string str = null;

int a = int.Parse(str);          // 抛出异常
int b = Convert.ToInt32(str);    // 结果为 0
```

另外，Convert 还可以转换其他类型：

```csharp
double a = 3.8;

int b = Convert.ToInt32(a);

Console.WriteLine(b);  // 4
```

注意：Convert.ToInt32 对小数采用四舍五入规则（更准确地说是中点取偶数），而 `(int)` 是直接截断。

例如：

```csharp
Console.WriteLine((int)3.5);               // 3
Console.WriteLine(Convert.ToInt32(3.5));   // 4
Console.WriteLine(Convert.ToInt32(4.5));   // 4
```

**6. int.TryParse()：最推荐掌握的安全转换**

假设你让用户输入年龄：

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

这里重点理解：

```csharp
int.TryParse(str, out age)
```

它有两个作用：

1. 尝试将 str 转换成 int。
2. 转换成功返回 true，并把结果赋值给 age；失败返回 false，age 为 0。

因此：

**用户输入的数据不确定时，优先使用 TryParse。**



四种方法对比：一张表记住**

| 方法                  | 主要用途     | 转换失败            |
| ------------------- | -------- | --------------- |
| `(int)`             | 数值类型之间转换 | 可能截断或溢出         |
| `int.Parse()`       | 字符串转整数   | 抛出异常            |
| `Convert.ToInt32()` | 多种类型转整数  | 可能抛出异常，null 转 0 |
| `int.TryParse()`    | 字符串安全转整数 | 返回 false        |

还有一个很重要的知识点：

不同目标类型也有对应的方法。

```csharp
int.Parse("123");
double.Parse("3.14");
float.Parse("3.14");
decimal.Parse("3.14");
bool.Parse("true");
```

小测验


**1. 已知 double a = 3.14，需要将它转换成 int，直接去掉小数部分。**

- A. int.Parse(a)
- B. (int)a
- C. Convert.ToInt32(a)
- D. int.TryParse(a, out b)

**2. 用户通过 Console.ReadLine() 输入年龄，无法确定输入的内容是否合法。**

- A. int.Parse()
- B. (int)
- C. int.TryParse()
- D. Convert.ToInt32()

**3. 已知 string str = "123"，确定字符串是合法整数，需要转换成 int。**

- A. int.Parse(str)
- B. (int)str
- C. str.ToInt()
- D. int.TryParse(str)

**4. Convert.ToInt32(3.5) 的结果是什么？**

- A. 3
- B. 4
- C. 3.5
- D. 报错

**5. Convert.ToInt32(null) 的结果是什么？**

- A. 报错
- B. null
- C. 0
- D. -1

**类型转换口诀**

- 小范围转大范围：**隐式转换**
- 数值类型互相转换：**强制转换**
- 字符串确定合法：**Parse**
- 多种类型需要转换：**Convert**
- 用户输入不确定：**TryParse**
