---
title: 任务三 接口
description: 算法与程序设计《C#》项目八 面向对象编程 任务三 接口知识点总结。介绍接口概念、interface关键字声明接口、接口的实现、显式接口成员实现、抽象类与接口的区别，含完整代码示例和运行结果。
keywords: [C#, 接口, interface, 接口声明, 接口实现, 显式接口, 抽象类, abstract, 多重继承, 对口升学]
sidebar_label: 任务三 接口
sidebar_position: 3
slug: /csharp/proj8/task3-interface
tags: [C#, 项目八, 任务三, 对口升学]
---


## 接口示例

```csharp
using System;

interface IPlayable
{
    void Play();
}

class Mp3Player : IPlayable
{
    public void Play()
    {
        Console.WriteLine("Mp3Player::Play()");
    }
}

class Phone : IPlayable
{
    public void Play()
    {
        Console.WriteLine("Phone::Play()");
    }
}

class Computer : IPlayable
{
    public void Play()
    {
        Console.WriteLine("Computer::Play()");
    }
}

class Program
{
    // 接收接口数组，统一调用
    static void PlayAll(IPlayable[] list)
    {
        foreach (var item in list)
            item.Play();
    }

    static void Main(string[] args)
    {
        // 1. 创建实现了接口的对象
        Mp3Player mp3 = new Mp3Player();
        Phone phone = new Phone();
        Computer computer = new Computer();

        // 2. 放进 IPlayable 数组（接口类型可以引用实现类对象）
        IPlayable[] devices = { mp3, phone, computer };

        // 3. 调用静态方法
        PlayAll(devices);
    }
}
```

## 接口可以继承其他接口

```csharp
using System;

// 基础接口：可播放
interface IPlayable
{
    void Play();
}

// 基础接口：可暂停
interface IPausable
{
    void Pause();
}

// 接口继承单个接口
interface IMusicPlayer : IPlayable
{
    void Next();   // 额外新增能力
}

// 接口继承多个接口（接口可以多继承）
interface IMediaPlayer : IPlayable, IPausable
{
    void Stop();   // 额外新增能力
}

// 类实现 IMusicPlayer：必须实现它自己 + 它继承的 IPlayable 的全部成员
class Mp3Player : IMusicPlayer
{
    public void Play()   { Console.WriteLine("Mp3Player::Play()"); }
    public void Next()   { Console.WriteLine("Mp3Player::Next()"); }
}

// 类实现 IMediaPlayer：必须实现 IMediaPlayer + IPlayable + IPausable 的全部成员
class VideoPlayer : IMediaPlayer
{
    public void Play()   { Console.WriteLine("VideoPlayer::Play()"); }
    public void Pause()  { Console.WriteLine("VideoPlayer::Pause()"); }
    public void Stop()   { Console.WriteLine("VideoPlayer::Stop()"); }
}

class Program
{
    static void Main(string[] args)
    {
        IMusicPlayer music = new Mp3Player();
        music.Play();     // 来自父接口 IPlayable
        music.Next();     // 来自 IMusicPlayer 自身

        IMediaPlayer video = new VideoPlayer();
        video.Play();     // 来自 IPlayable
        video.Pause();    // 来自 IPausable
        video.Stop();     // 来自 IMediaPlayer 自身
    }
}
```


## 问题

- A. 接口不能实例化 —— 正确。接口不能 new，只能由类实现后实例化实现类。
- B. 接口中声明的所有成员隐式地为 public 和 abstract —— 正确。接口成员默认就是 public abstract（传统 C# 中接口成员不能写访问修饰符，隐式为 public；且只有签名没有实现）。
- C. 接口默认的访问修饰符是 private —— 错误。接口本身的默认访问修饰符是 internal（命名空间下不写修饰符时），而接口成员默认是 public，绝不是 private。private 在接口中没有意义（传统接口成员必须公开）。
- D. 继承接口的任何非抽象类型都必须实现接口的所有成员 —— 正确。实现接口的普通类必须全部实现接口成员；如果不想实现，类本身必须声明为 abstract。
- A. 接口是一组规范和标准 —— 正确。接口定义契约，规定实现类必须提供哪些成员，但不规定如何实现。
- B. 接口可以约束类的行为 —— 正确。类实现接口就必须实现接口成员，从语法上约束了类的行为。
- C. 接口中只能含有未实现的方法 —— 错误（本题答案）。这个说法太绝对，至少在两个层面不成立：
接口成员不只是方法，还可以有属性、事件、索引器（如`string Name { get; set; }`）。
从 C# 8 开始，接口方法可以有默认实现（默认接口方法），并非“只能未实现”。
- D. 接口中的方法可以指定具体实现，也可以不指定具体实现 —— 正确。C# 8+ 支持默认接口实现：接口方法可以写方法体（默认实现），实现类也可以选择重写；也可以只写签名不写实现。这正是对 C 项的反驳。
- A. 在抽象类包含全部已经实现的方法的时候，抽象类可以实例化 —— 错误。一个类是否为抽象类，取决于有没有 abstract 修饰符，而不是有没有抽象方法。即使抽象类中所有方法都有实现，只要类本身声明为 abstract，就不能实例化。

- B. 子类可以同时实现多个抽象类 —— 错误。C# 是单继承，一个子类只能继承一个基类（抽象类本质上也是类）。只有接口可以同时实现多个。

- C. 使用 void 关键字标注一个抽象类 —— 错误。void 是方法返回类型关键字，和抽象类无关。声明抽象类用 abstract class，例如 abstract class Animal。

- D. 抽象基类可以包含已经实现的方法 —— 正确。抽象类完全可以包含带方法体的普通方法，供子类继承复用：

- A. 接口可以实例化 —— 错误。接口不能 new，只能由类实现后实例化实现类。

- B. 类只能实现一个接口 —— 错误。类可以实现多个接口（class A : IA, IB, IC），只是类本身只能继承一个基类。

- C. 接口的成员都必须是未实现的 —— 正确（传统 C# 语境下）。接口成员只有签名、没有方法体，具体实现由实现类负责。这正是接口"契约"的本质。

- D. 接口的成员前面可以加 private 访问修饰符 —— 错误（传统 C# 语境下）。接口成员隐式是 public，不能加 private。C# 8+ 虽允许接口成员写访问修饰符和默认实现，但传统基础考题不按此判断。

### 1.什么是接口？

接口（Interface）是C#的一种数据类型，属于引用类型。一个接口定义一个协议。接口可以包含方法、属性、事件和索引器，但**不能包含字段**，只描述成员的签名，不提供任何实现代码。具体实现由继承该接口的类来实现。

### 2.接口有哪些特征？

1. 接口类似于抽象基类，继承接口的任何非抽象类型都必须实现接口的所有成员。
2. **不能直接实例化**接口。
3. 接口可以包含事件、索引器、方法和属性。
4. 接口**不包含方法的实现**。
5. 类和结构可从**多个接口**继承。
6. 接口自身可从多个接口继承。

### 3.如何声明接口？

```csharp
[访问修饰符] interface 接口名
{
    // 接口成员
}
```

说明：
- 访问修饰符只能使用public和internal，默认为public。
- 接口名建议用大写字母**I**打头，如 `ImyInterface`。
- 接口成员不能包含常量、字段、构造函数和析构函数。
- 所有接口成员隐式具有public访问修饰符，不能添加任何访问修饰符。

### 4.接口声明示例

```csharp
interface ImyInterface
{
    string ID          // 编号（可读可写）
    {
        get;
        set;
    }
    string Name        // 姓名（可读可写）
    {
        get;
        set;
    }
    void ShowInfo();   // 显示定义的编号和姓名
}
```

### 5.如何实现接口？

一个类只能继承一个基类，但可以继承**任意多个接口**。声明实现接口的类时，在继承列表中包含接口名称，多个接口之间用逗号分隔：

```csharp
public class 类名 : 继承的接口列表
{
    // 成员内容
}
```

> 注意：接口的派生类必须实现该接口声明的**所有成员**。类中的对应成员必须是公共的、非静态的，并且与接口成员具有相同的名称和签名。

### 6.接口多重继承示例

```csharp
interface IPeople
{
    string Name { get; set; }
    string Sex { get; set; }
}
interface ITeacher : IPeople
{
    void teach();
}
interface IStudent : IPeople
{
    void study();
}
class Person : IPeople, ITeacher, IStudent
{
    string name = "";
    string sex = "";
    public string Name { get { return name; } set { name = value; } }
    public string Sex { get { return sex; } set { sex = value; } }
    public void teach()
    {
        Console.WriteLine(Name + " " + Sex + "教师");
    }
    public void study()
    {
        Console.WriteLine(Name + " " + Sex + "学生");
    }
}
```

### 7.什么是显式接口成员实现？

如果类实现两个接口，且这两个接口包含具有相同签名的成员，可以**显式地实现接口成员**，即使用接口名称和句点命名该类成员：

```csharp
interface ImyInterface1
{
    int Add();
}
interface ImyInterface2
{
    int Add();
}
class myClass : ImyInterface1, ImyInterface2
{
    int ImyInterface1.Add()         // 显式实现接口1
    {
        int x = 3, y = 5;
        return x + y;
    }
    int ImyInterface2.Add()         // 显式实现接口2
    {
        int x = 3, y = 5, z = 7;
        return x + y + z;
    }
}
```

调用：

```csharp
myClass myclass = new myClass();
ImyInterface1 imyinterface1 = myclass;
Console.WriteLine(imyinterface1.Add());    // 输出：8
ImyInterface2 imyinterface2 = myclass;
Console.WriteLine(imyinterface2.Add());    // 输出：15
```

> 注意：显式接口成员属于接口的成员而不是类的成员，不能使用类对象直接访问，只能通过接口对象来访问。显式接口成员实现中不能包含abstract、virtual、override或static修饰符。

### 8.抽象类与接口有什么区别？

抽象类使用 `abstract` 关键字声明：

```csharp
[修饰符] abstract class 类名 : 基类或接口
{
    // 类成员
}
```

抽象类和接口的区别：

| 特性 | 抽象类 | 接口 |
|---|---|---|
| 继承数量 | 只能直接继承一个抽象类 | 可以继承任意多个接口 |
| 成员实现 | 可以定义成员的实现 | 不可以定义实现 |
| 包含内容 | 字段、构造函数、析构函数、静态成员、常量 | 不能包含这些 |
| 成员访问级别 | 可以是private/protected/internal等 | 必须是public |
| 使用目的 | 主要用作对象系列的基类，共享主要特性 | 用于完成某些相同任务的类 |
| 实例化 | 不能直接实例化 | 不能直接实例化 |


## 一、接口是什么？
接口（Interface） 就像是一份契约或标准蓝图。

接口定义了一组方法、属性或事件的签名，但不提供具体的实现。

接口是对类提出的要求。

简单来说，接口告诉类“你应该做什么”，而不关心你“具体是怎么做的”。

## 定义接口的语法

```csharp
// 接口定义规范：接口名前缀统一用 I（约定俗成，便于区分）
public interface 接口名
{
    // 1. 方法（只有声明，没有方法体，无 {}）
    返回值类型 方法名(参数列表);
    
    // 2. 属性（只有声明，无实现，本质是抽象属性）
    属性类型 属性名 { get; set; } // get/set 表示属性的访问权限规范
    
    // 注意：接口中不能有字段（如 int age; 会报错）、不能有构造函数、不能有具体实现
}
```


1. 接口声明

```csharp
public interface I可绘制
{
    // 只有方法声明，没有实现
    void 绘制();
    string 获取颜色();
    
    // 属性也可以定义在接口中
    string 名称 { get; set; }
}

2. 接口实现

public class 圆形 : I可绘制
{
    public string 名称 { get; set; }
    
    public void 绘制()
    {
        Console.WriteLine($"绘制圆形: {名称}");
    }
    
    public string 获取颜色()
    {
        return "红色";
    }
}
​
public class 矩形 : I可绘制
{
    public string 名称 { get; set; }
    
    public void 绘制()
    {
        Console.WriteLine($"绘制矩形: {名称}");
    }
    
    public string 获取颜色()
    {
        return "蓝色";
    }
}
```

## 接口的特点

1. 抽象性（无实现）：接口中所有方法、属性只有“声明”，没有具体代码（无方法体{}），不能直接实例化（不能 new 接口对象，如 new ISpeakable(); 会报错）。

2. 强制性（契约约束）：类/结构体一旦实现接口，就必须全部实现接口中所有的方法、属性，缺一不可，否则编译报错（相当于“签了协议必须履行所有义务”）。

3. 解耦性（面向规范编程）：接口只关心“做什么”，不关心“怎么做”，实现类可以自由定义具体逻辑。同时解决C#类“不能多继承”的限制（一个类可以实现多个接口）。

1. 接口中只能定义**抽象成员**（方法、属性、索引器、事件），且默认是 `public`（不能加 `private`/`protected`）；
2. 类通过 `:` 实现接口，必须实现接口中所有成员；
3. 一个类可以实现**多个接口**（弥补 C# 单继承的不足）；
4. 接口不能被实例化，只能声明变量指向实现类的对象。

#### 对比你之前学的抽象类：
| 特性                | 抽象类                  | 接口                    |
|---------------------|-------------------------|-------------------------|
| 成员实现            | 可包含有实现的成员      | 所有成员都无实现        |
| 继承/实现           | 单继承                  | 多实现                  |
| 构造函数            | 可以有                  | 不能有                  |
| 访问修饰符          | 可自定义（public/private） | 只能public（默认）|

### 二、实战示例：用接口实现图形面积计算
我们定义一个 `IShape` 接口（接口名通常以 `I` 开头，是行业规范），约定「所有图形都必须实现计算面积的方法」，然后让 `Rectangle`、`Circle` 类实现这个接口。

#### 完整可运行代码
```csharp
using System;

// 定义接口：约定"计算面积"的行为规范
// 接口名以I开头，是C#的命名规范
interface IShape
{
    // 接口中只定义方法签名，无实现（甚至不需要abstract关键字）
    // 所有成员默认public，不能加修饰符
    double GetArea();
    
    // 可选：再定义一个获取图形名称的属性（补充规范）
    string Name { get; }
}

// 矩形类：实现IShape接口（必须实现接口的所有成员）
class Rectangle : IShape
{
    // 矩形特有字段
    private double _width;
    private double _height;
    
    // 构造函数：初始化矩形的宽和高
    public Rectangle(string name, double width, double height)
    {
        Name = name;
        // 简单校验：避免非法值
        if (width < 0 || height < 0)
            throw new ArgumentException("宽/高不能为负数");
        _width = width;
        _height = height;
    }
    
    // 实现接口的属性：图形名称
    public string Name { get; }
    
    // 实现接口的核心方法：计算矩形面积
    public double GetArea()
    {
        return _width * _height;
    }
}

// 圆形类：实现IShape接口
class Circle : IShape
{
    // 圆形特有字段
    private double _radius;
    
    // 构造函数
    public Circle(string name, double radius)
    {
        Name = name;
        if (radius < 0)
            throw new ArgumentException("半径不能为负数");
        _radius = radius;
    }
    
    // 实现接口的属性
    public string Name { get; }
    
    // 实现接口的核心方法：计算圆形面积
    public double GetArea()
    {
        return Math.PI * Math.Pow(_radius, 2);
    }
}

// 测试类
class Program
{
    static void Main()
    {
        // 接口变量指向实现类对象（多态特性）
        IShape rectangle = new Rectangle("长方形", 5, 3);
        IShape circle = new Circle("圆形", 4);
        
        // 调用接口约定的方法，自动执行子类的实现
        Console.WriteLine($"{rectangle.Name} 的面积：{rectangle.GetArea():F2}");
        Console.WriteLine($"{circle.Name} 的面积：{circle.GetArea():F2}");
        
        // 扩展：接口的多态优势——统一处理所有图形
        IShape[] shapes = { rectangle, circle, new Rectangle("正方形", 4, 4) };
        Console.WriteLine("\n批量计算面积：");
        foreach (var shape in shapes)
        {
            Console.WriteLine($"{shape.Name}：{shape.GetArea():F2}");
        }
        
        Console.ReadKey();
    }
}
```

### 三、代码关键部分解释
1. **接口 `IShape` 的设计**：
   - 只定义了两个「行为规范」：`GetArea()` 方法（计算面积）和 `Name` 属性（获取图形名称）；
   - 没有任何实现代码，只告诉所有实现类：“你必须有这两个成员”。

2. **子类实现接口的规则**：
   - `Rectangle` 和 `Circle` 都通过 `:` 实现 `IShape` 接口；
   - 必须**全部实现**接口中的成员（少一个都会编译报错）；
   - 实现的成员必须和接口签名完全一致（比如 `GetArea()` 必须返回 `double`，无参数）。

3. **接口的多态特性**：
   - 可以用接口类型的变量（`IShape`）指向任何实现类的对象（`Rectangle`/`Circle`）；
   - 调用 `rectangle.GetArea()` 时，会自动执行 `Rectangle` 类的实现；
   - 优势：可以统一处理所有实现了 `IShape` 的图形（比如示例中的数组遍历），新增图形（如三角形）只需实现 `IShape`，无需修改原有代码。

4. **运行结果**：
   ```
   长方形 的面积：15.00
   圆形 的面积：50.27

   批量计算面积：
   长方形：15.00
   圆形：50.27
   正方形：16.00
   ```

### 四、进阶：接口的多实现（弥补单继承）
接口的一大优势是支持多实现，比如我们新增一个 `IPerimeter` 接口（计算周长），让矩形同时实现 `IShape` 和 `IPerimeter`：
```csharp
// 新增：计算周长的接口
interface IPerimeter
{
    double CalculatePerimeter();
}

// 矩形同时实现两个接口
class Rectangle : IShape, IPerimeter
{
    // 原有代码不变...
    
    // 实现IPerimeter接口的方法：计算矩形周长
    public double CalculatePerimeter()
    {
        return 2 * (_width + _height);
    }
}

// 测试多接口
class Program
{
    static void Main()
    {
        Rectangle rect = new Rectangle("长方形", 5, 3);
        Console.WriteLine($"周长：{rect.CalculatePerimeter():F2}"); // 输出：16.00
    }
}
```

### 总结
1. **接口的本质**：是一份「行为契约」，只定义规则（成员签名），不实现逻辑，强制实现类遵循统一规范；
2. **核心优势**：支持多实现、解耦行为定义和实现、实现多态（接口变量统一处理不同实现类）；
3. **面积示例核心**：`IShape` 约定“所有图形要能算面积、能获取名称”，`Rectangle`/`Circle` 各自实现具体的计算逻辑，既统一了接口，又保留了个性化实现。

对比之前的抽象类，接口更纯粹地专注于「行为规范」，而抽象类更适合「既有通用实现，又有强制规范」的场景。在实际开发中，接口常用于定义功能标准（比如 `IDisposable`、`IEnumerable`），是实现代码解耦和扩展的重要手段。







### 1. **只声明，不实现**
```csharp
public interface IAnimal
{
    void MakeSound();      // 方法声明
    string Name { get; set; }  // 属性声明
    event EventHandler OnEat;  // 事件声明
    string this[int index] { get; set; }  // 索引器声明
}
```

### 2. **可以被多个类实现**（解决多重继承问题）
```csharp
public class Bird : IFlyable, IRunnable  // 实现多个接口
{
    public void Fly() 
    {
        Console.WriteLine("鸟儿飞翔");
    }
    
    public void Run() 
    {
        Console.WriteLine("鸟儿奔跑");
    }
}
```

### 3. **不能包含字段和构造函数**
```csharp
public interface IExample
{
    // ❌ 错误：接口不能包含字段
    // private int _age;
    
    // ❌ 错误：接口不能有构造函数
    // public IExample() { }
    
    // ✓ 正确：可以定义属性
    int Age { get; set; }
}
```
1. 纯规范，无实现
```csharp
public interface I可比较
{
    // 接口不能包含字段
    // 不能有：int x; 
    
    // 接口不能包含具体实现
    // 不能有：void 方法() { Console.WriteLine("实现"); }
    
    // 只能包含声明：
    int 比较(object 其他对象);
}
```
2. 多继承优势
```csharp
public interface I可序列化
{
    string 序列化();
}
​
public interface I可克隆
{
    object 克隆();
}
​
// 一个类可以实现多个接口
public class 文档 : I可序列化, I可克隆
{
    public string 序列化()
    {
        return "文档序列化数据";
    }
    
    public object 克隆()
    {
        return new 文档();
    }
}
```
3. 接口可以继承接口
```csharp
public interface I动物
{
    void 移动();
}

public interface I哺乳动物 : I动物  // 接口继承接口
{
    void 哺乳();
}

public class 狗 : I哺乳动物
{
    public void 移动()
    {
        Console.WriteLine("狗用四条腿跑");
    }
    
    public void 哺乳()
    {
        Console.WriteLine("狗妈妈喂奶");
    }
}
```