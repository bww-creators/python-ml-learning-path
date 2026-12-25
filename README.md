# Python → 机器学习 → AI制药：一条线走到底的学习路线

> 每个阶段只选一个项目，学完再进下一站，不贪多、不横向比较。
> 面向：药学背景、Python 零基础、目标 AI 制药（AIDD）方向、边工作边学习（每天 1~1.5 小时）。

## 学习链条总览

```
① Python 语法基础          jackfrued/Python-100-Days        （约 3~4 周）
        ↓
② 数据处理三件套            jakevdp/PythonDataScienceHandbook （约 3~4 周）
   NumPy / Pandas / 可视化
        ↓
③ 经典机器学习入门          microsoft/ML-For-Beginners       （约 4~6 周）
   scikit-learn
        ↓
④ 深度学习                 d2l-ai/d2l-zh《动手学深度学习》    （约 6~8 周）
   PyTorch
        ↓
⑤ AI 制药应用（长期方向）    deepchem/deepchem                （4 周起步，长期）
   分子特征化 / 图神经网络 / MoleculeNet
```

全程约 5~6 个月（每天 1 小时左右的节奏）。进度慢没关系，**顺序不要乱，每站达到“过关标准”再走**。

---

## ① Python 语法基础 — [jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days)

- **是什么**：中文《Python - 100天从新手到大师》，188k+ star，中文圈最经典的零基础入门。
- **只学这些**：`Day01~Day15`（核心语法：变量、分支、循环、函数、字符串、列表/字典、类、文件、异常）。Day16 以后的算法、前端、爬虫等分支**先全部跳过**，不要陷进去。
- **怎么学**：每天 1 个 Day，所有示例亲手敲一遍并改动参数观察结果，不要只读。
- **过关标准**：不看教程，独立写出一个 200 行左右的小程序。建议题目：实验室试剂台账（用字典+文件读写实现增删查改和简单统计）。

## ② 数据处理三件套 — [jakevdp/PythonDataScienceHandbook](https://github.com/jakevdp/PythonDataScienceHandbook)

- **是什么**：《Python Data Science Handbook》全书 Jupyter Notebook，50k+ star，NumPy/Pandas/Matplotlib 事实标准教材。英文，但以代码为主，配合翻译很容易读。
- **在线阅读**：<https://jakevdp.github.io/PythonDataScienceHandbook/>（免费，可直接在浏览器里跑 Colab）。
- **只学这些**：第 2 章 NumPy、第 3 章 Pandas、第 4 章 Matplotlib/Seaborn。第 5 章机器学习留给下一站。
- **贯穿练习（重要）**：从第 3 章开始，统一用 DeepChem 自带的 **Delaney 分子溶解度数据集**做练习：
  <https://raw.githubusercontent.com/deepchem/deepchem/master/datasets/delaney-processed.csv>
  这份数据会在第 ③⑤ 站反复用到——同一份数据，从“会清洗”到“会建模”到“会用图神经网络”，你能直观看到每个阶段能力的增长。
- **过关标准**：对 Delaney 数据独立完成：读入 → 缺失值/异常值检查 → 按官能团分组统计溶解度 → 画出分布图和相关性散点图，并写出 3 条观察结论。

## ③ 经典机器学习入门 — [microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners)

- **是什么**：微软官方初学者课程，93k+ star，12 周 26 课 52 个测验，全程 scikit-learn，不碰深度学习，数学门槛低。
- **中文版**：仓库内 [`translations/zh-CN`](https://github.com/microsoft/ML-For-Beginners/tree/main/translations/zh-CN) 目录有简体中文翻译。
- **只学这些**：回归、分类、聚类三个核心模块 + 每课后的 quiz 和 assignment；NLP/时序/强化学习等选修模块先跳过。
- **过关标准**：
  1. 完成课程里至少 2 个端到端小项目（如南瓜价格回归、菜系分类）；
  2. 用第②站的 Delaney 数据，自己训练一个溶解度预测基线模型（线性回归或随机森林），报告 RMSE 和 R²——这是你的第一个“药学+ML”模型，第⑤站要和它对比。

## ④ 深度学习 — [d2l-ai/d2l-zh](https://github.com/d2l-ai/d2l-zh)

- **是什么**：《动手学深度学习》中文版，83k+ star，被 500 多所大学用于教学，理论+可运行代码+讨论区一体。
- **用哪个版本**：直接读在线 **PyTorch 版** <https://zh.d2l.ai>（GitHub 仓库 master 分支是早期版本，以在线版为准；仓库主要用于提问讨论和下载 notebook）。
- **只学这些**：预备知识 → 线性神经网络 → 多层感知机 → 卷积神经网络（重点章节）→ 计算性能/优化基础。RNN、注意力机制、Transformer 等备考时间紧可先标记跳过，复试前再补。
- **过关标准**：不看书写出 PyTorch 训练多层感知机分类 Fashion-MNIST 的完整代码（数据加载→训练循环→验证），并能口头讲清：前向传播、反向传播、过拟合与正则化。

## ⑤ AI 制药应用 — [deepchem/deepchem](https://github.com/deepchem/deepchem)

- **是什么**：AI 药物发现领域最主流的开源库（7k+ star），覆盖分子特征化、MoleculeNet 基准、图神经网络，正是 AIDD 科研的常用工具。
- **入口**：官方教程 <https://deepchem.readthedocs.io/en/latest/getting_started.html> 与 Tutorials 列表（Colab 可直接运行）。
- **只学这些（起步）**：
  1. "Modeling Solubility" 类入门教程——还是那份 Delaney 数据，先复现；
  2. 分子特征化（SMILES → ECFP 指纹）；
  3. MoleculeNet + GraphConv 图卷积教程，在相同数据上跑通并与第③站自己的 sklearn 基线对比。
- **过关标准**：写一份 2~3 页小报告：同一溶解度任务上，传统描述符+随机森林 vs 图神经网络的效果、原理差异与适用场景。**这份报告可以直接作为考研复试/联系导师时的项目谈资。**
- 之后顺着 DeepChem 教程进入分子生成、蛋白-配体等方向，衔接目标院校课题组的研究内容。

---

## 环境准备（第①站第一天就装好）

**零基础默认方案：Anaconda Distribution（完整版）**——带图形界面，前三站所需包全部预装：

1. 到 <https://www.anaconda.com/download> 下载 Windows 安装包，默认选项装完（约十几分钟，占几个 GB 磁盘）。
2. 开始菜单打开 **Anaconda Navigator** → 在 Jupyter Notebook 卡片上点 **Launch**，浏览器打开后新建 notebook 即可写代码，全程不需要命令行。
3. numpy、pandas、matplotlib、scikit-learn、Jupyter 均已预装，**①②③站直接用自带的 base 环境**，不要第一天就折腾建环境。
4. 第④站再装 PyTorch（Navigator 里新建环境或按官网指引），第⑤站再装 DeepChem——**不要第一天就装全家桶**，避免环境报错劝退。
5. 没有 GPU 也完全够用：前四站 CPU 都能跑，DeepChem 入门教程提供 Colab 免费 GPU。

> 备选：如果你以后命令行熟练了、想要极简，可改用 [Miniconda](https://docs.conda.io/en/latest/miniconda.html)：
> ```bash
> conda create -n ml python=3.11 -y
> conda activate ml
> pip install jupyter numpy pandas matplotlib scikit-learn
> ```

## 进度打卡

- [ ] ① Day01~15 学完，独立写出试剂台账小程序
- [ ] ② 第 2~4 章学完，Delaney 数据完成清洗+统计+可视化
- [ ] ③ 回归/分类/聚类模块 + 2 个课程项目 + Delaney 基线模型（记录 RMSE/R²：＿＿＿）
- [ ] ④ 预备知识~CNN 学完，手写 MLP 训练 Fashion-MNIST
- [ ] ⑤ 复现溶解度教程 + GraphConv 对比实验 + 2~3 页小报告

## 三条纪律

1. **同一时间只推进一个阶段**，其他仓库不看不 star 不焦虑。
2. 卡住超过 30 分钟就去仓库 Issues/Discussions 搜或提问，别硬耗。
3. 每站结束把代码和笔记 commit 到本仓库（按 `stage1/` `stage2/` 建目录），它同时也是你考研复试的作品集。
