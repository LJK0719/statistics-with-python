# Statistics with Julia：Python 描述版

本项目面向希望用 Python 学习概率论、统计推断、数据处理与可视化的读者。项目同时提供 Markdown 讲义、Jupyter Notebook、示例数据和 PDF 版本，适合自学、课堂演示、数学建模训练和统计计算复现实验。

从数学建模角度看，本项目把“统计概念 - 计算实现 - 图形诊断 - 结论解释”串成一条完整工作流：先用概率模型描述不确定性，再用数据框和图形理解样本，最后进入估计、抽样分布和置信区间等推断主题。

## 项目内容

```text
.
├── code/                 # Jupyter Notebook，可交互运行每章代码
├── data/                 # 课程示例数据集
├── doc/                  # Markdown 讲义与章节图片
│   └── image/            # 讲义引用的图像资源
├── pdf/                  # 各章 PDF 版本
└── .pydeps/              # 当前工作区已有的本地 Python 依赖缓存
```

根目录当前没有独立的 Python 包入口；本项目的主要使用方式是阅读 `doc/` 或 `pdf/`，并在 `code/` 中逐章运行 Notebook。

## 适合对象

- 学过微积分、线性代数和基础概率，想用 Python 建立统计计算能力的读者。
- 正在准备数学建模竞赛、数据分析项目或统计推断课程的学生。
- 希望用可复现实验讲清楚随机变量、分布、抽样、估计和置信区间的教学人员。

## 快速开始

建议使用 Python 3.10 及以上版本。本工作区当前检测到的解释器是 Python 3.13，Notebook 内核为 Python 3。

### 1. 进入项目目录

```powershell
cd "D:\workdata\ReadingBook\Statistics with Julia\python描述"
```

Windows 用户建议先切换到 UTF-8 终端，避免中文路径、中文文件名或中文输出乱码：

```powershell
[Console]::InputEncoding = [System.Text.UTF8Encoding]::new($false)
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
$OutputEncoding = [System.Text.UTF8Encoding]::new($false)
chcp 65001
```

### 2. 安装常用依赖

如果不使用现有 `.pydeps/`，可以在自己的虚拟环境中安装：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy pandas scipy matplotlib seaborn statsmodels numba requests jupyter ipykernel
```

本项目代码中主要涉及：

- 数值计算：`numpy`
- 数据处理：`pandas`
- 概率分布、积分与优化：`scipy`
- 统计模型与置信区间工具：`statsmodels`
- 可视化：`matplotlib`、`seaborn`
- 性能演示：`numba`
- Notebook 运行：`jupyter`、`ipykernel`

### 3. 启动 Notebook

```powershell
jupyter notebook
```

然后从浏览器打开 `code/` 目录中的 `.ipynb` 文件。Notebook 中的数据读取路径通常是 `../data/xxx.csv`，因此建议从项目根目录启动 Jupyter，并在 `code/` 下运行对应 Notebook。

## 章节导学

| 章节 | 讲义 | Notebook | 核心内容 | 建模能力 |
|---|---|---|---|---|
| 第 1 章 | `doc/第1章 Python入门.md` | `code/Python入门.ipynb` | Python 基础、函数、类型、NumPy、绘图、性能 | 建立可复现计算环境 |
| 第 2 章 | `doc/第2章 基础概率.md` | `code/基础概率.ipynb` | 随机实验、集合、独立性、条件概率、贝叶斯法则 | 用概率语言描述不确定性 |
| 第 3 章 | `doc/第3章 概率分布.md` | `code/概率分布.ipynb` | 随机变量、矩、分布函数、常见离散与连续分布、联合分布 | 为数据选择合理的概率模型 |
| 第 4 章 | `doc/第4章 数据处理与汇总.md` | `code/数据处理与汇总.ipynb` | DataFrame、描述统计、核密度、QQ 图、箱线图、时间序列与商业图表 | 从原始数据提取结构与异常信号 |
| 第 5 章 | `doc/第5章 统计推断概念.md` | `code/统计推断的基本概念.ipynb` | 随机样本、抽样分布、估计量、偏差、方差、置换思想 | 理解样本到总体的推断桥梁 |
| 第 6 章 | `doc/第6章 置信区间.md` | `code/置信区间.ipynb` | 单样本、两样本、方差、比例、仿真置信区间 | 给出带不确定性边界的结论 |
| 第 7 章 | 待添加 | 待添加 | 假设检验、显著性水平、p 值、单样本与两样本检验、检验功效 | 把统计问题转化为可检验的判断规则 |
| 第 8 章 | 待添加 | 待添加 | 线性回归、最小二乘、模型诊断、变量选择、回归拓展 | 建立可解释的变量关系模型 |
| 第 9 章 | 待添加 | 待添加 | 机器学习基本流程、训练/测试划分、分类与回归、模型评估 | 从统计推断过渡到预测建模 |

PDF 版本位于 `pdf/`，适合离线阅读和课堂投屏。目前仅第 1-6 章已有 PDF，第 7-9 章尚未添加对应材料。

## 数据集说明

| 文件 | 行数 | 字段或结构 | 主要用途 |
|---|---:|---|---|
| `data/purchaseData.csv` | 200 | `Name, Date, Grade, Price` | 数据框操作、缺失值处理、分类变量与比例推断 |
| `data/temperatures.csv` | 777 | `Year, Month, Day, Brisbane, GoldCoast` | 时间序列、分布观察、平滑与可视化 |
| `data/companyData.csv` | 15 | `Dividend, StockPrice, Type, MarketCap, Year` | 饼图、条形图、堆积图等商业摘要图 |
| `data/machine1.csv` | 19 | 单列数值 | 单样本均值、方差、机器加工直径样本 |
| `data/machine2.csv` | 17 | 单列数值 | 两样本均值差、方差比较 |
| `data/machine3.csv` | 17 | 单列数值 | 多组箱线图与机器差异比较 |
| `data/fertilizer.csv` | 10 | `Control, FertilizerX` | 处理组/对照组、置换检验思想 |
| `data/3featureData.csv` | 6 | 三列无表头数值 | 多变量特征数据与可视化示例 |

数据集体量较小，目的是教学演示。正式建模时应补充数据来源、采样机制、变量单位、缺失机制和异常值处理原则。

## 推荐学习路径

1. 先读 `pdf/` 或 `doc/` 中的章节文字，把定义、符号和公式理解清楚。
2. 再运行 `code/` 中对应 Notebook，逐格观察输出、图形和随机模拟结果。
3. 对所有含随机数的实验，修改样本量、分布参数和随机种子，比较结论是否稳定。
4. 在第 4 章以后，每次画图都写一句统计解释：图形说明了集中趋势、离散程度、偏态、离群点还是组间差异。
5. 学完第 6 章后，回到 `machine*.csv`、`fertilizer.csv` 和 `purchaseData.csv`，完整写出“问题 - 假设 - 方法 - 结果 - 不确定性 - 结论”的建模报告。
6. 第 7-9 章补齐后，再把同一批数据扩展到假设检验、线性回归和机器学习初步，形成从推断到预测的完整建模链条。

## 作为数学建模材料的使用方式

一个规范的统计建模流程可以按以下顺序组织：

1. 明确问题：目标变量是什么，解释变量是什么，需要估计、比较还是预测。
2. 建立概率假设：变量是否独立，分布是否合理，样本是否可视为随机样本。
3. 探索数据：使用描述统计、直方图、核密度图、箱线图、QQ 图检查结构。
4. 选择推断方法：均值、方差、比例、两样本差异或重采样方法。
5. 给出不确定性：报告置信区间，而不仅是点估计。
6. 解释局限：说明样本量、缺失值、异常值、模型假设和外推范围。

建议教师在课堂中不要只演示代码输出，而要追问每个统计量背后的建模含义：它估计的总体对象是什么、依赖哪些假设、对异常值是否敏感、能否支持最终结论。

## 文件使用建议

- `doc/`：适合版本管理和快速检索。章节图片使用相对路径引用 `doc/image/`。
- `code/`：适合交互实验。运行前确认当前工作目录与数据路径匹配。
- `pdf/`：适合阅读、打印和分享。
- `data/`：保持原始示例数据稳定。若要做扩展实验，建议复制新文件，不直接覆盖原数据。
- `.pydeps/`：本地依赖缓存，不建议手动修改；跨机器复现时优先使用虚拟环境重新安装依赖。

## 常见问题

### 中文路径或中文文件名乱码

在 PowerShell 中执行 UTF-8 初始化命令，或者使用 Windows Terminal、VS Code Terminal 等支持 UTF-8 的终端。读取 Markdown 时优先按 UTF-8 编码打开。

### Notebook 找不到 CSV 文件

确认 Notebook 是从项目结构中运行的。多数代码使用 `../data/...`，因此 Notebook 所在目录应是 `code/`，数据目录应与 `code/` 同级。

### 缺少 `statsmodels` 或 `seaborn`

第 4 章和第 6 章会用到这些库。执行：

```powershell
python -m pip install seaborn statsmodels
```

### 图中中文显示异常

matplotlib 默认字体可能不含中文。可以在 Notebook 中指定系统已有中文字体，例如：

```python
import matplotlib.pyplot as plt

plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "Arial Unicode MS"]
plt.rcParams["axes.unicode_minus"] = False
```

### 随机模拟结果与讲义不同

随机模拟天然会波动。需要精确复现实验时，先设置随机种子，例如：

```python
import numpy as np
import random

np.random.seed(0)
random.seed(0)
```

## 维护与扩展规范

- 新增章节时，同时维护 `doc/`、`code/` 和 `pdf/` 三类材料。
- 新增数据时，记录字段含义、单位、样本量、缺失值规则和对应章节。
- Notebook 中尽量把“公式解释、代码实现、图形解读”放在相邻位置。
- 所有路径优先使用相对路径，便于移动整个项目目录。
- 中文文档统一使用 UTF-8 编码。
- 对随机实验保留随机种子或说明随机性，便于教学复现。

## 当前状态

- 已整理 6 章 Markdown 讲义。
- 已提供 6 个 Jupyter Notebook。
- 已提供 8 个 CSV 示例数据集。
- 已生成 6 章 PDF。
- 第 7 章“假设检验”、第 8 章“线性回归及其拓展”、第 9 章“机器学习初步”尚未添加。
- 当前项目更像教学与复现实验仓库，而不是可安装 Python 包。

