---
title: java错题学习
date: 2026-12-11 11:23:22
tags: java
---

仔细阅读会发现，这个其实java是期中考试的错题学习

2、下列说法不正确的是(     )
A. 一个java源程序经过编译后，得到的文件扩展名一定是.class。
B. 一个java源程序编译通过后，得到的结果文件数也只有一个。
C. 一个java源程序编译通过后，得到的结果文件数可能有多个。
D. 一个java源程序编译通过后，不一定能用java解释器执行。

java编译时对每一个类生成一个.class文件，所以可能不止一个

缺少Main方法的确实不一定能执行

---

4、对于Java字符串，描述错误的是（       ）。
A) 字符串使用频繁，属于常用的基本数据类型
B) 字符串对象可以用StringBuffer类生成
C) 字符串的长度可通过length()方法获取
D) 字符串的字符可通过索引访问

基本数据类型不包括String，这个算一个类

```java
byte short int long float double char boolean
```

使用charAt也算索引访问吧，没招了

---

5、下列程序编译后的运行结果是（       ）。

```java
class Plant{
    public Plant(){
         System.out.print("Plant");
    }
}
public class Camphor extends Plant{
    public Camphor(){
         System.out.print("Camphor");
    }
    public static void main(String[] args){
         Plant p = new Camphor();
    }
}
```

A) Camphor       B) CamphorPlant        C)PlantCamphor         D) Plant

不管怎么样，都会调用父类的构造函数，这一点和C++其实是一样的，当然java也有其他的构造方法，比如构造方法调用构造方法这种。

---

6、下列循环语句中，不能正确打印出1到10的整数的是（       ）。

A) `for (int i = 1; i <= 10; i++) System.out.println(i);`
B) `for (double i = 0.25; i <= 2.5; i+=0.25) System.out.println((int)(i*4));`
C) `for (int i = 1; i <= 22/2.2; i++) System.out.println(i);`
D) `for (double i = 0.5; i <= 5; i+=0.5) System.out.println((int)i*2);`

这里其实有一个坑，那就是前面加上`(int)`表示的是先转换前面的，然后再去乘以2，所以D会得到神秘结果，这一点其实也是和C++相似的，这题的关键点根本不是前面的循环条件。。。
```java
(int) i*2    // 先截断，再乘
(int)(i*2)   // 先乘，再截断
```

---

8、以下代码运行结果是（          ）。

```java
public class Test {
    public static void main(String[] args) {
        String s = "Hello";
        s.concat(" World");
        System.out.println(s);
    }
}
```

A. `Hello`    B. `Hello World`    C. 编译错误    D. `null`

- **对象是否可变**，决定能不能通过引用修改该对象的内容。`String` 不可变，`StringBuilder` 可变。
- **Java 按值传参**，决定在方法内给参数重新赋值，不会改变调用者变量保存的引用。

第二句和我原来的理解一致，第一句是新内容

---

15、以下代码如果要通过编译，下列错误的说法是（         ）。
```txt
1) import java.io.IOException;
2) public class Test { 
3)    public void f1() throws IOException { }
4)    public void f2() {
5)        try { f1(); }
6)        catch(Exception e1)   {System.out.println(e1.getMessage());}
7)        catch(IOException e2) {System.out.println(e2.getMessage());}
8)    }
3) }
```

A. 删除第6行                    B. 将第6行与第7行换位   

C. 删除第7行                      D. 去掉第3行的`throws IOException`

catch从上往下匹配，子类异常在前，父类异常在后，并且要是会抛出异常，必须有try catch语句接应

删掉6或者7，都能接收到错误，父类也能接收到子类的错误，去掉throw，顺序问题还是存在，所以报错

---

18、为使下面的程序编译通过，以下说法正确的是
```
1. public class ExceptionTest {
2.    public void runTest() throws Exception {}
3.    public void test()
4.    {
5.        runTest();
6.    }
7. }
```

A.第3行改为`public void test() throws Exception`
B. 第3行改为`public void test() catch(Exception e)`
C. 第5行改为`runTest() throws Exception;`
D. 第5行改为`try { runTest(); } catch (Exception e){ }`

A也是正确的，此处的意思是，你可以不解决这个问题，继续向外传播，让更外层的程序来帮你擦屁股，D自然是正确

---

19

重载是同名不同参数，重写是子类对于父类的方法重新写，别记错了

写程序时使用的`@Override`就是这么来的

---
20

```
interface A {
    public int getValue();
}
class B implements A {
    public int getValue() {
        return 1;
    }
}
class C extends B {
    // 此处插入代码
}
```

插入`public void add(A a) {a.getValue();}`是可以编译运行的，因为A中有这个方法

但是A不能实例化，所以会运行时报错

不报错是因为，这里只是打算传入一个A的引用变量，而不是打算生成一个，所以检查不出来

---
21、已知有一个抽象类和2个接口的代码如下：

```
abstract class Animal { public abstract void eat(); }
interface Flyable { void fly(); }
interface Swimmable { void swim(); }
```

以下代码能通过编译的是（     ）

A. `interface TestInterface1 extends Flyable,Swimmable{}`
B.` interface TestInterface2 extends Animal{}`  
C. `abstract class TestAbstract1 extends Animal{}`
D. `abstract class TestAbstract2 extends Animal { public void eat(){} }` 
E. `abstract class TestAbstract3 extends Animal implements Flyable,Swimmable {}`
F. `class TestAbstract4 implements Flyable{}`

ACDE

>规则：
>- **接口可以继承多个接口，但不能继承类。**
>- **抽象类可以暂时不实现继承来的抽象方法；非抽象类必须提供这些方法的实现。**
>- **抽象类可以包含普通方法，也可以一个抽象方法都没有。**

F不满足第二条，因为他没有实现，虽然类名含有了`Abstract`

D可以选择，算重写

---

23、类Main1、Main2的部分代码定义如下，以下哪些方法能在Main2中？（        ）

```java
class Main1 {
    public void aMethod() { }
}
class Main2 extends Main1 {
    //在此处插入代码
}
```

A. `public void aMethod() { }`
B. `protected void aMethod(int i) { }`
C. `public final void aMethod( ) { }`
D. `public static void aMethod() { }`
E. `void aMethod() { }`
F. `void anotherMethod() { }`

ABCF

B这里算另一个方法了，因为参数变化了，所以说，看似访问权限降低了，实则只是个陷阱

C选项`final`允许出现，表示后面不允许重写，这不算访问权限变小

- **父类方法有 `final`**：当前子类不能重写它。
- **当前子类重写时加 `final`**：本次重写合法，禁止后续子类继续重写。

D选项**重写实例方法时，不能把它改成 `static`。**

- **重写（Override）规则**：方法名、参数列表相同；返回值兼容；访问权限不能变小；不能重写 `final` 方法；不能用 `static` 重写实例方法。
- **重载（Overload）规则**：方法名相同，参数列表不同（个数、类型、顺序），与返回值、修饰符无关。

---

25、根据以下代码，说法正确的是（          ）
```java
class Shape {
    public double r=1.0;
    public void draw() {
        System.out.println("绘制形状");
    }
}
class Circle extends Shape {
    public double r=2.0;
    public void draw() {
        System.out.println("绘制圆形");
    }
    public void calculateArea() {
        System.out.println("计算圆面积");
    }
}
public class Test {
    public static void main(String[] args) {
        Shape s = new Circle();
        //此处可插入代码
    }
}
```

A. 如果在Test类中插入代码`s.draw();`则输出“绘制圆形”
B. 如果在Test类中插入代码`s.draw();`则输出“绘制形状”
C. 如果在Test类中插入代码`s.calculateArea();`则输出“计算圆面积”
D. 如果在Test类中插入代码`s.calculateArea();`则编译会出错
E. 如果在Test类中插入代码`System.out.println(s.r);`则输出2.0
F. 如果在Test类中插入代码`System.out.println(s.r);`则输出1.0

之前理解的重写规则还是正确的，并且编译还是先检查圆是不是形状，但是最逆天的来了

运行时字段是不会看你的重写的，而是根据你的引用值来选择输出哪个

**字段访问不采用实例方法重写时的动态绑定规则，而根据引用的编译时类型确定访问哪个字段。**

```java
Circle c = new Circle();
Shape s = c;

System.out.println(s.r); // 1.0：访问 Shape.r
System.out.println(c.r); // 2.0：访问 Circle.r

s.draw(); // 绘制圆形
c.draw(); // 绘制圆形
```

---

27、仔细阅读下面的程序代码，以下说法正确的是（         ）

```java
public class Test {
    public static void main(String[] args) {
        try {
            method1();
            System.out.print(1);
        } catch (NullPointerException e) {
            System.out.print(2);
        } finally {
            System.out.print(3);
        }
        System.out.print(4);
    }
    static void method1() {
        try {
            int num = 10 / 0;
            System.out.print(5);
        } catch (ArithmeticException e) {
            System.out.print(6);
            return;
        } finally {
            String str = null;
            str.length();
            System.out.print(7);
        }
        System.out.print(8);
    }
}
```

A．该代码会出现编译错误，因为异常类型不匹配
B．该代码能正常编译运行，输出结果为：6234
C．该代码能正常编译运行，输出结果为：634
D．该代码能正常编译运行，输出结果为：6734
E.   该代码能正常编译，运行时输出63后再报异常错误
F.   该代码能正常编译，运行时输出673后再报异常错误

java的规则，真正返回之前，会执行finally，然后接下来再是前面提到的，里面处理不了这个bug，所以交给外面一层去处理异常

---
28

|操作|C++|Java|
|---|---|---|
|数组访问|`arr[i]`|`arr[i]`|
|动态数组读取|`v[i]`|`list.get(i)`|
|动态数组修改|`v[i] = x`|`list.set(i, x)`|
|动态数组末尾添加|`v.push_back(x)`|`list.add(x)`|
|映射查询|`mp[key]` 或 `mp.at(key)`|`map.get(key)`|
|映射添加或修改|`mp[key] = value`|`map.put(key, value)`|
|字符串读取字符|`s[i]`|`s.charAt(i)`|

总之java不能使用C++的那种简单操作

还有map不会默认构造，会返回null

---

29、仔细阅读下面的代码，以下说法正确的是（        ）。

```java
abstract class AbstractClassA {
    abstract void methodA();
    void commonMethod() {
        System.out.println("Common method in AbstractClassA.");
    }
}
interface InterfaceB {
    void methodB();
}
interface InterfaceC extends AbstractClassA,InterfaceB {
    void methodC();
}
class ConcreteClass extends AbstractClassA implements InterfaceC {
    public void methodA() {
        System.out.println("methodA.");
    }
    public void methodC() {
        System.out.println("methodC.");
    }
}
```

A.以上程序能正常编译
B. 接口InterfaceB中的方法methodB前面缺少abstract
C.接口InterfaceC不能继承类AbstractClassA
D.类ConcreteClass中未实现接口InterfaceC继承InterfaceB的methodB方法

还是这个问题，具体类没有实现全部的功能