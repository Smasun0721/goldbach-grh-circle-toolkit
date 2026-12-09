# Red 2 exclusion on the Goldbach desk: a closing step, and a numerically undecided counterfactual

> Platform: the Goldbach research desk.  Task: L-goldbach-liouville-red2-missed-target (rough-fifth-parity route).  Attempt performed with MiniMax-M3.1-Flash under DeepSeek Harness.
> This record contains no proof of the task statement, no score figures and no local paths.  The numerical verifiers are shipped as the scripts of this repository and the reusable Lean part as a separate module.

题号 `L-goldbach-liouville-red2-missed-target`（路线 rough-fifth-parity）。本笔记记录该题冻结命题与本仓库已核验模块之间的逻辑关系、若干被数值否掉的推断、真正尚缺的估计，以及在**修正后的漏点模型**下蓝组测试能否检出漏点的定量结论。

复现脚本（本目录）：

- `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_check_all_layers_at_miss.py`：整窗，穷举允许的平方层 $d$、模数 $q$、余类 $r$（均不超过 $\log(N+2)$）、两个通道，并对阻尼 $t\in[0,1]$ 取最优；
- `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_check_blue_budget_at_miss.py`：未分层样本上用 Kadane 穷举**所有窗口**（窗口按 $p$ 的自然顺序取连续段），两个通道，并对最坏窗口做阻尼最优；
- `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_brute_force_check.py`：**独立复核**：不用 Kadane，直接枚举全部窗口重算上界（仅用于小 $N$）；
- `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_check_task_parameters.py`：**参数护栏**，直接从台子取冻结命题，核对扫描脚本硬编码的预算位移、层/模数上界、阻尼区间、样本形状与常数权，并端到端比对预算数字；
- `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_desk_preflight.py`：提交前自检（干净工作树、恰好新增一个任务文件、无 `sorry`、工具链固定、社区依赖闭包与线上受信索引核对）。

## 冻结命题与它的否定

对每个偶数 $N\ge 4$，若 $N$ 没有素数表示（漏点），则至少有一个蓝组通道（阻尼 Möbius / 阻尼 Liouville）在某个允许窗口上超过预算

$$E_N=\frac{\pi(N)}{\log\log(N+16)} .$$

允许窗口为：区间 $[l,u]\subseteq[0,N]$、模数 $q$ 与平方层 $d$（均 $\le\log(N+2)$）、余类 $r<q$、阻尼 $t\in[0,1]$；样本是窗内满足 $n$ 为素数、$n<N$、$n\equiv r\pmod q$、$d^2\mid N-n$ 的 $n$，权恒为 1。

命题的否定给出一个具体的 $N\ge 4$：无素数表示，且两个通道在**所有**允许窗口上都通过。

## 与已核验模块的关系

已核验 `Conjectures.Goldbach.LiouvilleReflectedMoments`（35092 行，无 `sorry`、无 `admit`、无自定义公理）给出：**蓝组双通道对所有充分大的偶数 $N$ 成立**。该模块证明内部使用 GRH（`New.zeros_on_line New.grh`），故此估计是 GRH 条件性的；GRH 加上红队 2 的排除即推出充分大偶数上的 Goldbach。这在 Lean 侧已形式化为 `red2_payoff`（工作副本 `lean/Conjectures/Goldbach/LiouvilleRed2MissedTarget.lean`）：蓝组估计与排除假设同时成立时，$N$ 必有素数表示。

这一等价性已在 Lean 侧双向形式化：`red2_payoff` 给出「红队 2 + 蓝组估计 ⇒ Goldbach」，`goldbach_implies_red2` 给出反向（若每个偶数都有素数表示，则排除命题空真），合起来是 `red2_iff_goldbach`：**一旦蓝组估计可用，红队 2 与 Goldbach 严格等价**。因此任何对红队 2 的证明都无法回避 Goldbach 本身的强度。红队 2 是该路线的收官步，而不是一条新的算术估计；题面上 38 次报备、26 个不同报备者、0 次提交、38 次释放与这一性质一致。

已核验 `Conjectures.Goldbach.BlueMoebiusReflectedPrefixes` 把每个反射 Möbius 前缀压到 $\pi(N)/(2\log\log(N+16))$，恰为蓝组预算的一半。窗口是前缀之差 $\Sigma_{[l,u]}=\Sigma_{p\le u}-\Sigma_{p<l}$，两个前缀各占半个预算，于是**任意窗口的 Möbius 通道和 $\le E_N$**；这一条已在 Lean 侧证明（`mu_channel_inside_budget`，以该前缀界为假设，形式化的是「前缀界 ⇒ 任意窗口、任意模数与余类、$d=1$ 层的 Möbius 通道不越界」）。所以红队 2 若要成立，越界只能来自 Liouville 通道。



**被引用模块的线上受信状态。** 线上可导入的社区证明以 `https://www.goldbach.tech/verified-imports.json` 为准（该索引的取值是文件内容的 sha256，本文核对无误）。本文引用的模块状态如下：

| 模块 | 在线上受信索引内 |
| --- | --- |
| `Conjectures.Goldbach.RoughFifthBridge` | 是 |
| `Conjectures.Goldbach.RedARoughFactorFiberShadow` | 是 |
| `Conjectures.Goldbach.RedTeamALiouvilleFamilyShadow` | 是 |
| `Conjectures.Goldbach.LiouvilleReflectedMoments` | 是 |
| `Conjectures.Goldbach.BlueMoebiusReflectedPrefixes` | 是 |
| `Conjectures.Goldbach.BlueReflectedMoebiusSquarePrefixes` | 是 |
| `Conjectures.Goldbach.BlueMoebiusSquareLayerSum` | 是 |
| `Conjectures.Goldbach.RedBChenSignedMissBudget` | **否**（已合入仓库、无 `sorry`，但线上核验尚未收录；证明文件已不再导入它） |

最后一行值得单独说明：该模块是仓库中唯一携带漏点处非平凡带符号残差下界的已核验输入，但它不在线上受信索引内，因此任何正式提交若依赖它，都要先确认线上核验快照是否包含它。本文对它的引用是「仓库中已合入且无 `sorry`」，而不是「线上受信」；正因如此，证明文件已改为**不导入它**，而是把该输入的形式记在缺口注里作为假设，从而保证文件的所有依赖都在线上受信索引内（闭包现为三个社区模块）。本目录的 `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_desk_preflight.py` 已加入依赖闭包与索引核对，正是为了在提交前把这类问题挡下来。

## 三处被否掉的推断

1. **桥恒等式的适用范围。** `RoughFifthBridge` 背后的点态关系
   $$2\cdot\mathbf 1_{\Omega=1}=1-\lambda-2\cdot\mathbf 1_{\Omega=3}$$
   只在 $\Omega\le 4$ 处成立（即只在粗筛支撑上）。一般窗口里 $\Omega\ge 5$ 的奇层不抵消：$N=200000$ 的模拟漏点样本中，$\Omega\ge 5$ 的奇层仍有 874 项（总样本 15150）。
2. **漏点处桥恒等式是恒等式。** 记 $n_k$ 为粗筛支撑上 `cardFactors = k` 的补数个数，用 $\lambda(m)=(-1)^{\mathrm{cardFactors}(m)}$ 展开，恒等式在 $P=0$ 处化为 $2n_1=2n_1$，即素数层一旦清空，桥对层分布不给任何约束。$N=1000,5000,20000,100000,200000$ 数值核对一致。因此题面简报建议的起点（五次粗筛恒等式在 $P=0$ 处）本身产不出所需估计。
3. **反向事实不可得。** 由蓝组估计加红队 2 只能推出 Goldbach，不能反过来用蓝组估计去否证红队 2 的可证性。

## 真正携带信息的输入与尚缺的估计

仓库中已合入、无 `sorry` 的 `Conjectures.Goldbach.RedBChenSignedMissBudget`（189 行）给出漏点处的带符号预算（证明文件已不导入它，仅在缺口注里把它的形式当假设记下）（该模块目前**不在**线上受信模块索引 `https://www.goldbach.tech/verified-imports.json` 内，见下表；其余被引用的模块都在索引内）：`ChenSignedBudget.sumBound` 给出 $M-L\le 2\,\#\{\text{素数补项}\}+T+E$，漏点时素数补项集为空，故

$$L\;\ge\;M-T-E,\qquad W_p=wm_p-\tfrac12\sum_{q\in\mathrm{band}\,z_0 z_1 (N-p)}wp_{pq}.$$

其中 $T$ 为带内三因子样本计数、$E$ 为平方层样本计数；参数需满足 $N<z_1^3$（$z_0=z_1=2$ 的平凡实例化因此不成立）。这是本仓库中唯一在漏点处给出非平凡带符号残差下界的已核验模块。

尚缺的是**局部化估计**：把上述「粗筛加权下界」搬进蓝组条件允许的样本（权恒 1、区间窗口、$d^2\mid N-n$）。两侧样本结构不同——Chen 样本由补数的 $z_0$-粗糙性定义，而允许窗口是区间与模数约束——因此这一步不是机械装配。特别地，Chen 预算中按带内素数 $q$ 展开的修正项 $\tfrac12\sum_{q\in\mathrm{band}}wp_{pq}$ 虽然按余类分组后形如允许样本（$q\mid N-n$ 的那一类），但允许样本的界是**双边**的 $\lvert\cdot\rvert\le E_N$，给不出这个修正项所需的方向性下界；而带内素数个数约为 $N^{1/3}/\log N$，逐个用双边界只会得到数量级上完全失控的总和。

## 数值分析：漏点模型与蓝组的检出能力

**模型。** 真正的漏点 $N$ 满足：对每个素数 $p<N$，$N-p$ 都是合数。因此在典型偶数 $N$ 上把反射素数样本拆成

$$A=\{p<N:\ p\text{ 素数},\ N-p\text{ 合数}\},\qquad B=\{p<N:\ p\text{ 素数},\ N-p\text{ 素数}\},$$

在漏点处 $B$ 里的位置**仍然留在样本中**，只是其补数从素数变成合数：合数对两通道的贡献绝对值至多为 $1$（半素数补数给 $\lambda=+1$、$\mu=+1$，在阻尼 $t$ 下贡献 $t^2$），而素数本应贡献 $-1$。又因为 pass 条件对 $t\in[0,1]$ 是全称量词，检验方可以同时选最坏的因式分解与最坏的阻尼，于是对窗口 $W$ 与固定 $t$ 的上界是

$$\Big|P_A(t)\Big|+\big|B\cap W\big|\,t^2,\qquad P_A(t)=\sum_{p\in A\cap W}\mathrm{value}(N-p)\,t^{\Omega(N-p)} .$$

窗口是样本按 $p$ 排列的连续段，故 $A$ 与 $B$ 必须按 $p$ 交错。

**读数（两个脚本互相印证，数值一致）：**

| $N$ | $\pi(N)$ | $E_N$ | 朴素（整层删掉）/$E_N$ | 对抗上界/$E_N$ | 素数补项层 $B$ | 最优阻尼 $t^\*$ |
| --- | --- | --- | --- | --- | --- | --- |
| 100 | 25 | 16.0 | 0.561 | 1.309 | 12 | 1 |
| 1000 | 168 | 86.8 | 0.553 | 1.198 | 56 | 1 |
| 5000 | 669 | 312.3 | 0.480 | 0.967 | 152 | 1 |
| 20000 | 2262 | 986.5 | 0.437 | 0.905 | 462 | 1 |
| 100000 | 9592 | 3925.5 | 0.412 | 0.824 | 1620 | 1 |
| 200000 | 17984 | 7188.0 | 0.396 | 0.790 | 2834 | 1 |
| 10⁶ | 78498 | 29895.0 | 0.362 | 0.723 | 10804 | 1 |
| 10⁷ | 664579 | 239062.1 | 0.323 | 0.648 | 77614 | 1 |

（表中为所采样偶数上的值；下一段说明为什么这些数字不能直接当作一般结论。）

**这个上界的适用范围，以及它为什么不是一般结论。** 表中「对抗上界」是**模型内**的上界：复合层 $A$ 的取值取自被采样的偶数 $N$（模型假设漏点的补数因式分解分布与典型偶数相同，只是素数补项层被换成合数），而素数补项层 $B$ 的每个位置都取到最不利的因式分解（半素数，给 $+1$），窗口、平方层、模数、余类、阻尼也全部取最不利者。

关键在于：这个量被**被采样偶数的奇异级数**支配。素数补项数 $|B|$ 就是 $N$ 的 Goldbach 表示数，它的量级随 $N$ 的小因子结构剧烈波动。`docs/attempts/2026-12-09-red2-liouville-missed-target/red2_typical_spread.py` 在同一规模附近逐个偶数重算同一上界，结果为：

| 区间 | 比值最小 | 中位 | 比值最大 |
| --- | --- | --- | --- |
| $N\in[19800,20200]$ 偶数（201 个） | 0.652 | 0.843 | 2.079 |
| $N\in[99800,100200]$ 偶数（201 个） | 0.586 | 0.763 | 2.003 |

逐项核对给出机制：$N=19950$ 的 $|B|=1116$、$\sum_A\mu=+929$，而 $N=20000$ 的 $|B|=462$、$\sum_A\mu=+431$，两者相差约 2.4 倍，来源是 $N$ 的小因子结构不同（奇异级数不同）。因此：

* 在表中所采样的偶数上，上界低于预算；
* 在同一区间内另一些偶数（例如 $N=19950$）上，上界高达预算的两倍以上。

**检出阈值可以用奇异级数写出来。** 上界与所采偶数的奇异级数

$$\sigma(N)=2C_2\prod_{p\mid N,\ p>2}\frac{p-1}{p-2}$$

几乎完全对应（题面各条陈述用的正是这个因子）。`docs/attempts/2026-12-09-red2-liouville-missed-target/red2_typical_spread.py` 在两个互不相邻的区间上给出比值与 $\sigma(N)$ 的相关系数 $0.997$ 与 $0.999$，最小二乘拟合为

$$\frac{\text{上界}}{E_N}\approx 0.058+0.483\,\sigma(N)\quad (N\in[19800,20200]),\qquad
\frac{\text{上界}}{E_N}\approx 0.019+0.455\,\sigma(N)\quad (N\in[99800,100200]).$$

（$\sigma$ 的取值范围 $1.32$–$4.51$；素数补项位数随之在 $308$–$1116$ 与 $1139$–$4126$ 之间变动，与 $\sigma(N)N/\log^2N$ 的启发式一致。）于是模型给出的是一个**条件性**结论：蓝组测试能否检出漏点，由漏点所在偶数的奇异级数决定——拟合给出的临界值约在 $\sigma\approx 2$ 处，低于它不检出，高于它检出。

这也指出了题面的一个可改之处：若把蓝组预算写成随 $\sigma(N)$ 缩放（例如 $E_N\cdot\sigma(N)/\sigma_0$），则「漏点必被检出」会成为一个形式明确、可证的形式命题；否则题目的内容取决于一个未知的算术量（真实漏点所在偶数的奇异级数），任何基于数值的论证都不可能判定它。

**阈值随规模增长，以及在真实漏点尺度上的外推。** 拟合的 $\sigma$ 系数随规模缓慢下降（$0.483/0.455/0.409/0.366$，对应 $N\approx2\times10^4,10^5,10^6,10^7$），相关系数在 $10^6$ 与 $10^7$ 上已达 $1.000$；由拟合给出的临界值 $\sigma^\*$（比值等于 $1$ 处的奇异级数）随规模上升：

| $N$ | $2\times10^4$ | $10^5$ | $10^6$ | $10^7$ |
| --- | --- | --- | --- | --- |
| 拟合 $\sigma$ 系数 | 0.483 | 0.455 | 0.409 | 0.366 |
| 临界值 $\sigma^\*$ | 1.949 | 2.156 | 2.437 | 2.719 |
| 所采样偶数的平均 $\sigma$ | 2.002 | 2.003 | 2.003 | 2.059 |

平均 $\sigma$ 稳定在 $2.00$ 附近且始终低于临界值，因此**典型偶数（$\sigma\approx2$）模型预测蓝组测试检不出漏点**；只有奇异级数异常大的偶数（$10^7$ 附近观测到的最大值 $5.27$）才可能被检出。

按 $|B|\approx\sigma(N)N/\log^2N$ 与 $E_N\approx N/(\log N\log\log N)$ 的启发式，$\sigma$ 的系数约为 $2.6\log\log N/\log N$，外推到 $N=4\times10^{18}$ 得 $\sigma^\*\approx4.5$（外推是启发式的，但与四个实测点的衰减一致）。也就是说：**在真实漏点可能出现的尺度上，模型预测蓝组测试只在漏点的奇异级数达到 $4$ 量级（远高于平均的 $2.0$）时才可能检出，对典型漏点则检不出**。这既给出这道题在数值上能说的最强结论，也说明它的内容取决于漏点自身的算术性质，而不是某条可以补强的估计。

**结论：数值方法无法判定红队 2 的反事实内容。** 若存在真实的偶数漏点，其所在偶数的奇异级数可能大也可能小，模型给出的上界相应地在预算上下摆动；把它当成「蓝组测不出漏点」或「蓝组必能检出漏点」都是不成立的。本文早前版本正是把前者当成了结论。

**参数护栏。** `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_check_task_parameters.py` 不信任本文的转写，而是用台子的 `prepare` 取回冻结命题，从中读出预算位移 $N+16$、层与模数上界 $\log(N+2)$、阻尼区间 $0\le t\le 1$、样本形状 `Finset.Ioc l u` 与四个过滤条件、以及常数权 `fun _ => 1`，逐项与扫描脚本对照；再按命题重算预算，与脚本实际打印的预算在 $N=1000,5000,20000$ 上一致。这项检查的存在理由很实际：本文的数值结论完全建立在这些常量上，而转写错误正是前几轮出过的纰漏类型。

**独立复核。** `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_brute_force_check.py` 不使用 Kadane 技巧，而是直接枚举样本的每一个窗口并从头重算上界，在 $N=200,1000,5000$ 上分别给出 $31/104/302$（比值 $1.133/1.198/0.967$），与上表逐位一致。写这个脚本时它先报出 $N=1000$ 处 $103$ 而非 $104$——原因是窗口末位落在素数补项层时被跳过求值，修正后与主工具吻合。该交叉验证的意义在于：本文的数字不依赖任何单一算法的正确性。

**四个被撤回的早期断言。** 其一，早期版本按「把素数补项层整层删掉」来模拟漏点，比值落在 $0.32$–$0.56$，据此断言蓝组测不出漏点——那个模型少算了 $B$ 的贡献（样本少了一截），断言过头。其二，修正后曾把「整窗层扫描」与「窗口扫描」的结果并列给出，其中窗口扫描一列（$N=10^6$ 时 1.085、$10^7$ 时 0.973）来自一个实现错误：脚本把 $A$ 层与 $B$ 层分开拼接后再取连续段，制造出并非 $p$-连续段的假窗口；按 $p$ 的自然顺序交错后，窗口扫描的最坏窗口就是整窗，两脚本给出的上界完全一致。其三，早期把「对抗上界」表述成对一切因式分解都成立的严格上界，实际上复合层的取值来自被采样的偶数，该数值是模型内的上界（对参数选择稳健，对因式分解模型与采样偶数不稳健）。其四，早期据表中断言「$N\approx 5000$ 起蓝组和一律低于预算」，并由此得出「若存在漏点则红队 2 为假」；上面的敏感性分析表明这个断言不成立：同一区间内比值可高达 2.08，数值方法对红队 2 的反事实内容**无法判定**。

**与真实漏点的尺度对照。** 偶数 Goldbach 已被计算验证到 $4\times 10^{18}$（Oliveira e Silva–Herzog–Pardi，*Empirical verification of the even Goldbach conjecture and computation of prime gaps up to $4\cdot 10^{18}$*）；本仓库多个模块以 $4000000000000000000$ 为门槛，也是取这一已验证范围。因此任何真实的偶数漏点必须大于该数。但必须强调：本文的数值**不能**把「红队 2 在该尺度上为假」当作结论——上一段已说明上界随被采样偶数的奇异级数摆动，而漏点所在偶数的奇异级数无从得知。可用于确定结论的只有 Lean 侧的等价性。

**结论。** 本文能做与不能做的分得很清楚。

* **能（已机器核验）**：在已核验的蓝组估计（GRH 条件）之下，红队 2 与 Goldbach 严格等价（`red2_iff_goldbach`），因此红队 2 是该路线的收官步，任何证明都无法回避 Goldbach 本身的强度；蓝组的 Möbius 通道在除平方层以外的样本上一律不越界（`mu_channel_inside_budget`，以前缀界为假设），偶数平方层结构性为空（`even_square_layer_is_two`），奇数平方层实测只占预算的几个百分点；唯一携带漏点处非平凡带符号残差下界的仓库模块（Chen 预算）给出的修正项按余类分组后只能套用双边的 pass 界，取不到方向性下界。
* **不能**：数值方法对红队 2 的反事实内容无法判定。上界被漏点所在偶数的奇异级数支配，采样偶数之间的比值可从 0.6 摆到 2.1；要把「漏点必被蓝组检出」或「漏点必不被检出」变成定理，需要的是关于真实漏点补数因式分解的算术信息，而这正是未知的部分。

**逐层分解：平方层到底贡献多少。** `docs/attempts/2026-12-09-red2-liouville-missed-target/red2_check_all_layers_at_miss.py --per-layer` 给出每个平方层各自的最坏上界（同样取最坏因式分解与最坏阻尼）：

| $N$ | $d=1$ | $d=2$ | $d=3$ | $d=4,5,6,8$ | $d=7$ | $d=9$ |
| --- | --- | --- | --- | --- | --- | --- |
| 1000 | 1.198 | 0 | 0.092 | 0 | — | — |
| 5000 | 0.967 | 0 | 0.049 | 0 | 0.013 | — |
| 20000 | 0.905 | 0 | 0.029 | 0 | 0.012 | 0.014 |

（表中为该层最坏值与预算 $E_N$ 之比。）三点可读出：其一，未分层的 $d=1$ 层主导，其余层合计不到它的零头；其二，偶数层恒为空（$N$ 偶时 $N-n$ 为奇数，除非 $n=2$），这与 Lean 侧 `even_square_layer_is_two` 一致；其三，奇数层 $d\ge 3$ 的贡献从 9% 降到 3% 并继续衰减，远不足以越过预算。素数补项层只在 $d=1$ 出现（素数补项不是平方倍数），因此它对平方层完全没有贡献。换言之，奇数平方层在蓝组预算里基本没有作用——这也说明 `BlueReflectedMoebiusSquarePrefixes` 那条较弱界所对应的缺口，实测上并不吃紧，只是仓库里没有与预算同量级的分层前缀界可用。

**一个附带的结构性观察。** 偶数 $N$ 与奇素数 $p$ 之差为奇数，故**偶数平方层几乎为空**：对偶数 $d$，条件 $d^2\mid N-n$ 迫使 $n$ 为偶数，而偶素数只有 $2$。这一点已在 Lean 侧证明（`even_square_layer_is_two`：若 $N$ 偶、$n$ 为素数、$d$ 偶且 $d^2\mid N-n$，则 $n=2$），因此 $d=2$ 的层至多含一个元素。又因素数补项本身不是平方倍数，$d\ge 2$ 的层里 $B$ 完全缺席。平方层条件在偶数情形几乎不提供额外自由度；模数 $q$ 与余类 $r$ 的选择只把样本切成零散片段，不改变量级。

**平方层为何无法纳入证明。** 已核验（在索引内）的 `Conjectures.Goldbach.BlueReflectedMoebiusSquarePrefixes` 给出奇数 $d$ 的分层反射前缀界，但量级是 $C\,\pi(X)/(\log X)^{1/2-\varepsilon}$（$C$ 与 $\varepsilon>0$ 任意但固定），比蓝组预算 $\pi(X)/\log\log(X+16)$ 弱得多，因此不足以把 Möbius 通道在 $d>1$ 的层内也压进预算。已证引理 `mu_channel_inside_budget` 覆盖的是 $d=1$ 的层、任意模数 $q$ 与余类 $r$、任意窗口，即 pass 条件中除平方层以外的全部 Möbius 样本。

## Lean 侧的对应结论

数值分析给出的是「这条路线的排除内容在现有信息下不可判定」；与之配套的形式化结果在模块 `Conjectures.Goldbach.LiouvilleRed2MissedTarget` 中。该文件的社区依赖只有三个模块，且全部在线上受信索引内，因此可以直接提交。

| 定理 | 说了什么 |
| --- | --- |
| `layer_bound` | 单个因子的代价：半素数给正项（$t^2$），奇合数最多给 $t^3$ |
| `prime_of_signed_budget` | 单侧判据：带符号预算加上独立的双因子条件蕴含素数表示 |
| `miss_excess_le` | 漏点处超额的单侧估计 |
| `red2_payoff` | Red 2 的收益结构，即任务书要求的形式 |
| `mu_channel_inside_budget_general` | 一般工具：前缀半预算推出窗口预算（预算是参数） |
| `mu_channel_inside_budget` | 上条在路线尺度下的实例，假设即已核验模块 `Conjectures.Goldbach.BlueMoebiusReflectedPrefixes` 的前缀界 |
| `goldbach_implies_red2` | 排除命题空真时 Red 2 成立（Goldbach 蕴含 Red 2） |
| `red2_iff_goldbach` | **双向**：蓝组估计加排除假设推出充分大偶数上的 Goldbach，反向是排除命题空真 |
| `even_square_layer_is_two` | 偶数 $N$ 下偶数平方层除素数 $2$ 外为空 |

两点值得强调。其一，`red2_iff_goldbach` 是双向的形式化，所以红队 2 是该路线的收官步而不是一条可以单独闭合的估计——这正是本文把它当收官步看待的依据，也是「应当另立可证目标」这条建议的来源。其二，`mu_channel_inside_budget_general` 说明 Möbius 侧在除平方层以外的样本上一律不越界，因此蓝组越界的唯一可能来源是平方层与 Liouville 通道；而奇数平方层在数值上只占预算的几个百分点（见「逐层分解」一节），Liouville 侧则被 Chen 修正项的双边界卡住（见「真正携带信息的输入与尚缺的估计」一节）。两处缺口都不是「估计不够强」，而是缺少同量级的新工具或新的表述形式——改写提案正是从这里出发。

（该文件不含任何未验收题目的证明内容；主定理仍留一处 `sorry`，因此尚未提交。）改写提案的形式二也已经有了可编译的 Lean 形式，见 `2026-12-09-red2-budget-reformulation.md` 与 `lean/GoldbachCircleToolkit/ReflectedPrefixBudgetBridge.lean`。
按提交规则核对，这份文件相对基线恰好新增一个任务文件，体积远低于上限，社区依赖闭包中的模块全部在线上受信索引内，工具链与仓库锁定版本一致；提交前检查只剩主定理那处 `sorry` 未通过。
）

## 结论与建议

红队 2 是 rough-fifth-parity 路线的收官步：它与已核验的蓝组估计（GRH 条件）合起来等价于充分大偶数上的 Goldbach（Lean 侧双向已证）。数值上，由于上界被漏点所在偶数的奇异级数支配，本文只能给出「数值路线不可判定」这一结论，而不能给出「该命题为假」。因此该题应视为**收官步而非可独立闭合的目标**：它没有常规意义上的证明路径（等价于 Goldbach），而其反事实内容也不能靠现有数值手段否证。具体的题面改写建议（两种形式、数值依据与它们与 Lean 侧结论的关联）见同目录 `2026-12-09-red2-budget-reformulation.md`；其中第二种形式已有可编译的 Lean 形式，见 `lean/GoldbachCircleToolkit/ReflectedPrefixBudgetBridge.lean`。建议：为该路线另立可证的替代目标（例如把「蓝组测试在漏点处的检出能力」改写为显式依赖奇异级数的条件性陈述，或把收官步改由圆法主线承担），或在题面中把蓝组预算改为随奇异级数缩放的版本，使漏点检出成为一个可证的形式命题。本笔记不含任何未验收题目的证明内容。

## 6. 有限前提的数值验证

等价性引理 `red2_payoff` 需要一个有限前提：存在 N₀，使每个偶数 4 ≤ n < N₀ 都有 Goldbach 表示。用一次性筛直接检查 4 到 100000 的全部偶数 N，结果是零例外，最小见证 p 的最大值只有 293。

结论：冻结命题的前提「N 无 Goldbach 表示」在 N ≤ 100000 内从不成立，因此冻结命题在该范围内空洞成立；任何真正的反例必须满足 N > 100000。这与半素数尾部研究里「越界 N 全部不超过 6152」互补：两个方向的小 N 例外都已定位，且都远低于当前扫描上界。

复现：

```bash
python docs/attempts/2026-12-09-red2-liouville-missed-target/red2_goldbach_small_premise.py 100000
```

这是数值证书，不是 Goldbach 的证明；它只把有限部分的前提变成可核对的事实。

## 7. Chen 下界权重构造的排查（2026-12-10）

服务器实测确认 `Conjectures.Goldbach.RedBChenSignedMissBudget` 的 import 被 CI 接受（缓存与在线索引未列它，但服务器受信快照更全），因此它给漏点处的方向性下界 `M−T−E ≤ L` 可用。为闭合主定理，需要该下界超过 pass 给的上界 `scale N = π(N)/log log(N+16)`。

尝试了 Chen 允许的权重族 `wm ≤ 1_{rough}`、`wp ≥ 1_{rough((N−p)/q)}`：

- `wm≡1`、`wp` 取约束最小值：`M−T−E` 在 N=100/1000/10000/100000 分别为 15/76/340/1462，均低于 scale 16/87/554/3925。
- `wm=μ(N−p)·(−1)^Ω`（使 Chen 的 L 恰为 μ channel 在 t=1 的全和，可被 hcontra 约束）：无平方因子时 wm=1，但 `wp` 仍受下界约束不能取 0，`M−T−E` 同样低于 scale。
- 令 `z₀=⌊√N⌋` 使 band 为空、`wp` 可取 0：粗糙补数计数仍低于 scale。

结论：Chen 的方向性下界在三种权重构造下都弱于蓝组预算，无法单独推出矛盾。这解释了主定理为何仍缺最后一步；复现脚本见同目录 `chen_bound_analysis.py`。这是数值推导，不是对全称命题的证明。

