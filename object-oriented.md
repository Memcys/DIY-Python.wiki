# Python 面向对象极简介
以下参考 [Python class 说明文档](https://docs.python.org/3/tutorial/classes.html) 和 [6.0001 课程课件 8](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/lecture-slides-code/MIT6_0001F16_Lec8.pdf)。

名称说明：
- **命名空间 (namespace)** 是*映射*：对象 (object) $\mapsto$ 名称
- **作用域 (scope)** 是命名空间可以直接访问的文本区域
- **属性 (attribute)** 是指 `.` 后的名称

可以参见示例文件 `demo/object-oriented.ipynb`.

对象
----
Python 中的数据
```python
123
3.1416
'Python'
[2, 3, 5, 7]
```
等分别是一个**对象**。一个对象是一个**类型 (type)** 的**实例 (instance)**。
- Everything in Python is an object
你可以
- 创建一个类型的新对象
- 操作对象
- 清除对象 `del some-object`

对象是一种数据抽象，它有
- 内部表示
    - 通过数据**属性 (attribute)**，由 `.` 访问
- 与对象交互的**接口 (interface)**
    - 通过**方法 (method)**
    - 完成功能但隐藏实现


创建类 (class)
-------------
```python
class ClassName:
    <statement-1>
    .
    .
    .
    <statement-N>
```
创建一个名为 `ClassName` 的类。


实例化 (Instanciate)
-----
通过
```python
c = ClassName(para1, para2, ...)
```
创建一个实例后，即可使用它了。


函数 `dir()` 可以查看一个对象或一个实例的所有属性。例如
```python
dir(int)
```
查看整型的所有属性。


继承 (Inheritance)
------------------
```python
class DerivedClassName(Base1, Base2, ...):
    <statement-1>
    .
    .
    .
    <statement-N>
```
可以继承一个或多个父类。


Do It Yourself
--------------
- [ ] 创建一个自己的类
- [ ] 创建该类的实例