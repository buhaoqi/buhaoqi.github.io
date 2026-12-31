---
title: 任务一 类的继承
description: 算法与程序设计《C#》项目八 面向对象编程 任务一 类的封装与继承知识点总结。介绍封装概念与目的、属性声明语法、get/set访问器、访问修饰符（public/private/protected/internal/protected internal）、继承概念与原则、派生类声明、base关键字、继承中的构造函数与析构函数，含完整代码示例。
keywords: [C#, 封装, 继承, 属性, get, set, 访问修饰符, public, private, protected, internal, 派生类, base关键字, 构造函数, 对口升学]
sidebar_label: 任务一 类的继承
sidebar_position: 1
slug: /csharp/proj8/task1-inheritance
tags: [C#, 项目八, 任务一, 对口升学]
---


## 一、什么是继承

继承是一种面向对象编程机制：一个类可以基于另一个类定义，从而复用已有成员，并在此基础上扩展功能。

- **基类（父类）**：被继承的类，提供通用成员。
- **派生类（子类）**：继承基类的类，可以使用基类可访问的成员，也可以添加自己的成员或重写允许重写的方法。

例如：`Dog` 和 `Cat` 都是动物，可以继承 `Animal` 中共同的属性和方法。

### 继承语法

```csharp
class Animal
{
    public string Name { get; set; }

    public void Eat()
    {
        Console.WriteLine("动物正在吃东西");
    }
}

class Dog : Animal
{
    public void Bark()
    {
        Console.WriteLine("汪汪");
    }
}
```

```csharp
Dog dog = new Dog();

dog.Name = "旺财"; // 使用继承来的属性
dog.Eat();         // 使用继承来的方法
dog.Bark();        // 调用子类自己的方法
```

**记住：** 使用冒号 `:` 表示继承。一个类只能直接继承一个类，但可以实现多个接口。继承具有传递性：如果 `B : A`、`C : B`，那么 `C` 也能使用沿继承链可访问的 `A` 的成员。

## 二、继承成员与访问权限

子类可以使用基类中允许访问的实例成员。

| 基类成员访问级别 | 子类能否访问 | 说明 |
|---|---|---|
| `public` | 能 | 类内外都可以访问 |
| `protected` | 能 | 基类及其派生类内部可以访问 |
| `private` | 不能直接访问 | 成员仍属于基类部分，但派生类不能直接访问 |

> 注意：不要把“不能访问”理解成“基类对象中不存在”。基类的私有字段仍然是基类自身状态的一部分，只是子类不能直接使用它。

### protected 示例

```csharp
class Father
{
    protected int age = 40;

    public void ShowInfo()
    {
        Console.WriteLine(age);
    }
}

class Child : Father
{
    public void ShowAge()
    {
        Console.WriteLine(age); // 子类可以访问 protected 成员
    }
}
```

`protected` 适合基类向派生类开放内部数据或行为，但不希望普通外部代码直接访问的场景。

## 三、父类类型与子类对象

常见的两种声明方式：

```csharp
Dog dog = new Dog();
Animal animal = new Dog();
```

- `Dog dog = new Dog()`：可以调用 `Dog` 自己新增的成员，也可以调用继承来的成员。
- `Animal animal = new Dog()`：变量按 `Animal` 类型使用，只能直接访问 `Animal` 声明的成员；如果成员是虚方法，实际执行哪个版本由对象的运行时类型决定。

第二种写法可以让不同子类对象通过同一个基类类型进行统一管理，是多态的重要基础。

## 四、构造函数与 base 关键字

### 1. 子类不会继承父类构造函数

构造函数用于初始化对象。子类有自己的构造函数，但创建子类对象时，必须先完成基类部分的初始化。

**构造函数执行顺序：基类 → 派生类。**

```csharp
class Animal
{
    public Animal()
    {
        Console.WriteLine("基类构造函数");
    }
}

class Dog : Animal
{
    public Dog()
    {
        Console.WriteLine("派生类构造函数");
    }
}

// new Dog() 的输出：
// 基类构造函数
// 派生类构造函数
```

如果子类构造函数没有写 `: base(...)`，编译器会尝试调用基类的无参构造函数。

### 2. 调用父类无参构造函数

```csharp
class Animal
{
    public Animal()
    {
        Console.WriteLine("Animal()");
    }
}

class Dog : Animal
{
    public Dog() : base()
    {
        Console.WriteLine("Dog()");
    }
}
```

`base()` 可以显式调用父类无参构造函数；省略时，编译器会隐式调用。

### 3. 调用父类有参构造函数

如果基类只有有参构造函数，没有无参构造函数，子类必须通过 `base(参数)` 指定调用哪个基类构造函数。

```csharp
class Animal
{
    public string Name { get; }

    public Animal(string name)
    {
        Name = name;
    }
}

class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }
}

Dog dog = new Dog("旺财");
Console.WriteLine(dog.Name); // 旺财
```

### 4. base 的其他用途

`base` 用于在派生类中访问基类的成员，常见用途：

```csharp
base.SomeProperty; // 访问基类属性
base.SomeMethod(); // 调用基类方法
```

当派生类重写了基类虚方法，并且还需要执行基类原有逻辑时，可以调用 `base.方法名()`。

## 五、方法继承、隐藏与重写

普通方法不会像构造函数那样自动逐层执行。调用时会根据成员声明、变量的编译时类型以及是否使用虚方法分派来决定执行哪个版本。

### 1. 子类没有定义同名方法

子类可以直接使用继承来的方法：

```csharp
class Animal
{
    public void Eat()
    {
        Console.WriteLine("动物吃东西");
    }
}

class Dog : Animal
{
}

Dog dog = new Dog();
dog.Eat(); // 动物吃东西
```

### 2. virtual 和 override：重写

基类使用 `virtual` 声明允许重写的方法，派生类使用 `override` 提供新实现。

```csharp
class Animal
{
    public virtual void Speak()
    {
        Console.WriteLine("动物发出声音");
    }
}

class Dog : Animal
{
    public override void Speak()
    {
        Console.WriteLine("汪汪");
    }
}

Animal animal = new Dog();
animal.Speak(); // 汪汪
```

**重点：** `override` 调用的是派生类重写后的版本，不会自动先执行基类版本。若还要执行基类逻辑，必须手动调用：

```csharp
public override void Speak()
{
    base.Speak();
    Console.WriteLine("汪汪");
}
```

### 3. new：隐藏

`new` 表示派生类定义了一个同名成员来隐藏基类成员。它不是重写，调用结果取决于变量的编译时类型。

```csharp
class Animal
{
    public void Speak()
    {
        Console.WriteLine("Animal");
    }
}

class Dog : Animal
{
    public new void Speak()
    {
        Console.WriteLine("Dog");
    }
}

Animal a = new Dog();
Dog d = new Dog();

a.Speak(); // Animal
d.Speak(); // Dog
```

### 4. 三种情况对比

| 情况 | 关键字 | 调用依据 | 是否多态分派 |
|---|---|---|---|
| 普通方法/隐藏 | 无或 `new` | 变量的编译时类型 | 否 |
| 虚方法重写 | `virtual` + `override` | 对象的运行时类型 | 是 |
| 子类未定义该方法 | 继承 | 沿继承链查找可访问成员 | 取决于该成员是否为虚方法 |

## 六、抽象类与抽象成员（abstract）

抽象类用于表达一类对象的共同特征，但它本身不完整，不能直接创建对象。抽象成员只声明规则，不提供具体实现，要求非抽象派生类实现它。

### 1. 抽象类和抽象方法

```csharp
abstract class Shape
{
    public abstract double GetArea();
}

class Circle : Shape
{
    public double Radius { get; set; }

    public override double GetArea()
    {
        return Math.PI * Radius * Radius;
    }
}

class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }

    public override double GetArea()
    {
        return Width * Height;
    }
}
```

```csharp
// Shape shape = new Shape(); // 错误：抽象类不能实例化

Shape s1 = new Circle { Radius = 2 };
Shape s2 = new Rectangle { Width = 3, Height = 4 };

Console.WriteLine(s1.GetArea());
Console.WriteLine(s2.GetArea());
```

要点：

- 抽象类使用 `abstract class` 声明，不能直接 `new`。
- 抽象方法没有方法体，以分号结束。
- 非抽象子类必须使用 `override` 实现继承来的抽象成员。
- 抽象类也可以包含普通字段、属性、构造函数和已实现的方法。

### 2. 抽象属性

抽象属性只声明访问器，不提供具体实现：

```csharp
abstract class Person
{
    public abstract string Name { get; set; }
    public abstract int Age { get; }
}

class Student : Person
{
    private string _name;
    private int _age;

    public Student(string name, int age)
    {
        _name = name;
        _age = age;
    }

    public override string Name
    {
        get { return _name; }
        set { _name = value; }
    }

    public override int Age
    {
        get { return _age; }
    }
}
```

**注意：** 抽象属性不是字段，不能写成 `abstract string Name = "";`。子类实现时必须提供基类所声明的访问器；基类声明了 `get; set;`，子类就要实现两者。

### 3. 普通继承与抽象类对比

| 普通基类 | 抽象基类 |
|---|---|
| 可以直接实例化（满足构造条件时） | 不能直接实例化 |
| 可以提供完整实现供子类复用 | 可以声明必须由子类实现的抽象成员 |
| 子类是否重写虚方法由需求决定 | 非抽象子类必须实现所有未实现的抽象成员 |

## 七、sealed：密封，限制继承或重写

`sealed` 的作用是限制后续扩展。

### 1. 密封类

密封类不能作为其他类的基类，但自身可以正常创建对象。

```csharp
sealed class FinalClass
{
    public void Show()
    {
        Console.WriteLine("密封类");
    }
}

FinalClass obj = new FinalClass(); // 可以实例化

// class Child : FinalClass { } // 错误：不能继承密封类
```

### 2. 密封重写方法

`sealed` 修饰重写成员时，必须与 `override` 一起使用，阻止更下一级的子类继续重写。

```csharp
class Animal
{
    public virtual void Speak()
    {
        Console.WriteLine("动物声音");
    }
}

class Dog : Animal
{
    public sealed override void Speak()
    {
        Console.WriteLine("汪汪");
    }
}

class Puppy : Dog
{
    // public override void Speak() { } // 错误：该方法已被密封
}
```

## 八、static 与继承的关系

`static` 表示成员属于类型本身，而不是某个对象实例。静态成员不支持 `virtual`/`override` 这种实例多态重写机制。

### 1. 静态成员

```csharp
class Parent
{
    public static void Show()
    {
        Console.WriteLine("Parent");
    }
}

class Child : Parent
{
}

Parent.Show();
Child.Show(); // 可以通过派生类名访问继承来的静态成员，但它仍是 Parent.Show
```

如果派生类声明同名静态成员，可以用 `new` 隐藏基类成员；这不是重写，也没有运行时多态分派。

```csharp
class Child : Parent
{
    public new static void Show()
    {
        Console.WriteLine("Child");
    }
}
```

### 2. 静态类

静态类不能实例化，也不能被继承；静态类中的成员必须是静态成员。

```csharp
static class Tool
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}

Console.WriteLine(Tool.Add(1, 2));
```

## 九、static 与 sealed 的区别

| 对比 | `static class` | `sealed class` |
|---|---|---|
| 能否实例化 | 不能 | 能 |
| 能否被继承 | 不能 | 不能 |
| 成员特点 | 静态类成员必须是静态的 | 可以有实例成员和静态成员 |
| 主要用途 | 封装无需对象的工具功能 | 允许创建对象，但不允许继续派生 |

**记忆：** `static` 类不能创建对象；`sealed` 类可以创建对象，但不能被继承。

## 十、构造函数与析构函数执行顺序

创建派生类对象时，构造函数按继承层次从基类到派生类执行：

**基类 → 中间派生类 → 最终派生类**

C# 中析构函数（终结器）执行时，派生类终结器先于基类终结器。终结器由垃圾回收机制安排执行，不能把它当作确定时间执行的普通清理方法。

## 十一、重点速记

1. 继承用冒号 `:`，一个类只能直接继承一个类。
2. 子类可以访问基类的 `public`、`protected` 成员，不能直接访问基类的 `private` 成员。
3. 子类不继承父类构造函数；创建子类对象时会先调用基类构造函数。
4. `base(...)` 调用基类构造函数；`base.Method()` 调用基类方法。
5. `virtual` 表示允许重写，`override` 表示重写，`new` 表示隐藏。
6. `abstract` 用于定义不能直接实例化的抽象类及必须实现的抽象成员。
7. `sealed class` 禁止继承；`sealed override` 禁止后续子类继续重写。
8. `static` 成员属于类型，不支持实例虚方法的重写和多态分派。

## 十二、综合练习：判断输出

```csharp
class BaseClass
{
    public virtual bool MethodA()
    {
        return true;
    }

    public virtual string MethodB()
    {
        return "0";
    }
}

class Class1 : BaseClass
{
    public override bool MethodA()
    {
        return false;
    }

    public override string MethodB()
    {
        return "1";
    }
}

class Class2 : Class1
{
    public new string MethodB()
    {
        return "2";
    }
}

class Program
{
    static void Main()
    {
        Class2 obj = new Class2();

        Console.WriteLine(obj.MethodA());
        Console.WriteLine(obj.MethodB());
    }
}
```

**输出：**

```text
False
2
```

**分析：**

- `MethodA()`：`Class2` 没有重新定义它，因此沿继承链使用 `Class1` 重写的版本，返回 `false`。
- `MethodB()`：`Class2` 使用 `new` 隐藏了基类版本；变量类型是 `Class2`，因此调用 `Class2.MethodB()`，返回 `"2"`。


## 析构函数



- **A. 一个类中只能有一个析构函数** —— 正确。析构函数不能重载，一个类只能定义一个析构函数。
- **B. 析构函数可以被继承和重载** —— **错误**（本题答案）。析构函数**不能被继承，也不能被重载**。每个类只能有自己唯一的一个析构函数，且不能带参数，因此无法重载。
- **C. 析构函数的名字与类名相同，只是在前面加一个“~”** —— 正确。语法就是 `~ClassName()`。
- **D. 析构函数没有任何参数，也不返回任何值** —— 正确。析构函数不能带参数，也没有返回类型（连 `void` 都不能写）。


**析构函数（Destructor）** 是 C# 类中的一种特殊方法，用于在对象**被垃圾回收、生命周期结束时**清理该对象占用的**非托管资源**（如文件句柄、数据库连接、网络连接等）。

基本语法

```csharp
class MyClass
{
    ~MyClass()   // 类名前加 ~
    {
        // 清理非托管资源
    }
}
```

主要特点

- **名称**：`~类名`
- **无参数、无返回值**（连 `void` 都不写）
- **不能有访问修饰符**（不能写 `public`、`private`）
- **不能重载**：一个类只能有一个析构函数
- **不能继承或重写**
- **不能手动调用**：由垃圾回收器（GC）在回收对象时调用，时机不确定

什么时候执行

析构函数**不是**对象离开作用域就立即执行，而是由 GC 在回收该对象内存之前调用，具体时机不可控。程序退出时也不保证所有析构函数都会执行。

```csharp
class Program
{
    static void Main()
    {
        MyClass obj = new MyClass();
        // obj 何时被析构？不确定，取决于 GC
    }
}
```

本质用途与局限

析构函数主要用于**清理非托管资源**。但存在问题：

- 调用时机不确定，资源可能长时间被占用
- 带析构函数的对象回收更慢（需经过终结队列，可能触发两次回收）
- 析构函数中抛异常会导致进程崩溃

更推荐的做法：`IDisposable`

现代 C# 中，释放非托管资源的标准做法是实现 `IDisposable` 接口，配合 `using` 语句**确定性释放**：

```csharp
class MyResource : IDisposable
{
    private IntPtr handle;

    public void Dispose()
    {
        if (handle != IntPtr.Zero)
        {
            // 释放非托管资源
            handle = IntPtr.Zero;
        }
        GC.SuppressFinalize(this);   // 已手动释放，无需再走析构
    }

    ~MyResource()   // 兜底
    {
        Dispose();
    }
}
```

使用：

```csharp
using (var r = new MyResource())
{
    // 使用资源
}   // 离开作用域自动调用 Dispose()，立即释放
```

与构造函数对比

| | 构造函数 | 析构函数 |
|---|---|---|
| 调用时机 | 创建对象时 | GC 回收对象前，时机不确定 |
| 是否自动 | 自动 | 自动（但时机不可控） |
| 参数 | 可以有 | 不能有 |
| 重载 | 可以 | 不能 |
| 访问修饰符 | 可以写 | 不能写 |
| 返回值 | 无 | 无 |

总结

析构函数是对象被 GC 回收前的**最后清理机会**，用于兜底释放非托管资源。但实际开发中应优先使用 `IDisposable` 加 `using` 实现确定性释放，析构函数只作为防止资源泄漏的保险。