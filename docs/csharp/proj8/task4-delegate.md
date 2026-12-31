---
title: 任务四 委托
description: 算法与程序设计《C#》项目八 面向对象编程 任务四 委托知识点总结。介绍委托概念与特点、delegate关键字声明委托、委托实例化与调用、多播委托（+/-运算符）、匿名方法，含完整代码示例和运行结果。
keywords: [C#, 委托, delegate, 多播委托, 匿名方法, Invoke, 方法引用, 对口升学]
sidebar_label: 任务四 委托
sidebar_position: 4
slug: /csharp/proj8/task4-delegate
tags: [C#, 项目八, 任务四, 对口升学]
---


## **一、什么是委托？**

在学习委托之前，我们先思考一个问题：

**如果我们想把一个方法交给另一个方法，让它在需要的时候调用，应该怎么做？**

例如，我们有一个计算器，里面有两个方法：

- `Add()`：负责计算两个数的和。
- `Subtract()`：负责计算两个数的差。

```csharp
static int Add(int a, int b)
{
    return a + b;
}

static int Subtract(int a, int b)
{
    return a - b;
}
```

正常情况下，我们需要直接调用方法：

```csharp
int result = Add(10, 5);
Console.WriteLine(result);
```

但是，如果我们希望把 `Add()` 或者 `Subtract()` 作为参数传递给另一个方法，让另一个方法决定调用哪个方法，就可以使用**委托（Delegate）**。

### **1. 委托的定义**

委托是一种特殊的类型，它可以保存符合指定方法签名的方法引用。

简单理解：

**委托就是一个可以存储方法，并且能够通过委托调用方法的类型。**

可以把委托理解成一个方法的代理人：

- 委托负责记录要调用哪个方法。
- 需要执行时，通过委托调用对应的方法。

委托就是事件的一种表示形式 —— 正确。事件本质上是基于委托的，event 是对委托的封装（限制外部直接调用/赋值）。从这个意义上说事件是委托的一种应用/表示形式。严格讲，委托和事件是不同概念：事件是对委托的封装，限制外部只能 +=/-=，不能直接调用或赋值。但“事件基于委托”“事件是委托的一种表现形式”这种说法在基础题里通常判为正确

## **二、委托的基本使用**

学习委托，我们先掌握三个步骤：

1. 声明委托类型。
2. 创建委托对象，并关联方法。
3. 通过委托调用方法。

### **1. 第一步：声明委托类型**

委托需要先声明，然后才能使用。

语法：

```csharp
delegate 返回值类型 委托名称(参数列表);
```

例如：

```csharp
delegate int Calculate(int a, int b);
```

这行代码是什么意思？

- `delegate`：声明委托的关键字。
- `int`：委托所关联的方法必须返回 `int` 类型。
- `Calculate`：委托类型的名称。
- `(int a, int b)`：委托所关联的方法必须接收两个 `int` 类型的参数。

注意：

**委托规定了方法的返回值类型和参数列表。**

凡是符合这个要求的方法，都可以交给这个委托管理。

### **2. 第二步：创建委托对象**

先定义两个符合委托要求的方法：

```csharp
static int Add(int a, int b)
{
    return a + b;
}

static int Subtract(int a, int b)
{
    return a - b;
}
```

创建委托对象：

```csharp
Calculate c1 = Add;
```

这行代码表示：

创建一个 `Calculate` 类型的委托对象 `c1`，让它关联 `Add` 方法。

也可以写成：

```csharp
Calculate c1 = new Calculate(Add);
```

两种写法效果相同。

### **3. 第三步：通过委托调用方法**

```csharp
int result = c1(10, 5);

Console.WriteLine(result);
```

输出：

```plaintext
15
```

这里虽然调用的是 `c1()`，但实际上执行的是 `Add()` 方法。

因为 `c1` 已经关联了 `Add` 方法。

### **4. 完整示例**

下面将三个步骤组合起来：

```csharp
using System;

// 1. 声明委托类型
delegate int Calculate(int a, int b);

class Program
{
    // 2. 定义符合委托要求的方法
    static int Add(int a, int b)
    {
        return a + b;
    }

    static int Subtract(int a, int b)
    {
        return a - b;
    }

    static void Main()
    {
        // 3. 创建委托对象，关联 Add 方法
        Calculate c1 = Add;

        // 4. 通过委托调用方法
        int result = c1(10, 5);

        Console.WriteLine(result);
    }
}
```

输出：

```plaintext
15
```

本节重点

记住委托的基本使用流程：

```plaintext
声明委托
   ↓
创建委托对象
   ↓
关联方法
   ↓
通过委托调用方法
```

## **三、理解委托的核心：方法必须符合签名**

前面我们声明了一个委托：

```csharp
delegate int Calculate(int a, int b);
```

那么，什么样的方法可以交给 `Calculate` 委托？

我们来看几个例子。

### **1. 符合要求的方法**

```csharp
static int Add(int a, int b)
{
    return a + b;
}
```

符合要求：

- 返回值是 `int`。
- 接收两个 `int` 参数。

所以可以关联：

```csharp
Calculate c1 = Add;
```

### **2. 返回值不符合要求**

```csharp
static double Multiply(int a, int b)
{
    return a * b;
}
```

不能关联：

```csharp
Calculate c1 = Multiply; // 错误
```

原因：

委托要求返回 `int`，而 `Multiply()` 返回 `double`。

### **3. 参数数量不符合要求**

```csharp
static int Add(int a, int b, int c)
{
    return a + b + c;
}
```

不能关联：

```csharp
Calculate c1 = Add; // 错误
```

原因：

委托要求两个参数，而方法有三个参数。

### **4. 参数类型不符合要求**

```csharp
static int Add(string a, string b)
{
    return 0;
}
```

不能关联：

```csharp
Calculate c1 = Add; // 错误
```

原因：

委托要求两个 `int` 参数，而方法接收两个 `string` 参数。

### **总结**

判断一个方法能不能交给某个委托，主要看：

| 判断内容  | 是否必须符合 |
| ----- | ------ |
| 返回值类型 | 是      |
| 参数数量  | 是      |
| 参数类型  | 是      |
| 参数顺序  | 是      |

这就是委托的**方法签名匹配规则**。


## 委托关联匿名方法

```csharp
using System;

public delegate void myDelegate(int n);

class Program
{
    static void Main()
    {
        myDelegate d = delegate(int n)
        {
            Console.WriteLine("匿名方法收到：" + n);
        };
        d(10);
    }
}
```
## **四、为什么需要委托？**

前面我们已经学会了委托的基本语法。

但是，为什么不直接调用方法，而要多写一个委托呢？

我们通过一个实际案例理解。

### **1. 没有使用委托**

假设我们需要编写一个计算器方法：

```csharp
static void Calculate(int a, int b)
{
    int result = a + b;

    Console.WriteLine(result);
}
```

这个方法只能计算两个数的和。

如果我们还需要计算差、乘积，就需要修改方法：

```csharp
static void Calculate(int a, int b, string type)
{
    int result = 0;

    if (type == "加法")
    {
        result = a + b;
    }
    else if (type == "减法")
    {
        result = a - b;
    }
    else if (type == "乘法")
    {
        result = a * b;
    }

    Console.WriteLine(result);
}
```

调用：

```csharp
Calculate(10, 5, "加法");
Calculate(10, 5, "减法");
Calculate(10, 5, "乘法");
```

这种方式可以实现功能，但计算逻辑都写在了同一个方法中。

### **2. 使用委托**

我们可以把具体的计算方法交给委托，让计算器方法不需要关心具体使用哪种计算方式。

```csharp
using System;

delegate int Calculate(int a, int b);

class Program
{
    static int Add(int a, int b)
    {
        return a + b;
    }

    static int Subtract(int a, int b)
    {
        return a - b;
    }

    static int Multiply(int a, int b)
    {
        return a * b;
    }

    // 接收委托作为参数
    static void Execute(int a, int b, Calculate method)
    {
        int result = method(a, b);

        Console.WriteLine(result);
    }

    static void Main()
    {
        Execute(10, 5, Add);
        Execute(10, 5, Subtract);
        Execute(10, 5, Multiply);
    }
}
```

输出：

```plaintext
15
5
50
```

这里最重要的是：

```csharp
static void Execute(int a, int b, Calculate method)
```

`Calculate method` 表示这个方法接收一个委托类型的参数。

调用：

```csharp
Execute(10, 5, Add);
```

相当于把 `Add` 方法交给 `Execute()`。

然后在 `Execute()` 内部：

```csharp
int result = method(a, b);
```

通过委托调用传递进来的方法。

**这就是委托非常重要的一个用途：把方法作为参数传递。**

## **五、委托可以关联多个方法吗？**

前面我们每次只让一个委托关联一个方法。

实际上，委托还可以同时关联多个方法。

这种委托叫作：**多播委托（Multicast Delegate）**。

### **1. 多播委托的基本使用**

先声明一个委托：

```csharp
delegate void MyDelegate();
```

注意：这里的委托没有返回值，也没有参数。

然后定义三个方法：

```csharp
static void Method1()
{
    Console.WriteLine("执行方法1");
}

static void Method2()
{
    Console.WriteLine("执行方法2");
}

static void Method3()
{
    Console.WriteLine("执行方法3");
}
```

创建委托对象：

```csharp
MyDelegate d = Method1;
```

使用 `+=` 继续添加方法：

```csharp
d += Method2;
d += Method3;
```

调用委托：

```csharp
d();
```

输出：

```plaintext
执行方法1
执行方法2
执行方法3
```

可以看到：

一次调用委托，三个方法都会依次执行。

完整代码

```csharp
using System;

// 1. 声明委托
delegate void MyDelegate();

class Program
{
    // 2. 定义三个方法
    static void Method1()
    {
        Console.WriteLine("执行方法1");
    }

    static void Method2()
    {
        Console.WriteLine("执行方法2");
    }

    static void Method3()
    {
        Console.WriteLine("执行方法3");
    }

    static void Main()
    {
        // 3. 创建委托，关联方法1
        MyDelegate d = Method1;

        // 4. 添加方法2和方法3
        d += Method2;
        d += Method3;

        // 5. 调用委托
        d();

        // 6. 移除方法2
        d -= Method2;

        Console.WriteLine("移除方法2后：");

        // 7. 再次调用委托
        d();
    }
}
```

示例2

```csharp
using System;

namespace ConsoleApplication3
{
    public class MyDelegate
    {
        // 方法1：打印到屏幕
        public static void ShowOnScreen(string message)
        {
            Console.WriteLine("【屏幕显示】" + message);
        }

        // 方法2：写入日志（这里用控制台模拟）
        public static void WriteToLog(string message)
        {
            Console.WriteLine("【写入日志】" + message);
        }

        // 方法3：发送邮件（用控制台模拟）
        public static void SendEmail(string message)
        {
            Console.WriteLine("【发送邮件】" + message);
        }

        // 定义委托：接收一个 string 参数，无返回值
        delegate void MessageHandler(string msg);

        static void Main(string[] args)
        {
            // 1. 绑定第一个方法
            MessageHandler handler = new MessageHandler(MyDelegate.ShowOnScreen);

            // 2. 用 += 添加更多方法
            handler += new MessageHandler(MyDelegate.WriteToLog);
            handler += new MessageHandler(MyDelegate.SendEmail);

            string msg = "系统升级完成";

            // 3. 调用多播委托：3个方法按顺序全部执行
            Console.WriteLine("--- 第一次调用 ---");
            handler(msg);

            // 4. 用 -= 移除“显示到屏幕”的方法
            handler -= new MessageHandler(MyDelegate.ShowOnScreen);

            // 5. 再次调用：只剩 日志 和 邮件
            Console.WriteLine("--- 移除后调用 ---");
            handler(msg);

            Console.Read();
        }
    }
}
```
示例3

```csharp
using System;

namespace ConsoleApplication2
{
    public class MyDelegate
    {
        // 方法1：数字乘以3
        public static void MultiplyBy3(double value)
        {
            double result = value * 3;

            Console.WriteLine("乘以3：{0} × 3 = {1}", value, result);
        }

        // 方法2：计算数字的平方
        public static void Square(double value)
        {
            double result = value * value;

            Console.WriteLine("求平方：{0} × {0} = {1}", value, result);
        }

        // 方法3：计算数字加10
        public static void Add10(double value)
        {
            double result = value + 10;

            Console.WriteLine("加10：{0} + 10 = {1}", value, result);
        }

        // 声明委托：接收一个 double 参数，无返回值
        delegate void MathsOp(double x);

        static void Main(string[] args)
        {
            // 1. 创建委托，关联第一个方法
            MathsOp operation = new MathsOp(MyDelegate.MultiplyBy3);

            // 2. 使用 += 添加其他方法
            operation += new MathsOp(MyDelegate.Square);
            operation += new MathsOp(MyDelegate.Add10);

            double x = 5.0;

            // 3. 调用多播委托
            Console.WriteLine("第一次调用：");
            operation(x);

            // 4. 使用 -= 移除乘以3的方法
            operation -= new MathsOp(MyDelegate.MultiplyBy3);

            // 5. 再次调用委托
            Console.WriteLine("\n移除方法后：");
            operation(x);

            Console.Read();
        }
    }
}
```
### **2. 使用 -= 移除方法**

如果不希望某个方法继续执行，可以使用 `-=` 移除。

```csharp
d -= Method2;
```

再次调用：

```csharp
d();
```

输出：

```plaintext
执行方法1
执行方法3
```

### **3. 多播委托的常用操作**

| 运算符  | 作用   |
| ---- | ---- |
| `=`  | 关联方法 |
| `+=` | 添加方法 |
| `-=` | 移除方法 |

注意：

多播委托按照调用列表中的顺序执行方法。

如果委托有返回值，调用多播委托时，最终得到的是最后一个执行方法的返回值，而不是所有方法返回值的集合。

## **六、委托与匿名方法**

前面我们定义方法时，都需要给方法起一个名字。

例如：

```csharp
static int Add(int a, int b)
{
    return a + b;
}
```

实际上，C# 允许我们不定义独立的命名方法，直接在委托关联的位置编写方法。

这就是匿名方法。

### **1. 匿名方法的语法**

```csharp
委托类型 变量名 = delegate(参数列表)
{
    // 方法体
};
```

例如：

```csharp
delegate int Calculate(int a, int b);

class Program
{
    static void Main()
    {
        Calculate c1 = delegate(int a, int b)
        {
            return a + b;
        };

        Console.WriteLine(c1(10, 5));
    }
}
```

输出：

```plaintext
15
```

这里：

```csharp
delegate(int a, int b)
{
    return a + b;
}
```

就是一个匿名方法。

它没有独立的方法名称，而是直接关联到委托对象。

### **2. 匿名方法有什么作用？**

当一个方法只需要使用一次，没有必要单独定义一个有名字的方法时，可以考虑使用匿名方法。



## 分析代码

```csharp
namespace ConsoleApplication2
{
    public class MyDelegate
    {
        public static void MultiplyBy2(double value)
        {
            double result = value * 2;
            Console.WriteLine("Multiplying by 2: {0} gives {1}", value, result);
        }

        public static void Squre(double value)
        {
            double result = value * value;
            Console.WriteLine("Squaring:{0} gives {1}", value, result);
        }

        delegate void MathsOp(double x);

        static void Main(string[] args)
        {
            MathsOp operation = new MathsOp(MyDelegate.MultiplyBy2);
            operation += new MathsOp(MyDelegate.Squre);
            double x = 5.0;
            operation(x);
            operation -= new MathsOp(MyDelegate.MultiplyBy2);
            operation(x);
            Console.Read();
        }
    }
}
```







## **七、委托与 Lambda 表达式**

在现代 C# 编程中，我们经常看到这样的代码：

```csharp
Calculate c1 = (a, b) => a + b;
```

这是什么？

它就是 Lambda 表达式。

Lambda 表达式可以用更加简洁的方式编写匿名函数。

### **1. Lambda 表达式的基本语法**

```csharp
(参数列表) => 表达式
```

其中：

- `()`：表示参数。
- `=>`：Lambda 运算符，可以理解为将参数传递给右侧的表达式。
- 右侧：表示要执行的代码。

### **2. 将匿名方法改成 Lambda 表达式**

原来的匿名方法：

```csharp
Calculate c1 = delegate(int a, int b)
{
    return a + b;
};
```

使用 Lambda 表达式：

```csharp
Calculate c1 = (int a, int b) => a + b;
```

还可以省略参数类型：

```csharp
Calculate c1 = (a, b) => a + b;
```

因为 C# 可以根据委托类型推断参数类型。

### **3. Lambda 表达式的完整示例**

```csharp
using System;

delegate int Calculate(int a, int b);

class Program
{
    static void Main()
    {
        // 使用 Lambda 表达式创建委托
        Calculate add = (a, b) => a + b;

        Calculate subtract = (a, b) => a - b;

        Calculate multiply = (a, b) => a * b;

        Console.WriteLine(add(10, 5));
        Console.WriteLine(subtract(10, 5));
        Console.WriteLine(multiply(10, 5));
    }
}
```

输出：

```plaintext
15
5
50
```

**注意：Lambda 表达式并不是委托本身，而是一种编写匿名函数的语法。它可以转换为兼容的委托类型。**

## **八、C# 内置委托：Action 和 Func**

前面我们每次使用委托，都需要自己声明：

```csharp
delegate int Calculate(int a, int b);
```

实际上，C# 已经提供了一些常用的内置委托类型。

最常见的就是：

- `Action`
- `Func`

### **1. Action 委托**

`Action` 用于表示没有返回值的方法。

例如：

```csharp
Action sayHello = () =>
{
    Console.WriteLine("你好，C#！");
};

sayHello();
```

输出：

```plaintext
你好，C#！
```

如果方法需要参数，也可以使用 Action。

```csharp
Action<string> print = (name) =>
{
    Console.WriteLine("你好，" + name);
};

print("小明");
```

输出：

```plaintext
你好，小明
```

再看一个例子：

```csharp
Action<int, int> show = (a, b) =>
{
    Console.WriteLine(a + b);
};

show(10, 5);
```

输出：

```plaintext
15
```

记住：

**Action 可以接收参数，但是没有返回值。**

### **2. Func 委托**

`Func` 用于表示有返回值的方法。

例如：

```csharp
Func<int, int, int> add = (a, b) =>
{
    return a + b;
};

int result = add(10, 5);

Console.WriteLine(result);
```

输出：

```plaintext
15
```

如何理解：

```csharp
Func<int, int, int>
```

从左往右看：

- 第一个 `int`：第一个参数类型。
- 第二个 `int`：第二个参数类型。
- 最后一个 `int`：返回值类型。

再看一个例子：

```csharp
Func<string, int> getLength = (str) =>
{
    return str.Length;
};

Console.WriteLine(getLength("Hello"));
```

输出：

```plaintext
5
```

### **3. Action 和 Func 的区别**

| 对比      | Action | Func     |
| ------- | ------ | -------- |
| 是否有返回值  | 没有     | 有        |
| 是否可以有参数 | 可以     | 可以       |
| 返回值类型   | void   | 最后一个泛型参数 |
| 常见用途    | 执行操作   | 计算并返回结果  |

记忆方法：

- `Action`：执行一个动作，不需要返回结果。
- `Func`：执行一个功能，需要返回结果。

## **九、委托的实际应用：简单的学生成绩处理**

我们通过一个稍微复杂的案例，把前面学习的知识串联起来。

假设我们有一个学生成绩数组：

```csharp
int[] scores = { 58, 75, 90, 45, 82 };
```

现在需要根据不同的条件筛选成绩：

1. 找出及格的成绩。
2. 找出优秀的成绩（90分及以上）。
3. 找出不及格的成绩。

如果每一种筛选方式都单独编写一个方法，会产生很多重复代码。

我们可以使用委托解决这个问题。

### **1. 编写判断方法**

```csharp
static bool IsPass(int score)
{
    return score >= 60;
}

static bool IsExcellent(int score)
{
    return score >= 90;
}

static bool IsFail(int score)
{
    return score < 60;
}
```

### **2. 声明筛选方法**

我们使用 `Func<int, bool>` 表示：

- 接收一个 `int` 类型参数。
- 返回一个 `bool` 类型结果。

```csharp
static void Filter(int[] scores, Func<int, bool> condition)
{
    foreach (int score in scores)
    {
        if (condition(score))
        {
            Console.WriteLine(score);
        }
    }
}
```

这里的 `condition` 就是一个委托。

### **3. 完整代码**

```csharp
using System;

class Program
{
    static bool IsPass(int score)
    {
        return score >= 60;
    }

    static bool IsExcellent(int score)
    {
        return score >= 90;
    }

    static bool IsFail(int score)
    {
        return score < 60;
    }

    static void Filter(int[] scores, Func<int, bool> condition)
    {
        foreach (int score in scores)
        {
            if (condition(score))
            {
                Console.WriteLine(score);
            }
        }
    }

    static void Main()
    {
        int[] scores = { 58, 75, 90, 45, 82 };

        Console.WriteLine("及格成绩：");
        Filter(scores, IsPass);

        Console.WriteLine("优秀成绩：");
        Filter(scores, IsExcellent);

        Console.WriteLine("不及格成绩：");
        Filter(scores, IsFail);
    }
}
```

输出：

```plaintext
及格成绩：
75
90
82
优秀成绩：
90
不及格成绩：
58
45
```

这个案例说明：

`Filter()` 方法不需要知道具体的筛选条件是什么。

它只负责遍历数组，而具体的判断工作交给传入的委托完成。

**这就是委托的价值：将执行流程和具体处理逻辑分离，提高代码的灵活性和复用性。**

## **十、委托的特点总结**

学完以上内容，我们来总结 C# 委托的核心特点。

| 特点           | 具体说明                      |
| ------------ | ------------------------- |
| 1. 类型安全      | 委托只能关联符合其方法签名要求的方法        |
| 2. 可以封装方法    | 委托可以保存方法引用，通过委托调用方法       |
| 3. 可以传递方法    | 可以把委托作为参数传递给其他方法          |
| 4. 可以作为返回值   | 方法可以返回一个委托对象              |
| 5. 支持多播      | 一个委托可以关联多个方法              |
| 6. 支持匿名方法    | 可以不定义独立的命名方法              |
| 7. 支持 Lambda | 可以使用简洁的 Lambda 语法创建委托     |
| 8. 支持内置委托    | 可以使用 Action 和 Func，减少重复声明 |

### **委托相关知识点对照表**

| 知识点             | 主要作用       |
| --------------- | ---------- |
| `delegate`      | 声明委托类型     |
| `=`             | 关联方法       |
| `+=`            | 添加关联方法     |
| `-=`            | 移除关联方法     |
| `delegate` 匿名方法 | 直接编写匿名函数   |
| `=>`            | Lambda 表达式 |
| `Action`        | 无返回值的委托    |
| `Func`          | 有返回值的委托    |

## **十一、课堂练习**

通过下面的练习，检查是否真正掌握了委托。

### **练习一：判断正误**

**1. 委托是一种特殊的变量，可以存储任意类型的数据。**

A. 正确

B. 错误

**2. 委托可以关联的方法，必须符合委托规定的返回值和参数要求。**

A. 正确

B. 错误

**3. Action 委托可以有返回值。**

A. 正确

B. 错误

**4. Func 委托最后一个泛型参数表示返回值类型。**

A. 正确

B. 错误

**5. 一个委托可以通过 += 关联多个方法。**

A. 正确

B. 错误

### **练习二：代码填空**

已知：

```csharp
using System;

// 声明委托
delegate int Calculate(int a, int b);

class Program
{
    static int Add(int a, int b)
    {
        return a + b;
    }

    static void Main()
    {
        // 创建委托对象，关联 Add 方法
        Calculate c1 = ________;

        // 通过委托调用方法
        int result = ________;

        Console.WriteLine(result);
    }
}
```

要求：

1. 补充代码，让委托关联 `Add` 方法。
2. 通过委托计算 20 + 10。
3. 写出最终输出结果。

### **练习三：编程题**

编写一个简单的计算器，要求：

1. 使用委托声明一个计算规则。
2. 编写加法、减法、乘法三个方法。
3. 使用委托分别关联三个方法。
4. 通过委托完成计算并输出结果。

## **十二、本章学习路线**

## **C# 委托知识体系**

1. **委托基础**

   理解委托是什么，掌握声明、关联、调用。
2. **委托签名**

   掌握返回值、参数数量、参数类型的匹配规则。
3. **委托作为参数**

   理解为什么可以把方法传递给另一个方法。
4. **多播委托**

   掌握 `+=` 和 `-=`。
5. **匿名方法和 Lambda**

   学会简化委托代码。
6. **Action 和 Func**

   掌握 C# 内置委托。
7. **实际应用**

   使用委托实现灵活的业务逻辑。

**给初学者的学习建议：**

第一次学习委托，不要急着记住所有语法。

建议先牢牢记住这一句话：

> 委托是一种可以保存方法引用的类型，可以通过委托调用方法，也可以把方法作为参数传递。

只要真正理解这句话，再逐步掌握 `delegate`、`+=`、`Action`、`Func` 和 Lambda 表达式，委托就不难了。