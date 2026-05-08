# 第 1 章 Python 入门

Python 是一门通用高级语言。Python 官方对它的定位是：能够让使用者快速工作，并有效集成系统；它的语法和缩进结构也使有经验的程序员较容易上手。 在统计、机器学习和科学计算中，Python 的典型工作方式并不是“所有事情都用纯 Python 循环完成”，而是让 Python 负责表达模型、组织数据流、调用算法、展示结果，而把高强度数值计算交给 NumPy、SciPy、scikit-learn、PyTorch、JAX、Numba 或底层 C/C++/Fortran 实现。NumPy 官方将其描述为提供数学函数、随机数生成、线性代数、傅里叶变换等数值计算能力的基础工具；SciPy 则提供优化、积分、插值、特征值、代数方程、微分方程、统计等算法。

从统计数学建模角度看，Python 的速度有三层含义：

第一是**开发速度**。Python 语法接近伪代码，列表、字典、函数、类、模块、异常处理和文件操作都相对直接。对于建模者而言，Python 允许我们很快把数学想法翻译成可运行代码。

第二是**运行速度**。纯 Python 循环通常不适合处理大规模数值循环；但是通过 NumPy 数组、向量化计算、SciPy 算法、Numba JIT 编译或深度学习框架，很多计算可以接近底层语言实现的效率。

第三是**学习速度**。Python 的交互式环境非常适合边学边做：在 Jupyter Notebook 中，代码、公式、图形、解释文字和实验结果可以放在同一个文档中。Jupyter 官方也将 Notebook 描述为可以组合实时代码、公式、叙述文本、可视化和交互输出的计算文档平台。

阅读本书不要求读者已经系统学习过概率统计，因为后续章节会把 Python 语言学习与概率、统计、数据科学、机器学习和人工智能的基本概念结合起来。不过，读者最好具备大学入门水平的数学基础，能够理解函数、矩阵、求和符号、微积分和基础离散数学。

本书也不是零基础编程教材，但并不假设读者是专业软件工程师。只要曾经接触过一种编程语言，例如 C、C++、Java、MATLAB、R、JavaScript、Julia 或 Python，就可以跟随本章代码示例学习。阅读时既可以顺序推进，也可以把每个代码清单当作独立实验。代码示例的目标不是展示复杂的软件工程结构，而是用尽量短、清楚、可运行的 Python 程序说明统计建模中的核心思想。多数代码片段都可以直接复制到 `.py` 文件或 Jupyter Notebook 中运行。

本章先介绍 Python 语言概览，再说明 Python 环境、交互式解释器、Jupyter 和包管理；随后通过排序、多项式求根、马尔可夫链和文本处理进行示例速成，并继续介绍绘图、图像、可视化、随机数和蒙特 Carlo 模拟，最后说明 Python 与其他语言和系统的集成方式。

## 1.1 语言概览

### Python 概述

Python 与许多统计建模语言相比有几个显著特点。Python 使用缩进表达代码块，而不是依赖花括号或 `end` 这样的结束标记，因此代码通常更易读，但缩进错误也会直接改变程序含义。Python 是动态强类型语言，变量名绑定对象，对象本身有类型，类型错误通常在运行时暴露；这种方式有利于快速原型开发，但大型项目仍然需要测试和类型提示。Python 的索引从 `0` 开始，这与 R、Julia、MATLAB 的一基索引不同。Python 中的 `list`、`dict`、`set` 是可变对象，`tuple`、`str` 和数值对象通常不可变，因此函数参数、复制和原地修改需要格外注意。Python 的建模能力高度依赖 NumPy、SciPy、pandas、scikit-learn 等成熟生态，同时也鼓励鸭子类型，即更关注对象能够完成什么操作，而不是总是追问对象属于哪个具体类型。现代 Python 还支持 `x: float`、`-> int` 等类型注解，它们便于维护大型项目，但默认不会强制进行运行时类型检查。

### 几个基础命令

我们从一个扩展版 “Hello world” 开始。下面的代码展示了字符串、列表、循环、列表推导式、平方运算和平方根计算。

**代码清单 1.1：问候语与完全平方数**

```python
from math import sqrt

print("There is more than one way to say hello:")

# This is a list consisting of three strings.
hello_list = ["Hello", "G'day", "Shalom"]

for phrase in hello_list:
    print("\t" + phrase + " World!")

print("\nThese squares are just perfect:")

# This construct is called a list comprehension.
squares = [i**2 for i in range(11)]

# You can loop over elements of a list without indexing.
for s in squares:
    print(s, end=" ")

roots = [sqrt(s) for s in squares]
roots
```

在普通 `.py` 文件中，最后一行 `roots` 不会自动显示；在 Jupyter Notebook 中，一个代码单元的最后一个表达式通常会被显示。因此，在 Notebook 中可能会看到类似输出：

```text
There is more than one way to say hello:
    Hello World!
    G'day World!
    Shalom World!

These squares are just perfect:
0 1 4 9 16 25 36 49 64 81 100

[0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0]
```

这里有几个重要细节。

`print()` 用于打印字符串或对象。字符串中的 `\t` 表示制表符，`\n` 表示换行。Python 中的乘方运算符是 `**`，不是 `^`。例如，`i**2` 表示 $i^2$，而 `i^3` 在 Python 中不是三次方，而是按位异或。`range(11)` 产生从 `0` 到 `10` 的整数序列，不包含右端点 `11`。这与数学中的闭区间写法不同，也与 Julia 的 `0:10` 写法不同。

Python 的列表索引从 `0` 开始。如果 `hello_list = ["Hello", "G'day", "Shalom"]`，那么 `hello_list[0]` 是 `"Hello"`，`hello_list[1]` 是 `"G'day"`，`hello_list[2]` 是 `"Shalom"`。这点对从 MATLAB、R 或 Julia 转到 Python 的读者尤其重要。

### 列表推导式与可迭代对象

列表推导式是 Python 中极其常用的表达方式。Python 官方教程也将列表推导式描述为创建列表的简洁方法，常用于对序列中每个元素施加某种操作，或筛选满足条件的元素。

一般形式为：

```text
[f(x) for x in A]
```

其中 `A` 是某种可迭代对象，例如列表、元组、字符串、字典、集合、`range` 对象或 NumPy 数组。下面给出一个更具体的例子。

**代码清单 1.2：使用列表推导式**

```python
from math import sqrt

array1 = [(2*n + 1)**2 for n in range(1, 6)]
array2 = [sqrt(i) for i in array1]

print(type(range(1, 6)), type(array1), type(array2))

range(1, 6), array1, array2
```

在 Jupyter Notebook 中，输出可能为：

```text
<class 'range'> <class 'list'> <class 'list'>

(range(1, 6), [9, 25, 49, 81, 121], [3.0, 5.0, 7.0, 9.0, 11.0])
```

注意，`range(1, 6)` 表示整数 $1,2,3,4,5$，右端点 `6` 不包含在内。`range` 对象本身不会立即生成一个完整列表，它更像一个惰性序列。若要显式变成列表，可以写：

```python
list(range(1, 6))
```

输出为：

```text
[1, 2, 3, 4, 5]
```

Python 还支持生成器表达式：

```python
sum(i**2 for i in range(1_000_000))
```

这里圆括号中的表达式不会一次性构造一个巨大列表，而是逐个产生元素并传给 `sum()`。在大规模统计计算中，这有助于节省内存。

### 获取帮助

Python 的帮助系统非常丰富。最直接的方式是使用 `help()`：

```python
from math import sqrt

help(sqrt)
```

在 IPython 或 Jupyter 中，也可以使用问号：

```text
sqrt?
```

还可以用 `dir()` 查看对象包含的属性和方法：

```python
dir(list)
```

官方 Python 文档包含教程、标准库参考、语言参考、安装和使用说明等部分。 对第三方包，应优先参考对应项目的官方文档，例如 NumPy、pandas、SciPy、Matplotlib 和 scikit-learn 文档。

### 运行速度与性能

Python 的运行性能需要用正确方式理解。纯 Python 循环在大规模数值运算中往往较慢，因为每一步都要处理 Python 对象、动态类型和解释器调度。但 Python 的科学计算生态通常把核心计算放在 NumPy、SciPy 或其他底层实现中。结果是：代码看起来是 Python，计算密集部分却可能在 C、C++、Fortran、LLVM 或 GPU 后端中完成。

下面用一个简单统计模拟说明这个差异。我们希望生成很多组随机数，每组取平均数，然后估计这些均值的 1% 和 99% 分位数。

**代码清单 1.3：较慢的纯 Python 写法**

```python
import time
import numpy as np

rng = np.random.default_rng(1974)

start = time.perf_counter()

data = []
for _ in range(50_000):
    group = []
    for _ in range(500):
        group.append(rng.random())
    data.append(sum(group) / len(group))

q01, q99 = np.quantile(data, [0.01, 0.99])

end = time.perf_counter()

print("98% 的样本均值位于估计区间：", (q01, q99))
print("耗时秒数：", end - start)
```

这段代码清楚，但效率不高。原因是它频繁创建 Python 列表、频繁调用 `append()`，并在 Python 层进行大量循环。对于教学和小规模实验，这样写没有问题；对于大规模 Monte Carlo 模拟，这种写法通常不是最优。

下面是更符合 Python 科学计算风格的写法。

**代码清单 1.4：向量化的 NumPy 写法**

```python
import time
import numpy as np

rng = np.random.default_rng(1974)

start = time.perf_counter()

data = rng.random((50_000, 500)).mean(axis=1)
q01, q99 = np.quantile(data, [0.01, 0.99])

end = time.perf_counter()

print("98% 的样本均值位于估计区间：", (q01, q99))
print("耗时秒数：", end - start)
```

这里 `rng.random((50_000, 500))` 一次性生成一个二维数组，`mean(axis=1)` 沿每一行取均值。代码更短，通常也更快。但是向量化并不是万能的：如果数组过大，一次性分配内存可能造成内存压力。实际建模时，需要在速度、内存和代码清晰度之间权衡。

Python 标准库提供了 `timeit`、`profile`、`cProfile` 等性能分析工具；官方文档说明 `cProfile` 和 `profile` 可以提供程序各部分执行次数和耗时的确定性 profiling 统计。 在 Jupyter 中，还常用 `%timeit`、`%%timeit`、`%prun` 等魔法命令进行快速性能测试。

### 类型、鸭子类型与类型提示

Python 中可以用 `type()` 查看对象类型：

```python
x = 3
y = 3.0
z = "3"

print(type(x), type(y), type(z))
```

输出为：

```text
<class 'int'> <class 'float'> <class 'str'>
```

Python 是强类型语言。例如：

```python
try:
    3 + "3"
except TypeError as exc:
    print(type(exc).__name__ + ":", exc)
```

这段程序会捕获并打印 `TypeError`，因为整数和字符串不能直接相加。Python 也是动态类型语言，因为变量名不需要提前声明类型：

```python
x = 3
x = "now x is a string"
```

这在 Python 中是合法的，因为 `x` 只是一个名字，它先绑定到整数对象，后来又绑定到字符串对象。

现代 Python 鼓励在较大项目中使用类型提示：

**代码清单 1.5：类型提示**

```python
from collections.abc import Sequence

def sample_mean(values: Sequence[float]) -> float:
    return sum(values) / len(values)

data: list[float] = [1.2, 3.4, 5.6]
print(sample_mean(data))
```

类型提示使代码更易读，也方便工具进行静态检查。但默认情况下，Python 不会因为类型提示而自动拒绝错误类型；类型提示主要服务于编辑器、静态检查器和读者。官方 typing 文档也说明，`typing` 模块提供了更复杂类型提示的表达词汇。

Python 与 Julia 的一个重要差异是：Julia 的函数调用核心机制是多重派发，而 Python 的常规函数不是多重派发。Python 更常使用鸭子类型、多态方法和对象协议。例如，只要一个对象支持迭代，就可以放进 `for` 循环；只要对象实现了合适的方法，就可以参与某些运算。Python 标准库也提供 `functools.singledispatch`，但这不是 Python 日常建模代码的核心风格。

### 变量作用域、局部变量与全局变量

Python 的变量作用域通常用 LEGB 规则理解。名称查找会先从函数内部的局部作用域开始，再查找外层嵌套函数作用域，随后进入模块全局作用域，最后才查找 Python 内置作用域。

下面的例子展示了全局变量、局部变量、原地修改和重新绑定之间的差异。

**代码清单 1.6：变量作用域**

```python
data = [1, 2, 3]

s = 0
beta, gamma = 2, 1

for i, value in enumerate(data):
    print(i, end=" ")
    s += beta * value
    data[i] *= -1

print("\nSum of data in external scope:", s)

def sum_data(beta):
    s = 0
    for value in data:
        s += value + gamma
    return s

print("Sum of data in a function:", sum_data(beta / 2))
print("s =", s)
print("data =", data)
```

输出类似：

```text
0 1 2
Sum of data in external scope: 12
Sum of data in a function: -3
s = 12
data = [-1, -2, -3]
```

这里 `data`、`s`、`beta` 和 `gamma` 定义在模块层面，可以称为全局变量。在 `for` 循环中，`s += beta * value` 会修改外部的 `s`，因为这段循环仍在模块作用域中。`data[i] *= -1` 会修改列表中的元素，因此 `data` 的内容发生变化。

在函数 `sum_data()` 内部，`s = 0` 创建了一个局部变量 `s`，它不同于函数外部的全局变量 `s`。函数内部可以读取全局变量 `data` 和 `gamma`，但如果想在函数内部重新绑定全局变量，就需要使用 `global`：

```python
counter = 0

def increment():
    global counter
    counter += 1
```

实际项目中应尽量减少全局变量，尤其是可变全局状态。对于统计建模代码，更好的方式是把数据作为函数参数传入，并把结果作为返回值传出。

------

## 1.2 环境配置与交互界面

### 命令行交互界面

安装 Python 后，可以在终端中输入：

```bash
python
```

或在某些系统中输入：

```bash
python3
```

进入交互式 REPL。REPL 是 Read-Evaluate-Print Loop 的缩写，表示“读取、求值、打印、循环”。例如：

```text
>>> 1 + 2
3
>>> import math
>>> math.sqrt(9)
3.0
```

REPL 适合做小实验，但不适合组织较长代码。较长代码通常写在 `.py` 文件中。例如创建 `hello.py`：

```python
print("Hello Python")
```

然后在终端运行：

```bash
python hello.py
```

Python 文件常见组织方式如下：

```python
def main():
    print("Hello from main!")

if __name__ == "__main__":
    main()
```

这段结构的含义是：当该文件被直接运行时，执行 `main()`；当该文件被其他模块导入时，不自动执行 `main()`。这对构建可复用模块很重要。

### IPython 与 Jupyter Notebook

IPython 是增强型交互环境，Jupyter Notebook 则是浏览器中的计算文档。Jupyter Notebook 可以把代码、运行结果、图形、公式和说明文字组织在一起，非常适合教学、探索性数据分析和建模实验。Jupyter 文档也强调 Notebook 适合快速原型、解释代码、探索和可视化数据、分享想法。

Notebook 文件扩展名是 `.ipynb`。每个 Notebook 包含多个单元格，代码单元格用于编写并执行 Python 代码，Markdown 单元格用于书写标题、说明文字、公式、图片和链接，原始文本单元格则保留未经解释的文本。常用操作包括用 `Shift + Enter` 运行当前单元格并跳到下一个，用 `Ctrl + Enter` 只运行当前单元格，用 `A` 和 `B` 在当前单元格上方或下方插入新单元格，用 `M` 和 `Y` 在 Markdown 单元格与代码单元格之间切换。

### 虚拟环境与包管理

Python 项目应使用虚拟环境隔离依赖。标准库的 `venv` 模块可以创建轻量虚拟环境，每个环境有自己独立安装的包。

在 macOS 或 Linux 中：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy scipy pandas matplotlib scikit-learn jupyter
```

在 Windows PowerShell 中：

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy scipy pandas matplotlib scikit-learn jupyter
```

`pip` 是 Python 的包安装工具，常用于从 Python Package Index 安装包；PyPI 官方将其描述为 Python 软件的仓库，帮助用户查找和安装 Python 社区开发和共享的软件。

保存依赖列表：

```bash
python -m pip freeze > requirements.txt
```

在另一台机器上安装相同依赖：

```bash
python -m pip install -r requirements.txt
```

对于科学计算，也常使用 Conda 或 Mamba 管理环境，尤其是在需要复杂二进制依赖、GPU 支持或跨平台部署时。

### 本书使用的 Python 包

本书后续代码会使用一组常见 Python 包。标准库中的 `math` 提供基础数学函数，`statistics` 提供基础统计函数，`random` 生成伪随机数，`json` 负责 JSON 解析与生成，`pathlib` 管理文件路径，`collections` 提供 `Counter`、`defaultdict` 等数据结构，`itertools` 提供迭代器工具，`typing` 支持类型提示。科学计算生态中，`numpy` 负责数组、线性代数、随机数和向量化计算，`scipy` 提供优化、积分、统计、信号处理和稀疏矩阵等算法，`pandas` 处理表格数据、时间序列和数据清洗，`matplotlib` 负责静态、动态和交互式可视化，`seaborn` 提供统计图形接口，`statsmodels` 支持统计模型、回归和时间序列，`scikit-learn` 覆盖机器学习、预处理、模型选择与评估。与外部数据和系统交互时，`requests` 用于 HTTP 请求，`beautifulsoup4` 用于 HTML/XML 解析。性能和特殊任务方面，`numba` 可以对部分 Python/NumPy 代码进行 JIT 编译，`sympy` 支持符号计算，`networkx` 用于图论与网络分析。

pandas 官方将其描述为提供高性能、易用数据结构和数据分析工具的 Python 库；Matplotlib 是用于创建静态、动态和交互式可视化的综合库；scikit-learn 官方定位为 Python 中的机器学习工具，支持预测数据分析并构建在 NumPy 等生态之上。

------

## 1.3 通过示例快速入门

几乎所有过程式编程语言都需要函数、条件语句、循环和数组；几乎所有科学计算语言都需要矩阵运算、绘图、浮点数计算和随机数模拟。下面通过四个例子展示 Python 的基本建模风格。

### 冒泡排序

第一个例子是冒泡排序。实际工作中不应自己实现冒泡排序，因为 Python 已经提供高效排序函数。但这个例子有助于理解循环、条件判断、列表索引、原地修改和函数定义。

**代码清单 1.7：冒泡排序**

```python
def bubble_sort_inplace(a):
    n = len(a)

    for i in range(n - 1):
        for j in range(n - 1 - i):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]

    return a

data = [65, 51, 32, 12, 23, 84, 68, 1]
bubble_sort_inplace(data)
```

输出：

```text
[1, 12, 23, 32, 51, 65, 68, 84]
```

Python 中没有 Julia 常见的 `sort!` 命名约定。Python 通常通过函数行为区分是否原地修改。例如：

```python
data = [3, 1, 2]

sorted_data = sorted(data)  # 返回新列表，不修改 data
data.sort()                 # 原地修改 data
```

`a[j], a[j + 1] = a[j + 1], a[j]` 是 Python 的元组解包赋值，可以简洁地交换两个元素。注意 Python 索引从 0 开始，因此长度为 `n` 的列表合法索引是 `0, 1, ..., n-1`。

冒泡排序的比较次数数量级是 $O(n^2)$。当 $n$ 很大时，它远慢于 Python 内置排序。Python 内置排序基于 Timsort，适合实际使用：

```python
data = [65, 51, 32, 12, 23, 84, 68, 1]
data.sort()
```

### 多项式求根

现在考虑数值分析中的多项式求根问题。设

$$
f(x)=a_0+a_1x+a_2x^2+\cdots+a_nx^n.
$$

例如：

$$
f(x)=1+3x-10x^2.
$$

解析解为：

$$
x=\frac{-3\pm\sqrt{3^2-4(-10)(1)}}{2(-10)}
=\frac{3\mp 7}{20},
$$

因此两个根是 $-0.2$ 和 $0.5$。

下面用 Python 构造一个多项式函数生成器，然后用 SciPy 求根。

**代码清单 1.8：多项式求根**

```python
from scipy.optimize import brentq

def polynomial_generator(*coefficients):
    def poly(x):
        return sum(a * x**i for i, a in enumerate(coefficients))
    return poly

polynomial = polynomial_generator(1, 3, -10)

zero_vals = [
    brentq(polynomial, -1.0, 0.0),
    brentq(polynomial, 0.0, 1.0),
]

print("Zeros of the function f(x):", zero_vals)
```

输出：

```text
Zeros of the function f(x): [-0.2, 0.5]
```

这里 `*coefficients` 表示函数可以接受任意多个位置参数。`polynomial_generator(1, 3, -10)` 生成的是：

$$
f(x)=1+3x-10x^2.
$$

内部函数 `poly(x)` 捕获了外部函数中的 `coefficients`，这种机制称为闭包。Python 中函数是一等对象，可以赋值给变量、作为参数传入另一个函数，也可以作为返回值返回。

`brentq()` 是 SciPy 的一维求根方法，它要求给定区间两端函数值异号。这个要求本身也很符合数值分析中的思维：算法不是魔法，给算法的输入必须满足它的数学前提。

如果只想求多项式所有根，也可以用 NumPy：

```python
import numpy as np

# 系数按降幂排列：-10*x^2 + 3*x + 1
roots = np.roots([-10, 3, 1])
print(roots)
```

输出近似为：

```text
[ 0.5 -0.2]
```

### 马尔可夫链的稳态分布

考虑一个简单天气模型，天气有三种状态，分别是晴天、多云和下雨。

每天的天气只依赖于前一天的天气，转移概率矩阵为：

$$
P=
\begin{bmatrix}
0.5 & 0.4 & 0.1\
0.3 & 0.2 & 0.5\
0.5 & 0.3 & 0.2
\end{bmatrix}.
$$

其中 $P_{ij}$ 表示今天处于状态 $i$ 时，明天转移到状态 $j$ 的概率。我们希望计算长期稳定分布：

$$
\pi P=\pi,\qquad \sum_i \pi_i=1.
$$

下面用四种方式求解：矩阵高次幂、线性方程组、特征向量和 Monte Carlo 模拟。

**代码清单 1.9：马尔可夫链稳态分布**

```python
import numpy as np
from numpy.linalg import eig, solve

P = np.array([
    [0.5, 0.4, 0.1],
    [0.3, 0.2, 0.5],
    [0.5, 0.3, 0.2],
])

# 第一种方法：转移矩阵高次幂。
pi_prob_1 = np.linalg.matrix_power(P, 100)[0, :]

# 第二种方法：求解线性方程组。
A = np.vstack([
    (P.T - np.eye(3))[:2, :],
    np.ones(3),
])
b = np.array([0.0, 0.0, 1.0])
pi_prob_2 = solve(A, b)

# 第三种方法：取特征值 1 对应的特征向量。
eigenvalues, eigenvectors = eig(P.T)
idx = np.argmax(np.abs(eigenvalues))
highest_vec = np.real(eigenvectors[:, idx])
pi_prob_3 = highest_vec / highest_vec.sum()

# 第四种方法：蒙特 Carlo 模拟。
rng = np.random.default_rng(2024)
num_in_state = np.zeros(3, dtype=int)
state = 0
N = 1_000_000

for _ in range(N):
    num_in_state[state] += 1
    state = rng.choice(3, p=P[state, :])

pi_prob_4 = num_in_state / N

result = np.column_stack([pi_prob_1, pi_prob_2, pi_prob_3, pi_prob_4])
print(result)
```

输出近似为：

```text
[[0.4375   0.4375   0.4375   0.43833 ]
 [0.3125   0.3125   0.3125   0.312141]
 [0.25     0.25     0.25     0.249529]]
```

前三种方法给出理论数值，第四种方法通过模拟逼近理论值。这里有几个 Python 细节：

`np.array()` 创建 NumPy 数组。`P.T` 表示矩阵转置。`np.eye(3)` 创建 $3\times3$ 单位矩阵。`np.vstack()` 纵向拼接数组。`solve(A, b)` 求解线性方程组 $Ax=b$。`rng.choice(3, p=P[state, :])` 根据当前状态所在行的概率分布随机抽取下一个状态。

NumPy 不是 Python 内置列表的简单替代品，而是科学计算中最重要的数据结构之一。它提供多维数组、广播、线性代数、随机数生成和大量向量化操作，是 Python 数值计算生态的基础。

### 网络接口、JSON 与字符串处理

下面的例子展示 Python 如何从网络接口获取 JSON 数据，并对其中的字符串字段做简单统计。示例使用一个公开的测试接口，它返回若干篇文章的元数据；我们取出用户 1 发布的文章标题，统计这些标题中的英文词频，并查看第一篇文章标题。Python 标准库自带 `json`，而 HTTP 请求常用第三方包 `requests`。

**代码清单 1.10：网络接口、JSON 与字符串解析**

```python
import json
import re
from collections import Counter

import requests

url = "https://jsonplaceholder.typicode.com/posts"
response = requests.get(url, timeout=30)
response.raise_for_status()
posts = json.loads(response.text)

user_id = 1
titles = [post["title"] for post in posts if post["userId"] == user_id]
words = re.findall(r"[A-Za-z]+", " ".join(titles).lower())
counts = Counter(words)

print("用户 1 的文章数量:", len(titles))
print("标题高频词:", counts.most_common(5))
print("第一篇标题:", titles[0])
```

联网环境中，该程序的输出为：

```text
用户 1 的文章数量: 10
标题高频词: [('est', 3), ('eum', 3), ('dolorem', 3), ('aut', 2), ('repellat', 2)]
第一篇标题: sunt aut facere repellat provident occaecati excepturi optio reprehenderit
```

这段代码包含几个常用技术点：

`requests.get()` 发起 HTTP 请求。`raise_for_status()` 会在 HTTP 请求失败时抛出异常，避免悄悄处理错误页面。`json.loads()` 把 JSON 字符串解析为 Python 对象，这里得到的是由字典组成的列表。列表推导式用于筛选指定用户的标题，`re.findall()` 使用正则表达式提取单词，`Counter` 则用于统计词频。

------

## 1.4 绘图、图像与图形

Python 中有很多绘图工具。Matplotlib 是最基础、最通用的科学绘图库，官方文档将其描述为用于创建静态、动态和交互式可视化的综合库。 pandas、seaborn、plotly、bokeh、altair 等库则在不同场景下提供更高级接口。

### Matplotlib 基础绘图

**代码清单 1.11：第一幅图**

```python
import numpy as np
import matplotlib.pyplot as plt

plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "Noto Sans SC"]
plt.rcParams["axes.unicode_minus"] = False

x = np.linspace(0, 2*np.pi, 400)
y1 = np.sin(x)
y2 = np.cos(x)

plt.figure(figsize=(7, 4))
plt.plot(x, y1, label="sin(x)")
plt.plot(x, y2, label="cos(x)")
plt.xlabel("x")
plt.ylabel("函数值")
plt.title("正弦函数与余弦函数")
plt.legend()
plt.grid(True)
plt.show()
```

![1-1](D:/workdata/ReadingBook/Statistics with Julia/python描述/doc/image/1-1.png)

*图 1.1：正弦函数与余弦函数。*

`np.linspace(0, 2*np.pi, 400)` 生成 400 个等距点。`plt.plot()` 绘制曲线。`plt.xlabel()`、`plt.ylabel()` 和 `plt.title()` 添加坐标轴和标题。`plt.show()` 显示图形。

在 Jupyter 中，也常使用：

```python
%matplotlib inline
```

或在较新环境中直接显示图形。

### 统计图形

统计建模中常用直方图、密度曲线、箱线图、散点图和残差图。下面模拟标准正态随机变量并绘制直方图。

**代码清单 1.12：直方图与密度曲线**

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "Noto Sans SC"]
plt.rcParams["axes.unicode_minus"] = False

rng = np.random.default_rng(2024)
data = rng.normal(loc=0.0, scale=1.0, size=10_000)

x = np.linspace(-4, 4, 400)

plt.figure(figsize=(7, 4))
plt.hist(data, bins=50, density=True, alpha=0.6, label="模拟结果")
plt.plot(x, norm.pdf(x), label="标准正态密度")
plt.xlabel("x")
plt.ylabel("密度")
plt.title("直方图与理论密度")
plt.legend()
plt.show()
```

![1-2](D:/workdata/ReadingBook/Statistics with Julia/python描述/doc/image/1-2.png)

*图 1.2：标准正态模拟样本的直方图与理论密度曲线。*

这里 `density=True` 表示直方图面积归一化为 1，使其可以和概率密度函数比较。`scipy.stats.norm.pdf(x)` 给出标准正态分布的密度值。

### 建模中的随机性

在科学计算中，图像也可以看作数组。灰度图像可以看作二维数组，彩色图像通常可以看作三维数组。下面构造一个简单二维函数并画出热力图。

**代码清单 1.13：热力图**

```python
import numpy as np
import matplotlib.pyplot as plt

plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "Noto Sans SC"]
plt.rcParams["axes.unicode_minus"] = False

x = np.linspace(-3, 3, 200)
y = np.linspace(-3, 3, 200)

X, Y = np.meshgrid(x, y)
Z = np.exp(-(X**2 + Y**2)) * np.cos(4*X) * np.sin(4*Y)

plt.figure(figsize=(6, 5))
plt.imshow(
    Z,
    extent=[x.min(), x.max(), y.min(), y.max()],
    origin="lower",
    aspect="auto",
)
plt.colorbar(label="函数值")
plt.xlabel("x")
plt.ylabel("y")
plt.title("二维函数")
plt.show()
```

![1-3](D:/workdata/ReadingBook/Statistics with Julia/python描述/doc/image/1-3.png)

*图 1.3：二维函数的热力图。*

`np.meshgrid()` 把一维网格扩展成二维坐标矩阵。`imshow()` 可以显示二维数组。热力图在概率密度、损失函数曲面、相关矩阵、混淆矩阵、空间统计和图像处理中都很常用。

------

## 1.5 随机数与蒙特 Carlo 模拟

许多统计模型和机器学习方法都依赖随机数。严格地说，计算机生成的大多数“随机数”是伪随机数。它们由确定性算法和初始种子生成，表面上具有随机性。设置相同种子，通常会得到相同随机序列，这对实验复现非常重要。

Python 标准库有 `random` 模块；科学计算中更推荐使用 NumPy 的随机数生成器。NumPy 官方文档强调其提供随机数生成器、线性代数例程和其他数值工具；现代 NumPy 推荐使用 `default_rng()` 创建随机数生成器对象。

### 种子与可复现性

**代码清单 1.14：使用种子生成伪随机数**

```python
import numpy as np

rng = np.random.default_rng(1974)
print("Seed 1974:", rng.random(), rng.random(), rng.random())

rng = np.random.default_rng(1975)
print("Seed 1975:", rng.random(), rng.random(), rng.random())

rng = np.random.default_rng(1974)
print("Seed 1974:", rng.random(), rng.random(), rng.random())
```

第一行和第三行使用同一个种子，因此会产生同样的前三个随机数。第二行使用不同种子，因此序列不同。

推荐使用显式随机数生成器对象：

```python
import numpy as np

rng = np.random.default_rng(2024)
```

而不是在整个程序中依赖某个全局随机状态。显式传递 `rng` 可以让模拟函数更容易复现、测试和并行化。

### 蒙特 Carlo 模拟

Monte Carlo 方法的核心思想是：通过重复随机抽样，把复杂的数学量转化为样本平均或样本比例。下面用 Monte Carlo 方法估计圆周率 $\pi$。

单位正方形 $[0,1]\times[0,1]$ 中，落在四分之一单位圆内的点满足：

$$
x^2+y^2\le 1.
$$

该区域面积为 $\pi/4$。因此，如果随机点均匀落在单位正方形中，那么：

$$
\pi \approx 4 \times \frac{\text{number of points inside quarter circle}}{\text{number of total points}}.
$$

**代码清单 1.15：用蒙特 Carlo 方法估计圆周率**

```python
import numpy as np

rng = np.random.default_rng(1974)

N = 1_000_000
x = rng.random(N)
y = rng.random(N)

inside = x**2 + y**2 <= 1
pi_hat = 4 * inside.mean()

print(pi_hat)
```

输出可能接近：

```text
3.142908
```

增加 `N` 通常会提高估计精度，但计算量也会增加。Monte Carlo 方法的典型误差阶是 $O(N^{-1/2})$，这意味着样本量扩大 100 倍，误差大约缩小到原来的十分之一。

### 随机游走与随机数生成器传递

下面构造二维随机游走。每一步向上、向右、向下或向左移动。向上和向右步长为 1；向下和向左步长为 $[0,2+\alpha]$ 上的均匀随机数。当 $\alpha>0$ 时，路径会倾向于向左下方漂移。

**代码清单 1.16：随机游走与随机数生成器**

```python
import numpy as np
import matplotlib.pyplot as plt

plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "Noto Sans SC"]
plt.rcParams["axes.unicode_minus"] = False

def path(rng, alpha, n=5_000):
    x, y = 0.0, 0.0
    x_data, y_data = [], []

    for _ in range(n):
        flip = rng.integers(1, 5)

        if flip == 1:
            x += 1
        elif flip == 2:
            y += 1
        elif flip == 3:
            x -= (2 + alpha) * rng.random()
        else:
            y -= (2 + alpha) * rng.random()

        x_data.append(x)
        y_data.append(y)

    return np.array(x_data), np.array(y_data)

alphas = [0.00, 0.01, 0.02, 0.03]

plt.figure(figsize=(7, 5))

for alpha in alphas:
    rng = np.random.default_rng(1234)
    x_data, y_data = path(rng, alpha)
    plt.plot(x_data, y_data, label=f"alpha={alpha}")

plt.xlabel("x")
plt.ylabel("y")
plt.title("使用共同随机数的随机游走")
plt.legend()
plt.show()
```

![1-4](D:/workdata/ReadingBook/Statistics with Julia/python描述/doc/image/1-4.png)

*图 1.4：使用共同随机数比较不同参数下的随机游走路径。*

这个例子有一个重要技巧：每条路径都使用相同的种子。这样不同 $\alpha$ 下的路径差异更多来自参数变化，而不是随机噪声变化。这类方法在仿真实验中称为 common random numbers，常用于降低比较不同方案时的 Monte Carlo 噪声。

如果希望每条路径完全独立，可以把 `rng = np.random.default_rng(1234)` 放到循环外，并在每次调用 `path()` 时使用同一个不断推进状态的生成器，或者为每条路径创建不同种子。

### 建模中的随机性

在统计建模中，随机数常用于模拟概率模型、分析参数不确定性、进行 bootstrap 和置换检验、划分交叉验证数据、执行随机梯度下降、开展贝叶斯抽样和马尔可夫链蒙特 Carlo 计算，也常用于随机森林、集成学习、深度学习初始化和小批量训练。

在论文、作业和项目中，应明确记录随机种子、软件版本和关键依赖。这样别人才能复现实验结果。

------

## 1.6 与其他语言和系统集成

Python 的一个核心优势是“胶水语言”能力。它可以调用 C、C++、Fortran、R、Julia、SQL、Shell、JavaScript 服务、REST API 和 GPU 后端。许多 Python 科学计算包本身就依赖底层高性能实现。NumPy、SciPy 等库让用户在 Python 中使用高级接口，同时调用经过优化的底层数值代码。

### 调用编译型数值库

在日常建模中，我们很少直接写 C 或 Fortran，却经常间接使用它们。例如：

```python
import numpy as np

A = np.random.default_rng(0).normal(size=(1_000, 1_000))
b = np.random.default_rng(1).normal(size=1_000)

x = np.linalg.solve(A, b)
```

这段代码看起来是 Python，但线性方程组求解通常会调用底层 BLAS/LAPACK 实现。建模者需要理解的是接口、数据结构和数值稳定性，而不是每次都手写底层矩阵分解。

### 使用 Numba 进行即时编译

当某段代码很难向量化，又包含大量数值循环时，可以考虑 Numba。Numba 官方将其描述为开源 JIT 编译器，可以把一部分 Python 和 NumPy 代码转换成快速机器码。

**代码清单 1.17：用 Numba 加速循环**

```python
import numpy as np
from numba import njit

@njit
def simulate_sum(x):
    s = 0.0
    for i in range(x.size):
        s += np.sin(x[i]) ** 2 + np.cos(x[i]) ** 2
    return s

x = np.linspace(0, 100, 1_000_000)
print(simulate_sum(x))
```

第一次调用时，Numba 需要编译函数，因此可能较慢；后续调用通常会更快。Numba 适合数值循环、NumPy 数组和类型较稳定的代码，不适合任意 Python 对象、复杂动态行为或大量 pandas 操作。

### 调用操作系统

Python 可以通过 `subprocess` 调用外部命令：

```python
import subprocess

result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
)

print(result.stdout or result.stderr)
```

这在自动化实验、批量运行模型、调用命令行工具和构建数据管道时很有用。

### 数据库与文件处理

Python 可以读写多种数据格式：

```python
from io import StringIO

import pandas as pd

csv_text = """name,value
a,1.5
b,2.0
c,3.25
"""

df = pd.read_csv(StringIO(csv_text))
df.to_parquet("data.parquet")

print(df)
```

程序输出为：

```text
  name  value
0    a   1.50
1    b   2.00
2    c   3.25
```

pandas 对 CSV、Excel、SQL、Parquet、JSON 等格式都有良好支持。对于统计建模而言，数据清洗和格式转换往往占据大量时间，因此掌握 pandas 是 Python 建模工作流的重要部分。

### 与 R、Julia 和 C/C++ 协作

Python 可以通过不同工具与其他语言协作。与 R 交互时常见工具是 `rpy2`，与 Julia 协作时可以使用 `PyJulia`，也可以通过文件或 API 交换数据。与 C 交互时常用 `ctypes`、`cffi` 或 Python C API，与 C++ 交互时常用 `pybind11`。当需要高性能数组计算或编译加速时，可以考虑 Cython、Numba、JAX 和 PyTorch。调用命令行工具时可以使用 `subprocess`，连接网络服务时可以使用 `requests`、FastAPI 或 Flask。

Python 的优势不是在每个层面都替代其他语言，而是把不同系统连接起来。对于统计数学建模专家而言，这意味着可以用 Python 快速表达模型、调用成熟算法、组织实验流程、生成图形报告，并在需要性能时把瓶颈交给专门工具处理。

------

## 本章小结

本章介绍了 Python 在统计数学建模中的基本地位。Python 的核心优势是开发速度、可读性、交互式探索和生态系统；其性能策略通常不是依赖纯 Python 循环，而是通过 NumPy、SciPy、pandas、scikit-learn、Matplotlib、Numba 和其他底层库完成高效计算。

本章重点可以概括为：Python 是动态强类型语言，支持可选类型提示；它使用缩进表示代码块，索引从 `0` 开始；列表推导式、生成器、字典和函数是一线建模工具；Jupyter Notebook 非常适合教学、实验和可复现分析；虚拟环境和包管理是 Python 项目的基础；NumPy 数组是 Python 科学计算的核心数据结构；蒙特 Carlo 模拟依赖可复现的随机数生成；Matplotlib 和相关库支撑统计可视化；Python 的生态集成能力使它成为建模、数据分析和机器学习中的主流工具。

接下来的章节将以 Python 代码为主线，逐步介绍概率、统计推断、机器学习、数据科学和人工智能中的核心思想。
