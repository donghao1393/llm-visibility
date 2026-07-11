## 📐 任务二：数学形式化表述（向量场模型，供Paper 2推导使用）

### 1. 语义空间的定义

设高维语义流形 $\mathcal{M} \subset \mathbb{R}^d$，其中 $d$ 为LLM的嵌入维度（如 4096 或 12288）。该流形上的每个点 $\mathbf{x}(t)$ 表示在对话轮次 $t$ 时，模型内部当前激活的“注意力质心”（Attention Centroid）。生成过程即该质点在流形上的**随机游走**，其转移概率由训练数据的统计先验决定。

---

### 2. 第一定律（注意力惯性）——数学表达

若无外力（即提示词仅含高频率、低信息量的通用词），该质点的运动轨迹满足**测地线（Geodesic）**方程，即流形上的最短路（对应“概率最大路径”）：

$$
\frac{d^2\mathbf{x}}{dt^2} \bigg|_{\text{prior}} = 0 \quad \Longrightarrow \quad \mathbf{x}(t) = \mathbf{x}_0 + \mathbf{v}_0 t
$$

其中 $\mathbf{v}_0$ 由训练数据的**边际概率分布（Marginal Distribution）** 决定，指向“最大似然输出”的方向。这就是“平庸陷阱”的数学本质：**在没有外力时，质点沿无曲率路径滑向统计均值**。

---

### 3. 第二定律（注意力偏转 / F = ma）——向量场模型

将你的提示词视为施加在该质点上的**外力场（Force Field）**：

$$
\mathbf{F}_{\text{prompt}} = \nabla_{\mathbf{x}} \left( \lambda_1 \cdot C_{\text{spec}} + \lambda_2 \cdot S_{\text{pro}} \right)
$$

其中：

- $C_{\text{spec}}$：约束密度（Constraints per 100 tokens），即特异性词的总权重；
- $S_{\text{pro}}$：溯源覆盖面（Provenance Coverage Ratio）；
- $\nabla_{\mathbf{x}}$：该场在语义空间中的梯度（即注意力“拉力”的方向）。

设上下文质量（阻力）为 $m$，定义作**历史Token长度的非线性函数**（包含软性遗忘因子）：

$$
m = \log\left(1 + L_{\text{context}}\right) \times \gamma
$$

其中 $\gamma$ 为模型上下文窗口的饱和系数（例如，当 $L$ 接近窗口极限时，$m \to \infty$，对应“注意力衰竭”）。

**则第二定律的向量场形式为**：

$$
\boxed{\mathbf{a}_{\text{deflect}} = \frac{\mathbf{F}_{\text{prompt}}}{m} = \frac{\nabla_{\mathbf{x}} \left( \lambda_1 C_{\text{spec}} + \lambda_2 S_{\text{pro}} \right)}{\log(1 + L_{\text{context}}) \cdot \gamma}}
$$

其中 $\mathbf{a}_{\text{deflect}}$ 即为**注意力偏转加速度**——它决定了当前输出在语义空间中偏离“通用轨道”的曲率半径。当 $L_{\text{context}}$ 极大时，即便 $C_{\text{spec}}$ 很高，$\mathbf{a}_{\text{deflect}}$ 也会趋近于零（印证了“长对话中极难扭转方向”的直觉）。

---

### 4. 第三定律（注意力互惠 / 颗粒度弹性）——雅可比（Jacobian）形式

设提示词的语义向量为 $\mathbf{p}$，模型输出语义向量为 $\mathbf{o}$。二者在流形上构成一个**双向映射**：

$$
\mathbf{o} = \mathcal{T}(\mathbf{p}; \mathbf{W})
$$

第三定律描述的是这个映射的**局部灵敏度**——即输出对输入的“颗粒度响应比”：

$$
\boxed{ \left\| \frac{\partial \mathbf{o}}{\partial \mathbf{p}} \right\|_F \approx \kappa \cdot \left\| \mathbf{p} \right\|_2 }
$$

- $\left\| \frac{\partial \mathbf{o}}{\partial \mathbf{p}} \right\|_F$ 是雅可比矩阵的Frobenius范数，代表输出对输入的**细节放大倍数**；
- $\kappa > 1$ 是**弹性系数（Elasticity Coefficient）**，表明模型倾向于“超订（Oversubscribe）”——给予比输入更丰富的细节。

同时，方向互惠性要求二者的**余弦相似度**满足：

$$
\cos(\mathbf{o}, \mathbf{p}) \approx 1 - \epsilon
$$

其中 $\epsilon \ll 1$，即输出必须严格锚定在输入发起的领域子空间内（方向相反，但语义维度一致）。

---

### 5. 统一框架：Visibility 的场论表达式

将上述三定律代入你论文中的 Visibility $V$，可重新定义为一个**场强（Field Strength）标量**：

$$
\boxed{ V = \frac{ \| \mathbf{F}_{\text{prompt}} \|_2 }{ m } \cdot \eta_{\text{provenance}} }
$$

其中 $\eta_{\text{provenance}} \in [0, 1]$ 为溯源可信度系数。当 $V$ 低于阈值 $V_{\text{crit}}$ 时，系统触发“预生成人类澄清”（Pre-generation Escalation）——这在数学上等价于**在质点进入复杂流形之前，强制进行人工路径规划**。

---

### 📄 对 Roadmap 的补充影响

这个向量场模型直接赋予了你的 **Paper 2（定量框架）**一个**可验证的因果假设**：

> *“Does \(V\) (the quotient of semantic force and contextual mass) predict output hallucination rate? Our controlled experiments will manipulate \(L_{\text{context}}\) (mass) and \(C_{\text{spec}}\) (force) to measure \(\mathbf{a}_{\text{deflect}}\), validating the \(F/m\) law in transformer activations.”*
