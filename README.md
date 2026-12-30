![QuCrest · 韶峰量算](./qucrest.png)

## 量子科学计算平台

[QuCrest-Lab](https://github.com/QuCrest-Lab) 于 **2026 年 12 月 28 日** 创立本项目，并将平台命名为 **QuCrest（韶峰量算）**。

我们基于 **Qiskit** 研发这一量子科学计算平台，旨在帮助科研人员用量子计算求解科学与工程中的数值问题。

| 现有模块 | 领域 | 主要用途 |
| --- | --- | --- |
| `core` | 量子计算基础工具 | 构建量子线路、制备量子态和执行量子变换 |
| `linalg` | 线性代数 | 求解线性方程组 |
| `ode` | 常微分方程 | 求解齐次和非齐次常系数线性系统 |
| `pde` | 偏微分方程 | 计算泊松方程、热方程等的数值解 |

### 团队成员与合作者的代表性工作

#### `ode` · 常微分方程

- 常系数线性常微分方程的薛定谔化方法（Schrödingerization）

#### `linalg` · 线性方程组

- 薛定谔化方法（Schrödingerization）
- 线性组合薛定谔化方法（LC-Schrödingerization）

这两种算法都将常微分方程的薛定谔化方法推广到一般线性方程组。

#### `pde` · 偏微分方程

- 物理边界条件下热方程的薛定谔化量子线路
- 泊松方程有限差分离散的薛定谔化量子预处理方法
- 反应扩散方程 Q₁ 有限元离散的结构感知量子 BPX 预处理方法

## Quantum Scientific Computing Platform

[QuCrest-Lab](https://github.com/QuCrest-Lab) founded this project on **28 December 2026** and coined the name **QuCrest (韶峰量算)** for the platform.

We are building QuCrest on **Qiskit** to help researchers use quantum computing to solve numerical problems in science and engineering.

| Current module | Field | Purpose |
| --- | --- | --- |
| `core` | Quantum computing fundamentals | Build quantum circuits, prepare quantum states, and apply quantum transforms |
| `linalg` | Linear algebra | Solve systems of linear equations |
| `ode` | Ordinary differential equations | Solve constant-coefficient linear ODEs with or without a forcing term |
| `pde` | Partial differential equations | Solve the Poisson and heat equations numerically |

### Selected work by our team and collaborators

#### `ode` · Ordinary differential equations

- Schrödingerization for linear ODEs with constant coefficients

#### `linalg` · Systems of linear equations

- Schrödingerization
- Linear combination of Schrödingerization (LC-Schrödingerization)

Both algorithms extend Schrödingerization from linear ODEs to general systems of linear equations.

#### `pde` · Partial differential equations

- Quantum circuits for the heat equation with physical boundary conditions via Schrödingerization
- Quantum preconditioning via Schrödingerization for finite difference discretizations of the Poisson equation
- Structure-aware quantum BPX preconditioning for Q₁ finite element discretizations of reaction–diffusion problems
