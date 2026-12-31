---
title: 任务二 多态
description: 算法与程序设计《C#》项目八 面向对象编程 任务二 多态知识点总结。介绍多态概念、使用new关键字隐藏基类成员、虚方法virtual与重写override实现多态、方法重载实现多态，含完整代码示例和运行结果。
keywords: [C#, 多态, new关键字, virtual, override, 虚方法, 重写, 方法重载, 对口升学]
sidebar_label: 任务二 多态
sidebar_position: 2
slug: /csharp/proj8/task2-polymorphism
tags: [C#, 项目八, 任务二, 对口升学]
---

## 知识点

### 1.什么是多态？

多态（Polymorphism）的字面意思是事物有多种形态。多态性是面向对象程序设计的一个重要特征，它体现为一个派生类对基类的特征和行为的改变。

多态允许同一操作在不同的对象上产生不同的行为，提供了灵活性和扩展性。多态性可以通过方法重写、方法重载和接口的使用来实现。

C#提供了两种选择来实现多态：
1. 使用新的派生成员替换基类成员（new关键字）
2. 重写虚拟的基类成员（virtual/override关键字）

---

### 2.如何使用new关键字实现多态？

使用 `new` 关键字定义与基类中同名的成员，即可替换基类成员。new操作发生在程序**编译时**。

```csharp
class Animal          // 基类
{
    public void Eat()
    {
        Console.WriteLine("动物要吃东西！");
    }
}
class Dog : Animal    // 派生类
{
    public new void Eat()    // 使用new重新定义方法
    {
        Console.WriteLine("狗狗要吃骨头！");
    }
}
```

调用：

```csharp
Dog d = new Dog();
d.Eat();    // 输出：狗狗要吃骨头！
```

---

### 3.如何使用虚方法重写实现多态？

在基类中使用 `virtual` 关键字声明虚方法，在派生类中使用 `override` 关键字重写。override操作发生在程序**运行时**。

基类中声明虚方法：

```csharp
public virtual 返回值类型 方法名称([参数列表])
{
    // 方法体
}
```

派生类中重写虚方法：

```csharp
public override 返回值类型 方法名称([参数列表])
{
    // 方法体
}
```

> 注意：基类与派生类中的方法名称与参数列表必须完全一致。

### 4.virtual和override使用的注意事项

1. 字段不能是虚拟的，只有方法、属性、事件和索引器才可以是虚拟的。
2. 使用virtual修饰符后，不允许再使用static、abstract或override修饰符。
3. 派生类对象即使被强制转换为基类对象，所引用的仍然是派生类的成员。
4. 派生类可以通过密封来停止虚拟继承，使用 `sealed override` 声明。

### 5.虚方法重写示例：交通工具的多态

```csharp
class Program
{
    static void Main(string[] args)
    {
        Vehicle v = new Vehicle();
        Train t = new Train();
        Car c = new Car();
        Vehicle[] vs = { v, t, c };    // 使用基类和派生类对象创建数组
        v.Name = "交通工具";
        t.Name = "火车";
        c.Name = "汽车";
        vs[0].Move();
        vs[1].Move();
        vs[2].Move();
        Console.ReadLine();
    }
}
class Vehicle
{
    string name;
    public string Name { get; set; }
    public virtual void Move()    // 虚方法
    {
        Console.WriteLine("{0}可以移动", Name);
    }
}
class Train : Vehicle
{
    public override void Move()    // 重写虚方法
    {
        Console.WriteLine("{0}在铁轨上行驶", Name);
    }
}
class Car : Vehicle
{
    public override void Move()    // 重写虚方法
    {
        Console.WriteLine("{0}在公路上行驶", Name);
    }
}
```

**运行结果：**

```
交通工具可以移动
火车在铁轨上行驶
汽车在公路上行驶
```

---

### 6.如何使用方法重载实现多态？

通过方法重载，在同一个类中定义多个具有相同名称但参数列表不同的方法。根据实际参数的类型，调用相应的方法。

```csharp
class Calculator
{
    public int Add(int num1, int num2)
    {
        return num1 + num2;
    }
    public double Add(double num1, double num2)
    {
        return num1 + num2;
    }
}
class Program
{
    static void Main(string[] args)
    {
        Calculator calculator = new Calculator();
        int result1 = calculator.Add(10, 5);
        Console.WriteLine("Result 1: " + result1);       // 输出：15
        double result2 = calculator.Add(3.14, 2.71);
        Console.WriteLine("Result 2: " + result2);       // 输出：5.85
        Console.ReadLine();
    }
}
```

### 7.三种多态实现方式对比

| 实现方式 | 关键字 | 发生时机 | 特点 |
|---|---|---|---|
| new关键字隐藏 | new | 编译时 | 完全替换基类成员 |
| 虚方法重写 | virtual/override | 运行时 | 基类定义虚方法，子类重写实现 |
| 方法重载 | 无（同名不同参数） | 编译时 | 同一类中同名方法不同参数列表 |



## 一、多态是什么

多态（Polymorphism）即多种姿态。简单说就是：同一个行为（方法），作用在不同的对象上，会产生不同的结果。

类比生活场景：

- 行为：“发出声音”；
- 不同对象：狗、猫、鸟；
- 不同结果：汪汪叫、喵喵叫、叽叽叫。

这就是多态 —— 行为相同，表现形式不同

## 二、多态的实现方式

当子类想要改变父类的行为时，需要用到这些组合。

| 关键字         | 用法说明                                                     |
| -------------- | ------------------------------------------------------------ |
| **`virtual`**  | 声明在父类中，表示该成员是“虚”的，**允许**在子类中被重写。   |
| **`override`** | 声明在子类中，表示**正式重写**父类的 virtual 或 abstract 成员。 |
| **`new`**      | **隐藏**（Hide）父类成员。子类定义了一个同名成员，但它与父类成员没有多态关系。 |


## override

### 1.核心定义与使用前提
`override`（重写）的核心作用：**让子类重写实现父类中允许被重写的成员（方法/属性/索引器/事件）**，且必须满足以下前提：
1. 父类中的成员必须标记为 `virtual`（虚成员，有默认实现）、`abstract`（抽象成员，无实现）或 `override`（已被重写的成员）；
2. 子类重写的成员，**签名必须完全一致**（方法名、参数列表、返回值、访问修饰符兼容）；
3. `override` 不能修饰静态成员（`static`）、私有成员（`private`）或密封成员（`sealed`）。

示例

```csharp
using System;

// 父类：定义虚方法（允许子类重写）
class Animal
{
    public string Name { get; set; } = "未命名";

    // virtual、abstract
    public void MakeSound()
    {
        Console.WriteLine($"{Name}发出通用叫声");
    }

    // virtual、abstract
    public void Sleep(int hours)
    {
        Console.WriteLine($"{Name}睡了{hours}小时");
    }
}

// 子类1：Dog 重写父类虚方法
class Dog : Animal
{
    // override 重写无参virtual方法（完全替换逻辑）
    public override void MakeSound()
    {
        Console.WriteLine($"{Name}汪汪叫");
    }

    // override 重写带参virtual方法（保留父类逻辑 + 扩展）
    public override void Sleep(int hours)
    {
        // base 调用父类原逻辑（可选）
        base.Sleep(hours);
        Console.WriteLine($"狗狗{Name}还打了呼噜");
    }
}

// 子类2：Cat 重写父类虚方法
class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine($"{Name}喵喵叫");
    }
}

class Program
{
    static void Main()
    {
        // 多态核心：父类类型变量，指向子类实例
        Animal animal1 = new Dog();
        Animal animal2 = new Cat();

        animal1.MakeSound(); // 输出：未命名汪汪叫
        animal1.Sleep(5);    // 输出：未命名睡了5小时 → 狗狗未命名还打了呼噜

        animal2.MakeSound(); // 输出：未命名喵喵叫
    }
}
```


## virtual:重写父类 `virtual` 方法
父类定义 `virtual` 方法（有默认实现），子类用 `override` 重写，保留父类逻辑或完全替换。
```csharp
using System;

// 父类：定义虚方法（允许子类重写）
class Animal
{
    public string Name { get; set; } = "未命名";

    // 虚方法：有默认实现，允许子类重写
    public virtual void MakeSound()
    {
        Console.WriteLine($"{Name}发出通用叫声");
    }

    // 虚方法：带参数的场景
    public virtual void Sleep(int hours)
    {
        Console.WriteLine($"{Name}睡了{hours}小时");
    }
}

// 子类1：Dog 重写父类虚方法
class Dog : Animal
{
    // override 重写无参虚方法（完全替换逻辑）
    public override void MakeSound()
    {
        Console.WriteLine($"{Name}汪汪叫");
    }

    // override 重写带参虚方法（保留父类逻辑 + 扩展）
    public override void Sleep(int hours)
    {
        // base 调用父类原逻辑（可选）
        base.Sleep(hours);
        Console.WriteLine($"狗狗{Name}还打了呼噜");
    }
}

// 子类2：Cat 重写父类虚方法
class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine($"{Name}喵喵叫");
    }
}

class Program
{
    static void Main()
    {
        // 多态核心：父类类型变量，指向子类实例
        Animal animal1 = new Dog();
        Animal animal2 = new Cat();

        animal1.MakeSound(); // 输出：未命名汪汪叫
        animal1.Sleep(5);    // 输出：未命名睡了5小时 → 狗狗未命名还打了呼噜

        animal2.MakeSound(); // 输出：未命名喵喵叫
    }
}
```
**关键说明**：
- `base.方法名()` 可以调用父类原有的实现逻辑，适合“扩展而非完全替换”的场景；
- 多态的核心价值：无需修改父类代码，通过子类重写扩展功能（符合“开闭原则”）。

## abstract:重写父类 `abstract` 抽象方法（必须重写）
如果父类是抽象类，且成员标记为 `abstract`（无实现），子类必须用 `override` 重写，否则编译报错。
```csharp
using System;

// 抽象父类：无实例化能力，抽象方法无实现
abstract class Shape
{
    // 抽象方法：只有声明，无大括号（无实现）
    public abstract double GetArea();
}

// 子类1：矩形，必须重写 GetArea
class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }

    // override 重写抽象方法（必须实现）
    public override double GetArea()
    {
        return Width * Height;
    }
}

// 子类2：圆形，必须重写 GetArea
class Circle : Shape
{
    public double Radius { get; set; }

    public override double GetArea()
    {
        return Math.PI * Radius * Radius;
    }
}

class Program
{
    static void Main()
    {
        Shape rect = new Rectangle { Width = 5, Height = 3 };
        Shape circle = new Circle { Radius = 2 };

        Console.WriteLine(rect.GetArea());  // 输出：15
        Console.WriteLine(circle.GetArea());// 输出：12.566370614359172
    }
}
```
**关键说明**：
- 抽象方法强制子类实现核心逻辑（比如所有图形都必须计算面积），避免子类遗漏关键功能；
- 抽象类无法实例化，只能通过子类实例化（`new Rectangle()`）。

## 重写属性（和方法逻辑一致）
`override` 不仅能重写方法，也能重写属性（仅限 `virtual/abstract` 属性）。
```csharp
using System;

class Person
{
    // 虚属性：有默认实现
    public virtual string Info
    {
        get { return "通用人员信息"; }
        set { }
    }
}

class Student : Person
{
    public string StudentId { get; set; } = "2024001";

    // override 重写属性
    public override string Info
    {
        get { return $"学生信息：学号{StudentId}"; }
        // 重写 set 访问器（可选）
        set { StudentId = value; }
    }
}

class Program
{
    static void Main()
    {
        Person p = new Student();
        Console.WriteLine(p.Info); // 输出：学生信息：学号2024001

        p.Info = "2024002";
        Console.WriteLine(((Student)p).StudentId); // 输出：2024002
    }
}
```

### 三、`override` 的关键注意事项（避坑必看）
1. **签名必须完全一致**：方法名、参数类型/个数/顺序、返回值必须和父类一致（返回值支持“协变”，比如父类返回 `Animal`，子类可返回 `Dog`，新手暂时不用深究）；
2. **访问修饰符不能更严格**：父类是 `public`，子类不能改成 `private/protected`（可保持 `public` 或放宽，比如 `protected` 改 `public`）；
3. **不能重写密封成员**：如果父类成员是 `sealed override`（密封重写），后续子类无法再重写；
4. **静态成员不能重写**：`static` 成员归属于类本身，不参与继承，无法用 `override`（只能用 `new` 隐藏）；
5. **`override` 可搭配 `sealed`**：子类重写后，可标记为 `sealed override`，禁止孙类继续重写。

### 四、`override` vs `new`（核心区别，新手必分清）
很多新手会混淆 `override` 和 `new`，用表格对比：

| 特性                | `override`（重写）| `new`（隐藏）|
|---------------------|----------------------------|----------------------------|
| 作用                | 真正替换父类成员，多态生效 | 隐藏父类成员，多态不生效   |
| 前提                | 父类成员必须是 `virtual/abstract` | 无前提（可隐藏任意成员）|
| 调用逻辑            | 父类类型变量调用子类实现   | 父类类型变量调用父类实现   |

**示例对比**：
```csharp
class Parent
{
    public virtual void Show() { Console.WriteLine("父类"); }
}

class ChildOverride : Parent
{
    public override void Show() { Console.WriteLine("子类override"); }
}

class ChildNew : Parent
{
    public new void Show() { Console.WriteLine("子类new"); }
}

// 测试
Parent p1 = new ChildOverride();
Parent p2 = new ChildNew();
p1.Show(); // 输出：子类override（多态生效）
p2.Show(); // 输出：父类（多态不生效）
```

### 总结
`override` 关键字的核心用法和关键点：
1. **核心作用**：重写父类 `virtual/abstract` 成员，实现多态，让父类类型变量调用子类逻辑；
2. **使用前提**：父类成员必须是 `virtual/abstract/override`，子类签名完全一致；
3. **核心场景**：
   - 重写 `virtual` 方法：扩展/替换父类默认逻辑；
   - 重写 `abstract` 方法：强制实现抽象类的核心契约；
4. **避坑要点**：不重写静态成员、密封成员，区分 `override` 和 `new`；
5. **核心价值**：符合“开闭原则”，无需修改父类代码，通过子类扩展功能，是面向对象编程的核心特性。

简单记：`override` 就是“子类按自己的方式实现父类要求的功能”，让代码更灵活、易扩展。

## 虚(virtual)

### 方式1
#### 简介
- 特点：运行时多态。最常用
- 核心逻辑：父类用 `virtual`定义虚方法（有默认实现）→ 子类用 `override` 重写→ 父类引用指向子类实例，自动执行子类逻辑

#### virtual关键字

"虚"意味着：

- 这个方法现在只是一个占位符或模板
- 具体的实现是"虚"的，可以在子类中变成不同的"实"体

**作用**：允许子类重写该方法/属性，但父类提供默认实现。


#### override关键字

**作用**：重写父类的 `virtual` 或 `abstract` 方法/属性。

**规则**：

- 必须与父类方法签名相同(相同返回值类型和相同参数)
- 不能重写非虚方法和静态方法
- 重写方法的访问级别不能低于父类
- 字段不能是虚的，方法、属性、事件、索引器可以是虚的
- virtual 和 static、abstract、override 不能同时使用
- 子类可以通过 stealed 停止虚拟继承


```csharp
using System;

// 父类
public class Shape
{
    public string Name { get; set; }
    public Shape(string name) => Name = name;

    // 虚方法：定义通用行为，子类可以重写，但不是必须的
    public virtual double GetArea()
    {
        Console.WriteLine($"{Name} 无面积计算逻辑");
        return 0;
    }
}

// 子类1：重写虚方法（矩形）
public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
    public Rectangle(string name, double w, double h) : base(name)
    {
        Width = w;
        Height = h;
    }

    // 重写父类虚方法
    public override double GetArea()
    {
        double area = Width * Height;
        Console.WriteLine($"{Name} 面积：{area}");
        return area;
    }
}

// 子类2：重写虚方法（圆形）
public class Circle : Shape
{
    public double Radius { get; set; }
    public Circle(string name, double r) : base(name) => Radius = r;

    // 重写父类虚方法
    public override double GetArea()
    {
        double area = Math.PI * Radius * Radius;
        Console.WriteLine($"{Name} 面积：{area:F2}");
        return area;
    }
}

// 测试
class Program
{
    static void Main()
    {
        // 父类引用指向不同子类实例（多态核心）执行子类实例的逻辑
        Shape shape1 = new Rectangle("矩形", 5, 3);
        Shape shape2 = new Circle("圆形", 2);

        // 同一方法调用，执行不同逻辑
        shape1.GetArea(); // 输出：矩形 面积：15
        shape2.GetArea(); // 输出：圆形 面积：12.57
    }
}
```


### 方式2：接口实现（次常用，运行时多态）
- **依赖**：接口与类的实现（无继承关系也可）
- **核心逻辑**：接口定义方法签名→ 不同类实现接口，给出不同逻辑→ 接口引用指向实现类实例
适用于“多个无继承关系的类，需要统一行为规范”的场景（比如“可飞行”的规范，鸟类、飞机类都能实现）。

**核心规则**：接口定义方法签名（无实现），类用 `implements`（C# 中用 `:`）实现接口，不同类给出不同实现。

```csharp
using System;

// 接口：定义行为规范（无实现）
public interface IFlyable
{
    void Fly(); // 仅声明方法，无方法体
}

// 类1：实现接口（鸟）
public class Bird : IFlyable
{
    public string Name { get; set; }
    public Bird(string name) => Name = name;

    // 实现接口方法
    public void Fly()
    {
        Console.WriteLine($"{Name} 扇动翅膀飞行");
    }
}

// 类2：实现接口（飞机）
public class Plane : IFlyable
{
    public string Model { get; set; }
    public Plane(string model) => Model = model;

    // 实现接口方法
    public void Fly()
    {
        Console.WriteLine($"{Model} 依靠引擎飞行");
    }
}

// 测试
class Program
{
    static void Main()
    {
        // 接口引用指向不同实现类实例
        IFlyable flyable1 = new Bird("麻雀");
        IFlyable flyable2 = new Plane("波音747");

        // 同一方法调用，执行不同逻辑
        flyable1.Fly(); // 输出：麻雀 扇动翅膀飞行
        flyable2.Fly(); // 输出：波音747 依靠引擎飞行
    }
}
```

### 方式3：抽象类+`abstract`（特定场景，运行时多态）
- **依赖**：类的继承
- **核心逻辑**：抽象类定义抽象方法（无实现，必须重写）→ 子类强制实现→ 父类引用指向子类实例
- **区别于`virtual`**：抽象方法无默认实现，子类必须重写；虚方法有默认实现，子类可选重写

适用于“父类不需要实例化，仅定义必须实现的行为”的场景（比如“图形”父类，本身无面积计算逻辑，必须由子类实现）。

**核心规则**：抽象类用 `abstract` 标记，不能实例化；抽象方法无方法体，子类必须用 `override` 实现。

#### **`abstract` - 抽象**

**作用**：定义抽象类或抽象成员，没有实现，必须由子类实现。

```csharp
using System;

// 抽象类：不能实例化，仅定义规范
public abstract class Shape
{
    public string Name { get; set; }
    public Shape(string name) => Name = name;

    // 抽象方法：无方法体，子类必须实现
    public abstract double GetArea();
}

// 子类1：实现抽象方法（正方形）
public class Square : Shape
{
    public double Side { get; set; }
    public Square(string name, double side) : base(name) => Side = side;

    // 必须实现抽象方法
    public override double GetArea()
    {
        return Side * Side;
    }
}

// 测试
class Program
{
    static void Main()
    {
        // Shape shape = new Shape(); // 报错：抽象类不能实例化
        Shape square = new Square("正方形", 4);
        Console.WriteLine($"{square.Name} 面积：{square.GetArea()}"); // 输出：16
    }
}
```

### 方式4：方法重载（编译时多态，非面向对象核心）
- **依赖**：同一类内部
- **核心逻辑**：同名方法，参数列表（个数/类型/顺序）不同→ 编译时确定调用哪个方法
- **注意**：不属于“继承相关的多态”，仅为语法层面的多态

适用于“同一个类中，同名方法但参数不同”的场景（比如“计算面积”，支持矩形、圆形两种参数）。

**核心规则**：方法名相同，参数列表（个数/类型/顺序）不同，编译时就确定调用哪个方法（因此叫“编译时多态”）。

```csharp
using System;

public class Calculator
{
    // 重载1：计算矩形面积（两个参数）
    public double CalculateArea(double width, double height)
    {
        return width * height;
    }

    // 重载2：计算圆形面积（一个参数）
    public double CalculateArea(double radius)
    {
        return Math.PI * radius * radius;
    }
}

// 测试
class Program
{
    static void Main()
    {
        Calculator calc = new Calculator();

        // 编译时根据参数个数，确定调用哪个方法
        double rectArea = calc.CalculateArea(5, 3); // 调用重载1，结果15
        double circleArea = calc.CalculateArea(2);  // 调用重载2，结果≈12.57

        Console.WriteLine($"矩形面积：{rectArea}，圆形面积：{circleArea:F2}");
    }
}
```
### 方式5:**`new` - 隐藏成员**

**作用**：隐藏父类的同名成员（不是重写），创建新的实现。

```csharp
public class Animal
{
    public void Eat()
    {
        Console.WriteLine("动物在吃东西");
    }
}

public class Dog : Animal
{
    // 隐藏父类的Eat方法
    public new void Eat()
    {
        Console.WriteLine("狗在啃骨头");
    }
}

// 使用示例
Animal animal = new Dog();
animal.Eat();  // 输出：动物在吃东西（调用父类方法）

Dog dog = new Dog();
dog.Eat();     // 输出：狗在啃骨头（调用子类新方法）
```


### 方式6:**`sealed` - 密封**

**作用**：阻止类被继承，或阻止虚方法被进一步重写。

```csharp
// 密封类：不能被继承
public sealed class FinalClass
{
    public void Method() { }
}
// 编译错误：不能从密封类派生
// public class DerivedClass : FinalClass { }

public class Animal
{
    public virtual void MakeSound() { }
}

public class Dog : Animal
{
    // 密封方法：不能再被子类重写
    public sealed override void MakeSound()
    {
        Console.WriteLine("汪汪！");
    }
}

public class Puppy : Dog
{
    // 编译错误：不能重写密封方法
    // public override void MakeSound() { }
}
```

---


## 三、继承 VS 多态

先明确：继承是“基础”，多态是“继承的高级特性”

| 核心概念 | 本质定义 | 核心目的 |
|----------|----------|----------|
| 继承     | 子类复用父类的非私有成员（属性/方法），并可扩展新功能 | 代码复用、建立类的层级关系 |
| 多态     | 同一行为（方法）作用在不同对象上，产生不同结果 | 灵活调用、统一接口不同实现 |

👉 关键关系：**多态依赖继承实现（除接口外），但继承不一定体现多态**（比如仅复用父类属性，不重写方法）。

## 四、关键字分类

哪些属于继承？哪些属于多态？

### 1. 纯“继承相关”关键字（与多态无关）
| 关键字 | 作用 | 使用场景 |
|--------|------|----------|
| `base` | 子类中访问父类的构造函数/方法/属性 | 子类构造函数调用父类构造、子类方法中调用父类原方法 |
| `this` | 本类中调用其他构造函数/区分参数与字段 | 构造函数重载、避免字段与参数重名 |
| `sealed`（修饰类） | 阻止类被继承 | 定义不可扩展的最终类 |

### 2. 多态核心关键字（依赖继承/接口）
| 关键字 | 作用 | 多态支持 | 核心场景 |
|--------|------|----------|----------|
| `virtual` | 父类标记方法“可被重写” | ✅（运行时多态） | 父类定义通用行为，子类可选重写 |
| `override` | 子类重写父类的`virtual/abstract`方法 | ✅（运行时多态） | 实现子类专属的方法逻辑 |
| `abstract` | 定义抽象类/抽象方法（无实现，子类必须重写） | ✅（运行时多态） | 强制子类实现核心行为，父类不实例化 |
| `interface` | 定义行为规范（无实现），类实现接口 | ✅（运行时多态） | 无继承关系的类统一行为 |

### 3. 易混关键字（继承但不支持多态）
| 关键字 | 作用 | 多态支持 | 为什么不支持？ |
|--------|------|----------|----------------|
| `new` | 子类隐藏父类同名方法 | ❌ | 父类引用指向子类实例时，仍调用父类方法 |
| `sealed`（修饰方法） | 阻止`override`的方法被进一步重写 | ❌ | 仅限制重写，不改变多态本质（已重写的仍生效） |

## 五、易混点对比（核心避坑）
### 1. `override` vs `new`（最易混淆）
| 维度 | `override` | `new` |
|------|------------|-------|
| 多态支持 | ✅ 运行时多态（父类引用调用子类逻辑） | ❌ 无多态（父类引用调用父类逻辑） |
| 父类方法要求 | 必须是`virtual/abstract/override` | 无要求（任意方法） |
| 本质 | 扩展/修改父类行为 | 隐藏父类行为（创建新方法） |
| 推荐度 | 高（符合多态设计） | 低（易混淆，优先重命名） |

### 2. `virtual` vs `abstract`
| 维度 | `virtual` | `abstract` |
|------|------------|------------|
| 方法体 | 有默认实现 | 无方法体（仅签名） |
| 子类要求 | 可选重写 | 必须重写 |
| 所在类 | 普通类 | 抽象类（不可实例化） |
| 适用场景 | 父类有通用逻辑，子类可选扩展 | 父类仅定义规范，子类强制实现 |

## 六、核心记忆点（3句话搞定）
1. **继承**：用`base/this`复用代码，`sealed`限制继承，`new`隐藏父类方法（无多态）；
2. **多态**：核心是`virtual+override`（继承）、`interface`（无继承）、`abstract`（强制实现），都是**运行时多态**；
3. **编译时多态**：仅方法重载，和继承无关，只是同名方法参数不同。

## 七、实战建议（新手优先掌握）
1. 优先用`virtual+override`实现多态（覆盖80%场景）；
2. 无继承关系的类统一行为，用接口；
3. 强制子类实现核心方法，用抽象类+抽象方法；
4. 杜绝滥用`new`，除非明确要隐藏父类方法（几乎不用）；
5. 用`sealed`修饰不需要扩展的类/方法（提升性能+设计安全）。

这份整理把“继承关键字”和“多态关键字”明确区分，把多态实现方式按优先级归类，同时突出易混点，你可以直接对照这份笔记梳理知识点，重点先掌握`virtual+override`和接口实现这两种核心多态方式，其他内容作为补充即可。


## 八、多态的关键字总结

必须记住的关键字：

virtual：在父类中声明"这个方法可以被子类重写"

override：在子类中声明"我要重写父类的这个方法"

abstract：在抽象类中声明"这个方法子类必须实现"


| 关键字         | 可修饰                       | 子类行为      | 多态支持 | 必须实现   | 调用方式       |
| -------------- | ---------------------------- | ------------- | -------- | ---------- | -------------- |
| **`virtual`**  | 方法、属性、索引器、事件     | 可重写        | ✓        | 否         | `obj.Method()` |
| **`override`** | 方法、属性、索引器、事件     | 重写父类      | ✓        | 取决于父类 | `obj.Method()` |
| **`abstract`** | 类、方法、属性、索引器、事件 | 必须实现      | ✓        | 是         | 只能通过子类   |
| **`sealed`**   | 类、方法、属性               | 不能继承/重写 | ✗        | 不适用     | 正常调用       |
| **`new`**      | 任何成员                     | 隐藏父类      | ✗        | 否         | 取决于引用类型 |
| **`base`**     | 构造函数、方法调用           | 访问父类      | -        | -          | `base.Member`  |
| **`this`**     | 构造函数、成员访问           | 访问本类      | -        | -          | `this.Member`  |



1. **默认使用 `virtual`**：除非确定方法不需要扩展
2. **慎用 `new`**：容易引起混淆，优先考虑重命名
3. **合理使用 `sealed`**：性能优化和设计安全性
4. **抽象类设计**：包含通用功能，定义接口契约
5. **构造函数链**：使用 `base` 和 `this` 避免代码重复


## 九、父类型示例 VS 子类型示例

### 1.先明确核心结论
| 写法类型                | 本质（引用类型 vs 实例类型） | 核心区别                                                                 |
|-------------------------|------------------------------|--------------------------------------------------------------------------|
| `Shape s1 = new Rectangle(...)` | 父类引用 → 子类实例          | 仅能访问**父类定义的成员**（属性/方法），但重写的方法会执行子类逻辑（多态） |
| `Rectangle s1 = new Rectangle(...)` | 子类引用 → 子类实例          | 能访问**子类所有成员**（包括继承自父类的+子类新增的），方法调用直接走子类逻辑 |

### 2.逐行对比：两种写法的具体差异

```csharp
using System;

public class Shape
{
    public string Name { get; set; }
    public Shape(string name) { Name = name; }
    public virtual double GetArea()
    {
        Console.WriteLine($"{Name}无面积计算逻辑");
        return 0;
    }
}

public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
    public Rectangle(string name, double w, double h) : base(name)
    {
        Width = w;
        Height = h;
    }
    public override double GetArea()
    {
        double area = Width * Height;
        Console.WriteLine($"{Name}面积：{area:F2}");
        return area;
    }
    // 子类新增方法（关键：父类引用访问不到）
    public void ShowSize()
    {
        Console.WriteLine($"宽：{Width}，高：{Height}");
    }
}

public class Circle : Shape
{
    public double Radius { get; set; }
    public Circle(string name, double r) : base(name) { Radius = r; }
    public override double GetArea()
    {
        double area = Math.PI * Radius * Radius;
        Console.WriteLine($"{Name}面积：{area:F2}");
        return area;
    }
}

class Program
{
    static void Main()
    {
        // 场景1：父类引用 → 子类实例（你的代码写法）
        Shape s1 = new Rectangle("矩形", 5, 3);
        Shape s2 = new Circle("圆形", 2);
        
        // 场景2：子类引用 → 子类实例（对比写法）
        Rectangle r1 = new Rectangle("矩形", 5, 3);
        Circle c1 = new Circle("圆形", 2);

        // ========== 差异1：可访问的成员 ==========
        s1.GetArea(); // ✅ 可以（父类定义了GetArea方法）
        // s1.ShowSize(); // ❌ 报错：Shape类型没有ShowSize方法（父类引用看不到子类新增成员）
        r1.GetArea();  // ✅ 可以
        r1.ShowSize(); // ✅ 可以（子类引用能访问自己新增的成员）
        
        // s1.Width; // ❌ 报错：Shape没有Width属性
        r1.Width;    // ✅ 可以
        
        // ========== 差异2：多态表现（重写方法） ==========
        s1.GetArea(); // ✅ 执行子类Rectangle的GetArea（多态核心）
        r1.GetArea(); // ✅ 也执行子类Rectangle的GetArea（直接调用）
        
        // ========== 差异3：类型转换 ==========
        // 父类引用想访问子类成员，必须强制转换
        if (s1 is Rectangle)
        {
            ((Rectangle)s1).ShowSize(); // ✅ 转换后可访问
        }
    }
}
```

### 3. 使用场景（什么时候用哪种写法）
| 写法                | 适用场景                                                                 |
|---------------------|--------------------------------------------------------------------------|
| 父类引用 → 子类实例 | 1. 需要**统一管理不同子类实例**（比如用 `Shape[]` 数组存矩形、圆形）；<br />2. 追求代码扩展性（新增 `Triangle` 子类，无需修改调用逻辑）；<br />3. 符合“面向接口/父类编程”的设计原则。 |
| 子类引用 → 子类实例 | 1. 需要访问**子类新增的成员**（比如 `Rectangle` 的 `Width`、`ShowSize`）；<br />2. 明确知道实例类型，无需多态的场景。 |

### 4.易混点（父类引用 vs 父类实例）
你可能会混淆“父类引用指向子类实例”和“纯父类实例”，这里额外说明：
```csharp
// 纯父类实例（和子类无关）
Shape s3 = new Shape("普通图形");
s3.GetArea(); // 执行父类的GetArea（输出：普通图形无面积计算逻辑）

// 父类引用指向子类实例（你的代码）
Shape s1 = new Rectangle("矩形",5,3);
s1.GetArea(); // 执行子类的GetArea（输出：矩形面积：15.00）
```

### 5.总结
1. **核心区别**：父类引用只能访问父类定义的成员（但重写方法执行子类逻辑），子类引用能访问子类所有成员；
2. **多态价值**：父类引用 + 子类实例是多态的核心写法，能统一管理不同子类、提升代码扩展性；
3. **使用原则**：
   - 想体现多态、统一调用 → 用父类引用；
   - 想访问子类专属成员 → 用子类引用；
   - 父类引用想访问子类成员，需先强制类型转换（`(Rectangle)s1`）。

简单记：**引用类型决定“能访问什么”，实例类型决定“执行什么逻辑”**（重写方法）。


## 多态: new 隐藏成员

`new` 关键字的核心作用是**隐藏父类的同名成员**，而非抽象重写，这和 `abstract+override` 的设计逻辑完全不同。

### 先说明核心逻辑变化

- `abstract` 是「强制子类实现」，父类只定义规则；
- `new` 是「子类重新定义同名成员，隐藏父类版本」，父类可以有默认实现，子类可选隐藏（非强制）。

### 修正+重构后的完整代码

```csharp
using System;

// 普通基类（不再是抽象类）：定义图形的通用模板
class Shape
{
    // 普通属性（有实现，不再是抽象属性）
    public string Name { get; set; }

    // 构造函数（修正原代码的参数名大小写错误）
    public Shape(string name)
    {
        Name = name; // 原代码写的是 Name = name，参数名和属性名区分大小写
    }

    // 普通方法（有默认实现，不再是抽象方法）
    // 父类提供默认的面积计算逻辑（这里返回0，子类用new隐藏）
    public double GetArea()
    {
        Console.WriteLine("这是Shape基类的GetArea方法");
        return 0;
    }
}

// 矩形类：继承自Shape，用new隐藏父类的GetArea方法
class Rectangle : Shape
{
    // 矩形特有的字段
    private double _width;
    private double _height;

    // 属性（修正原代码的语法错误：Height属性嵌套在Width里的问题）
    public double Width
    {
        get { return _width; }
        set
        {
            if (value < 0) throw new ArgumentException("宽度不能为负数");
            _width = value;
        }
    }

    public double Height
    {
        get { return _height; }
        set
        {
            if (value < 0) throw new ArgumentException("高度不能为负数");
            _height = value;
        }
    }

    // 构造函数
    public Rectangle(string name, double width, double height) : base(name)
    {
        Width = width;
        Height = height;
    }

    // 用new关键字隐藏父类的GetArea方法
    public new double GetArea()
    {
        return Width * Height;
    }
}

// 圆形类：继承自Shape，用new隐藏父类的GetArea方法
class Circle : Shape
{
    // 字段：圆形半径（修正原代码的privae拼写错误）
    private double _radius;

    // 属性
    public double Radius
    {
        get { return _radius; }
        set
        {
            if (value < 0) throw new ArgumentException("半径不能为负数");
            _radius = value;
        }
    }

    // 构造函数
    public Circle(string name, double radius) : base(name)
    {
        Radius = radius;
    }

    // 用new关键字隐藏父类的GetArea方法
    public new double GetArea()
    {
        return Math.PI * Math.Pow(Radius, 2);
    }
}

// 使用类
class Program
{
    static void Main()
    {
        // 注意：用new隐藏时，变量类型决定调用哪个版本的方法
        // 1. 变量类型为子类：调用子类new的方法
        Rectangle rectangle = new Rectangle("长方形", 5, 3);
        Console.WriteLine($"{rectangle.Name}的面积：{rectangle.GetArea():F2}");

        // 2. 变量类型为父类：调用父类的原始方法（这是new和override的核心区别）
        Shape circle = new Circle("圆形", 4);
        Console.WriteLine($"{circle.Name}的面积：{circle.GetArea():F2}");

        // 3. 强制转换为子类：才能调用子类new的方法
        Circle circle2 = (Circle)circle;
        Console.WriteLine($"{circle2.Name}的面积（子类调用）：{circle2.GetArea():F2}");

        // 暂停控制台
        Console.ReadKey();
    }
}
```

### 关键修改点和解释

1. **父类 `Shape` 的修改**：

   - 移除 `abstract` 修饰符，变成普通类；
   - 抽象属性 `Name` 改为普通可读写属性；
   - 抽象方法 `GetArea()` 改为普通方法，添加默认实现（返回0）；
   - 修正构造函数参数名错误（原代码 `Name = name` 是笔误，参数名应该小写 `name`）。

2. **子类的核心修改**：

   - 移除 `override` 关键字，替换为 `new` 关键字，用于隐藏父类的 `GetArea()` 方法；
   - 修正原代码的语法错误：
     - `Rectangle` 中 `Height` 属性嵌套在 `Width` 里的问题；
     - `Circle` 中 `privae` 拼写错误（正确是 `private`）；
     - 缺少分号、参数校验的语法问题。

3. **`new` 关键字的核心特性（重点）**：

   - 调用哪个版本的 `GetArea()` 由**变量的声明类型**决定，而非实际对象类型：
     - `Rectangle rectangle = new Rectangle()`：调用子类 `new` 的方法；
     - `Shape circle = new Circle()`：调用父类的原始方法（这和 `override` 完全不同，`override` 会调用子类实现）；
     - 必须强制转换为子类类型（`(Circle)circle`），才能调用子类 `new` 的方法。

4. **运行结果示例**：

   ```
   长方形的面积：15.00
   这是Shape基类的GetArea方法
   圆形的面积：0.00
   圆形的面积（子类调用）：50.27
   ```


C# 中与多态直接相关的修饰符主要有 **`virtual`、`override`、`abstract`、`new`、`sealed`** 这五个。它们共同构成了运行时多态（动态绑定）与编译时隐藏的机制。

### 核心修饰符及其作用

**`virtual`（虚方法）**
允许派生类重写该方法。基类提供默认实现，派生类可以选择是否覆盖。调用时根据对象的**运行时类型**决定执行哪个版本。

**`override`（重写）**
派生类用它来覆盖基类的 `virtual`（或 `abstract`）方法。被 `override` 的方法本身仍然是虚的，可以被更下层的派生类继续重写。

**`abstract`（抽象）**
用于抽象类或抽象方法。抽象方法只有签名、没有实现，**强制**派生类必须用 `override` 提供实现。抽象方法隐式具有虚方法的行为。

**`new`（隐藏）**
派生类用同名成员**隐藏**基类成员，而不是重写。调用哪个方法取决于变量的**编译时类型**，而非运行时类型。这与 `virtual`/`override` 的动态绑定有本质区别。

**`sealed`（密封）**
用在 `override` 方法上时，表示该重写方法**不能再被更下层的派生类重写**，从而终止虚继承链。它也可以修饰类，表示该类不能被继承。

### 关键区别速览

| 修饰符 | 作用对象 | 核心效果 | 绑定时机 |
|--------|---------|---------|---------|
| `virtual` | 方法/属性 | 允许被重写 | 运行时 |
| `override` | 方法/属性 | 重写基类虚方法 | 运行时 |
| `abstract` | 类/方法 | 强制派生类实现 | 运行时 |
| `new` | 成员 | 隐藏基类同名成员 | 编译时 |
| `sealed` | 类/重写方法 | 阻止继承或阻止继续重写 | — |

简言之：`virtual` 开启多态，`override` 参与多态，`abstract` 强制多态，`new` 退出多态（转为隐藏），`sealed` 终止多态。

## 问题
- A. 抽象类可以实例化 —— 错误。抽象类不能用 new 直接创建对象，只能作为基类被继承（本题要选的错误项）。
- B. 抽象类可以包含抽象方法 —— 正确。抽象方法用 abstract 修饰，只有签名没有实现，派生类必须 override。
- C. 抽象类可以包含抽象属性 —— 正确。例如 `public abstract string Name { get; set; }`，派生类必须实现。
- D. 抽象类可以引用派生类的实例 —— 正确。如` Animal a = new Dog();`，抽象类类型的变量可以指向派生类对象，这正是多态用法。

- A. .NET 框架类库中，object 类是所有类的基类 —— 正确。在 C# / .NET 中，所有类型最终都继承自 System.Object（别名为 object）。

- B. 派生类不能直接访问基类的私有成员 —— 正确。private 成员只在声明它的类内部可访问，派生类无法直接访问（需通过公共/受保护方法间接访问）。

- C. protected 修饰符既有公有成员的特点，又有私有成员的特点 —— 正确。protected 成员对本类及派生类可访问（类似公有，可供子类使用），对外部其他类不可访问（类似私有），故说兼具两者特点。

- D. 基类对象不能引用派生类对象 —— 错误（本题答案）。C# 中基类引用可以指向派生类对象，这正是多态的基础：

## 问题
我没有使用virtual和override一样可以调用出不同的结果，为什么还要多态？

```csharp
namespace 多态1
{
    class Animal
    {
        public void Speak()
        {
            Console.WriteLine("动物发出了声音");
        }
    }

    class Cat: Animal
    {
        public void Speak()
        {
            Console.WriteLine("猫发出了喵喵的声音");
        }
    }

    class Dog : Animal
    {
        public void Speak()
        {
            Console.WriteLine("狗发出了汪汪的声音");
        }
    }
    internal class Program
    {
        public static void Main(string[] args)
        {
            Animal a1 = new Animal();
            Cat c1 = new Cat();
            Dog d1 = new Dog();
            a1.Speak();
            c1.Speak();
            d1.Speak();
        }
    }
}
```

你观察得很仔细，但这里其实**没有用到多态**。你的代码能输出不同结果，是因为你**分别用各自的具体类型调用了各自的方法**，而不是"同一个调用、不同行为"。

## 关键：你的调用方式不是多态

```csharp
Animal a1 = new Animal();   // 用 Animal 类型调 Animal.Speak()
Cat c1 = new Cat();         // 用 Cat 类型调 Cat.Speak()
Dog d1 = new Dog();         // 用 Dog 类型调 Dog.Speak()

a1.Speak();
c1.Speak();
d1.Speak();
```

这里三个变量**各自声明成各自的具体类型**，编译器在编译时就确定了每个变量调哪个方法。`c1.Speak()` 调的就是 `Cat.Speak()`，`d1.Speak()` 调的就是 `Dog.Speak()`——这不需要多态，任何语言都这样。

**多态要求的是：用统一的基类类型去调用，运行时才决定执行哪个版本。**

## 把变量类型统一成 Animal，结果立刻不同

```csharp
Animal a1 = new Animal();
Animal a2 = new Cat();    // 注意：变量类型是 Animal
Animal a3 = new Dog();    // 注意：变量类型是 Animal

a1.Speak();   // 动物发出了声音
a2.Speak();   // 动物发出了声音   ← 不是"喵喵"！
a3.Speak();   // 动物发出了声音   ← 不是"汪汪"！
```

因为你没有 `virtual`/`override`，编译器只看变量的**编译时类型**（都是 `Animal`），所以全调 `Animal.Speak()`。子类的 `Speak()` 只是**隐藏**了父类方法（相当于自动 `new`），并没有参与多态。

## 为什么非要多态

因为**真实代码往往拿到的是统一类型**，而不是一个个具体类型。比如：

```csharp
static void MakeAllSpeak(Animal[] animals)
{
    foreach (var a in animals)
        a.Speak();   // 这里变量类型只能是 Animal
}

Animal[] arr = { new Dog(), new Cat(), new Animal() };
MakeAllSpeak(arr);
```

- **没有多态（无 virtual/override）**：全部输出"动物发出了声音"，因为编译时只认 `Animal`。
- **有多态（加 virtual/override）**：分别输出"汪汪""喵喵""动物发出了声音"。

再看一个更实际的场景：程序从文件/数据库读出一堆动物，你只知道它们是 `Animal`，不可能为每种动物写一个 `if (a is Dog) ... else if (a is Cat) ...` 分支。有了多态，`a.Speak()` 一行就能正确分派，**加新动物不用改这段代码**。

## 一句话总结

你现在的写法是"**各叫各的**"，靠具体类型区分，不是多态。多态的价值在于"**统一类型调用、运行时决定行为**"——而这必须有 `virtual` + `override` 才能实现。把三个变量都声明成 `Animal`，你的代码立刻暴露出问题，这就是为什么需要多态。