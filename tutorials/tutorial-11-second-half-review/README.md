# PHYB57 Tutorial 11 · 后半学期总复习 / Second-Half Review

分类：**Tutorial（习题课）**。PHYB57 的最后一节习题课，把 C16–C23 的七个数值主题串成一次总复习。

- [中文讲解页](./index.html)
- [English walkthrough](./en.html)
- [可编辑 Notebook](./tut-11.ipynb)
- [原版 Tutorial 11（Jupyter 导出 HTML）](./tut-11.html)

## 内容 / Contents

| # | 主题 Topic | 讲义 Lecture | 讲解要点 Highlights |
| --- | --- | --- | --- |
| 1 | 最小二乘回归 Least squares | C16 | 正规方程推导；三种解法一致；斜率标准误；对数变换 vs `curve_fit` 的加权差异 |
| 2 | 插值 Interpolation | C17 | 自然样条手算 2.78125；SciPy 默认 not-a-knot；Newton 差商表 |
| 3 | 求根 Root finding | C19 | 二分法 21 步的来历；Newton 二次收敛逐步核对；`fsolve` 失败仍返回数字 |
| 4 | 数值微分 Differentiation | C20 | 由误差首项预测每个输出；log–log 斜率；舍入误差与最优步长 |
| 5 | 数值积分 Integration | C21 | 左 = 右 = 梯形的原因；Euler–Maclaurin 预测误差；Richardson 外推 |
| 6 | 初值问题 IVPs | C22 | Euler = 左黎曼和、RK4 = Simpson；`arange` 越过终点；刚性 |
| 7 | 边值问题 BVPs | C23 | 打靶残差是线性函数；FDM 对二次解精确；虚拟点；非线性 BVP 的两个解 |

每页末尾附考前速查表、7 道带答案的自测题，以及「深度讲解与学习指导」（基础 / 进阶 / 综合三道例题）。

Each page ends with an exam cheat sheet, seven self-test questions with answers, and a deep dive with three worked examples.

## 文件说明 / Files

- `tut-11.html`：课程导出原件，按用户提供的原样保存，未改动。
- `tut-11.ipynb`：由 `tut-11.html` 重建的 Notebook，代码与原件逐字一致；已在 Python 3.13、NumPy、SciPy 1.18、Matplotlib 下从头运行，所有打印输出与原件相同。
- `fig-1.png` – `fig-10.png`：从原件中提取的输出图。
- `bratu-two-branches.png`：讲解页补充的图，展示 $y'' = -e^y$ 的两个解。

讲解页中标注为「本页补充计算 / extra calculation」的数字（标准误、误差预测、舍入误差表、Bratu 两解等）均由 Python 独立复核。原版 Tutorial 的版权归课程作者所有。

[C23 · 边值问题](../../lectures/chapter-23-ode-boundary-value-problems/index.html) · [Tutorial 9 · 边值问题实验](../tutorial-9-ode-boundary-value-problems/index.html) · [Fall 2026 课程导览](../../course-info/fall-2026/index.html)
