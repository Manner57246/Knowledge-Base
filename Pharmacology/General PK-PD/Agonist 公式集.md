---
学科: Pharmacology
类型: Formula
主分类: General PK-PD
亚分类: Receptor Pharmacodynamics
tags:
  - formula
  - quantitative
---
Agonist与Receptor的反应：

$$[AR]\rightleftharpoons[A]+[R]$$
	其中 [AR] 是与激动剂结合的受体

Equilibrium Constant K 就可以写成：

$$K_{D}=\frac{\left[A\right]\left[R\right]}{\left[AR\right]}$$
	D 代表 Dissociation

---
### 公式1: Agonist的受体占领率 - Hill–Langmuir equation（希尔-朗缪尔方程）

$$\frac{[AR]}{[R]_{T}}=\frac{[A]}{k_{D}+[A]}$$

**推导过程：**
总受体浓度 $[R]_T$ 等于游离受体 $[R]$ 与激动剂-受体复合物 $[AR]$ 之和：

$$[R]_T = [R] + [AR]$$

由平衡解离常数定义 $K_D = \frac{[A][R]}{[AR]}$ 可得 $[R] = \frac{K_D \cdot [AR]}{[A]}$，代入上式：

$$[R]_T = \frac{K_D \cdot [AR]}{[A]} + [AR]$$

提取公因式 $[AR]$ 并通分：

$$[R]_T = \frac{[AR] \cdot (K_D + [A])}{[A]}$$

两边同除以 $[R]_T$ 并整理，得到激动剂的 **fractional occupancy（受体占领率, $p_{AR}$）**：

$$\frac{[AR]}{[R]_T} = \frac{[A]}{K_D + [A]}$$

---

### 公式2: Gaddum equation（加德姆方程）推导

引入 **competitive antagonist（竞争性拮抗剂, $B$）** 与受体可逆结合（此时将激动剂的解离常数记为 $K_A$ 以与 $K_B$ 区分）：

$$[B] + [R] \rightleftharpoons [BR]$$

拮抗剂的 **equilibrium dissociation constant（平衡解离常数, $K_B$）** 为：

$$K_B = \frac{[B][R]}{[BR]}$$

此时总受体被分为三部分（$[AR]$、$[BR]$ 和游离 $[R]$），激动剂的 **fractional occupancy（受体占领率, $p_{AR}$）** 为：

$$p_{AR} = \frac{[AR]}{[AR] + [BR] + [R]}$$

分别写出 $[AR]$ 和 $[BR]$ 的平衡表达式：

$$[AR] = \frac{[A][R]}{K_A}$$

$$[BR] = \frac{[B][R]}{K_B}$$

将 $[AR]$ 和 $[BR]$ 代入 $p_{AR}$ 表达式：

$$p_{AR} = \frac{\frac{[A][R]}{K_A}}{\frac{[A][R]}{K_A} + \frac{[B][R]}{K_B} + [R]}$$

分子分母同时约去 $[R]$：

$$p_{AR} = \frac{\frac{[A]}{K_A}}{\frac{[A]}{K_A} + \frac{[B]}{K_B} + 1}$$

写成乘积形式：

$$p_{AR} = \frac{[A]}{K_A} \cdot \frac{1}{\frac{[A]}{K_A} + \frac{[B]}{K_B} + 1}$$

分子分母同乘以 $K_A$，得到 **Gaddum equation（加德姆方程）**：

$$p_{AR} = \frac{[A]}{[A] + K_A \left(1 + \frac{[B]}{K_B}\right)}$$

---

### 公式3: $E / E_{\max}$ 推导：Fractional Response（相对生物效应方程）

根据经典的 **Clark's occupancy theory（克拉克受体占领学说）**，生物效应 $E$ 与激动剂-受体复合物浓度 $[AR]$ 成正比；当所有受体均被占领（$[AR] = [R]_T$）时达到 **maximal response（最大效应, $E_{\max}$）**：

$$\frac{E}{E_{\max}} = \frac{[AR]}{[R]_T} = p_{AR}$$

在**无拮抗剂**条件下，代入 Hill–Langmuir equation（其中 $K_A = K_D$）：

$$\frac{E}{E_{\max}} = \frac{[A]}{K_A + [A]}$$

在**存在竞争性拮抗剂 $[B]$** 条件下，代入 Gaddum equation：

$$\frac{E}{E_{\max}} = \frac{[A]}{[A] + K_A \left(1 + \frac{[B]}{K_B}\right)}$$

> **药理学补充（一级荣誉考点）**：在真实组织中，由于存在 **spare receptors（储备受体）** 和 **signal amplification（信号放大）**，实验测得的半数有效浓度 **$EC_{50}$（半数有效浓度）** 通常小于解离常数 $K_A$（$EC_{50} < K_A$）。因此经验量效曲线常写作：
> $$\frac{E}{E_{\max}} = \frac{[A]}{EC_{50} + [A]}$$

---

### 公式4: Schild Equation（希尔德方程）推导

#### 1. 核心前提：Null Method（零点法 / 等效反应原则）

要获得**完全相同的相对效应（$\frac{E}{E_{\max}}$）**，加入拮抗剂前后的 **fractional occupancy（受体占领率, $p_{AR}$）** 必须相等。设无拮抗剂时产生某效应所需的激动剂浓度为 $[A]$，加入浓度为 $[B]$ 的拮抗剂后产生**相同效应**所需的激动剂浓度为 $[A']$：

$$p_{AR}(\text{无拮抗剂}) = p_{AR}(\text{有拮抗剂 } B)$$

#### 2. 代数推导过程

将两种情况下的受体占领率公式设为相等：

$$\frac{[A]}{[A] + K_A} = \frac{[A']}{[A'] + K_A \left(1 + \frac{[B]}{K_B}\right)}$$

等式两边同时取倒数：

$$\frac{[A] + K_A}{[A]} = \frac{[A'] + K_A \left(1 + \frac{[B]}{K_B}\right)}{[A']}$$

拆分分子并化简：

$$1 + \frac{K_A}{[A]} = 1 + \frac{K_A \left(1 + \frac{[B]}{K_B}\right)}{[A']}$$

两边同时减去 $1$：

$$\frac{K_A}{[A]} = \frac{K_A \left(1 + \frac{[B]}{K_B}\right)}{[A']}$$

两边同时除以 $K_A$（注意：**$K_A$ 在此步被完全约去**）：

$$\frac{1}{[A]} = \frac{1 + \frac{[B]}{K_B}}{[A']}$$

两边同乘以 $[A']$，得到 **dose ratio（剂量比, $r$ 或 $DR$）** 的表达式（定义 $r = \frac{[A']}{[A]}$）：

$$\frac{[A']}{[A]} = 1 + \frac{[B]}{K_B}$$

将 $\frac{[A']}{[A]}$ 替换为 $r$：

$$r = 1 + \frac{[B]}{K_B}$$

两边同时减去 $1$：

$$r - 1 = \frac{[B]}{K_B}$$

两边同时取以 10 为底的对数（$\log_{10}$），即得 **Schild equation（希尔德方程）**：

$$\log_{10}(r - 1) = \log_{10}[B] - \log_{10} K_B$$

根据 **$pA_2$（$pA_2$ 值）** 的定义 $pA_2 = -\log_{10} K_B$（即让激动剂浓度翻倍 $r = 2$ 时所需拮抗剂浓度的负对数），上式也可写作：

$$\log_{10}(r - 1) = \log_{10}[B] + pA_2$$

#### 推导中的两个关键药理学意义
- **摆脱储备受体干扰**：在推导第 5 步中，激动剂的亲和力参数 $K_A$ 被完全消去。这意味着即使组织存在 **spare receptors（储备受体）** 或非线性信号放大，只要通过量效曲线平行右移测出 **dose ratio（剂量比, $r$）**，就能无偏地测出拮抗剂的真实解离常数 $K_B$。
- **Schild plot（希尔德作图）斜率检验**：以 $\log_{10}(r - 1)$ 为纵坐标、$\log_{10}[B]$ 为横坐标作图时，理想的可逆竞争性拮抗剂会得到一条斜率 **slope = 1（斜率为 1）** 的直线，其在横轴上的截距（当 $\log_{10}(r - 1) = 0$，即 $r = 2$ 时）直接等于 $\log_{10} K_B$（即 $-pA_2$）。