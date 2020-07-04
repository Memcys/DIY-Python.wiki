# Accelerating Python
这里仅讨论两种方案：[`Numba`][numba] 和 [`Cython`][cython].

本条内容对应示例代码 `demo/accelerating.ipynb`.

Numba
=====
导入方式：
```python
import numba
```
[Numba 官网][numba] 写道：
> Numba translates Python functions to optimized machine code at runtime using the industry-standard [LLVM](https://llvm.org/) compiler library.

建议阅读 [A ~5 minute guide to Numba](https://numba.pydata.org/numba-doc/latest/user/5minguide.html#a-5-minute-guide-to-numba) 以概览 Numba.

我们主要借助于装饰器 ([decorator](https://www.python.org/dev/peps/pep-0318/)) `jit` 来加速 Python **函数**，以及利用 `vectorize` 来向量化函数。
值得一提的是，`njit` 是 `jit(nopython=True)` 的别称。

`numba.jit`
-----------
该官网首页演示的利用 Monte Carlo 方法计算圆周率 $\pi$ 的代码：
```python
from numba import jit
import random

@jit(nopython=True)
def monte_carlo_pi(nsamples):
    acc = 0
    for i in range(nsamples):
        x = random.random()
        y = random.random()
        if (x ** 2 + y ** 2) < 1.0:
            acc += 1
    return 4.0 * acc / nsamples
```
相比于原 Python 代码，提速三个量级。


`numba.vectorize`
-----------------
当需要返回一个数列，且数列中每一个元素的计算方法一致时，使用向量化的函数有利于代码提速。

一个示例（见 `demo/accelerating.py`）如下：
```python
@numba.vectorize([numba.float32(numba.float32),
                  numba.float64(numba.float64)])
def jit_Heaviside(x):
    if x == 0.0:
        return 0.5
    if x < 0:
        return 0.0
    else:
        return 1.0
```
一些可选的编译选项：`fastmath`, `parallel`, `nopython`, `nogil`, `cache` 等在这里不作介绍。


Cython
======
[Cython 官网][cython] 写道：
> **Cython** is an **optimising static compiler** for both the **Python** programming language and the extended Cython programming language (based on **Pyrex**).

> The Cython language is a superset of the Python language that additionally supports calling C functions and declaring C types on variables and class attributes.

可见，"Cython" 可以有两层含义：
- Cython 编译器 (compiler)
- Cython 编程语言

以下参考 [Languages Basics](https://cython.readthedocs.io/en/latest/src/userguide/language_basics.html).

Cython 语言所写的源码的后缀可能有 `.py`, `.pyx`, `.pxd` 和 `pxi`. 需要与普通 Python 代码交互时，需要导入该源码对应的模块。
> - The implementation files, carrying a .py or .pyx suffix.
> - The definition files, carrying a .pxd suffix.
> - The include files, carrying a .pxi suffix.


这里仅介绍在 `Jupyter Notebook` 或 `Jupyter Lab` 快捷使用 `Cython` 的方式。


首先通过
```
%load_ext cython
```
加载 Cython Jupyter 扩展。在需要使用 cython 语言的代码块 (block) 首行添加
```
%%cython
```
Cython 试图通过引入静态类型来加速代码运行。Cython 以 `cdef` 声明 C 变量：
```cython
cdef int i, j, k
cdef float f, g[42], *h
```
以及 C 结构 (`struct`)，联合 (`union`) 或枚举 (`enum`)：
```cython
cdef struct Grail:
    int age
    float volume

cdef union Food:
    char *spam
    float *eggs

cdef enum CheeseType:
    cheddar, edam,
    camembert

cdef enum CheeseState:
    hard = 1
    soft = 2
    runny = 3
```
甚至是类 (`class`)：
```cython
cdef class Shrubbery:
    cdef int width, height

    def __init__(self, w, h):
        self.width = w
        self.height = h

    def describe(self):
        print("This shrubbery is", self.width,
              "by", self.height, "cubits.")
```


评论
====
- `Numba` 借助 `LLVM` 实现即时 (Just-In-Time) 编译
- 借助装饰器 (decorator)，`Numba` 几乎不必修改原 Python 代码，即可实现对特定 Python 函数的优化，特别是与 for 循环和 NumPy 相关的优化
- `Cython` 把 C 语言引入 Python
- `Cython` 在几乎不修改原 Python 代码的基础上，优化幅度较小；为得到较好的优化，需要对原 Python 代码进行较大的修改



[numba]: https://numba.pydata.org/
[cython]: https://cython.org/