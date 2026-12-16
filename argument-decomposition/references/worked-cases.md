# 拆解示例

以下首例展示一份完整交付。后续示例分别演示特定步骤。示例材料均为自拟。

## 单个论证的交付示例

用户指定拆解甲关于候车时间的判断。甲说“有人说班次加密没用。车都准点，乘客随机到站，平均会等半个发车间隔。这条线以前每半小时一班，现在每十分钟一班，平均候车时间从十五分钟降到五分钟。我还主张降低票价，因为通勤开销太高。”乙随后质疑客流预测。

### 论证目标（Argument Objective）

甲要说明班次加密后，乘客的平均候车时间从十五分钟缩短到五分钟。目标为 `C3`。

### 前提（Premises）

- `P1`　甲假定车辆准点运行，乘客随机到站。在这些条件下，平均候车时间为发车间隔的一半。
- `P2`　这条线路原先每三十分钟一班。
- `P3`　这条线路现在每十分钟一班。

### 推导（Inferences）

| 结论（Conclusion） | 直接依据（Grounds） | 推理类型（Inference Type） | 推理规则（Inference Rule） | 论证结构（Argument Structure） |
| --- | --- | --- | --- | --- |
| `C1`　原先平均等十五分钟。 | `P1`、`P2` | 演绎（Deduction） | 代入（Substitution），30 ÷ 2 = 15。 | 联合（Linked） |
| `C2`　现在平均等五分钟。 | `P1`、`P3` | 演绎（Deduction） | 代入（Substitution），10 ÷ 2 = 5。 | 联合（Linked） |
| `C3`　平均候车时间从十五分钟缩短到五分钟。 | `C1`、`C2` | 演绎（Deduction） | 数值比较（Numerical Comparison），5 < 15。 | 联合（Linked） |

### 最终判断（Overall Assessment）

在 `P1` 的假设及给定班次下，两次计算共同支持 `C3`。结论针对平均候车时间。

### 自然语言重构（Natural Language Reconstruction）

公交车准点运行、乘客随机到站时，平均候车时间是发车间隔的一半。这条线路从每三十分钟一班改为每十分钟一班，因此乘客平均等车的时间从十五分钟缩短到五分钟。

## 1. 隐含前提要有归属依据

> 苏格拉底是人，所以苏格拉底会死。

若上下文明确诉诸人的普遍死亡性，可将“所有人都会死”列为隐含前提。若原文只支持与苏格拉底有关的个别条件，保留该范围。仅凭这两句话，可以提出候选，但不能确定作者采用了哪条普遍规则。

## 2. 直接经验与上游援引

> 我直接意识到自己此刻正在经历某种体验。根据前文命题 Q，凡处于体验中的主体都满足条件 K。因此我满足 K。

- **P1** 我此刻正在经历某种体验。作者诉诸直接意识（Direct Awareness）。
- **P2** 凡处于体验中的主体都满足 K。明确援引命题 Q，未提供前文时标为未核验（Unverified）。
- **C1** 我满足 K。依据（Grounds）为 P1、P2。推理类型（Inference Type）为演绎（Deduction）。推理规则（Inference Rule）为全称实例化（Universal Instantiation）与肯定前件式（Modus Ponens）。结构（Structure）为联合（Linked）。

找到 Q 的证明后，先核对适用范围。若 Q 已拆成上游结论，用其编号替代 P2，沿用该结论的支持状态。

## 3. 区分原文推导和证明展开

> 所有物体均具有空间延展性。X 不具有空间延展性。因此 X 不是物体。

**原文推导（Source Inference）**　P1 为全称命题，P2 为 X 不具有延展性。将 P1 应用于 X，结合 P2，以否定后件式（Modus Tollens）得到“X 不是物体”。

**分析者的等价证明（Equivalent Proof）**　若需要展示假设撤销，可另行展开如下。原文没有明说作者采用了这一证明步骤。

| 编号（ID） | 命题（Proposition） | 依据与规则（Grounds and Rule） |
| --- | --- | --- |
| C1 | 若 X 是物体，则 X 具有延展性 | P1，全称实例化（Universal Instantiation） |
| A1 | 假设 X 是物体 | 局部假设开始（Scope Opens） |
| C2 | X 具有延展性 | C1、A1，肯定前件式（Modus Ponens） |
| C3 | 得到矛盾 | C2、P2，矛盾引入（Contradiction Introduction） |
| C4 | X 不是物体 | 根据 A1 至 C3 的子推导，以否定引入（Negation Introduction）撤销 A1，保留 P1、P2 |

## 4. 一条路线失败，另一条仍然有效

> 如果理论 T 为真，现象 E 就会出现。E 已出现，所以我已证明 T 为真。若 T 为真，Q 就为真，因此 Q 为真。另一个理由是观测到了 R，而且只要 R 出现，Q 就为真。

**论证目标（Argument Objective）**　作者声称证明 T，并用两条路线支持 Q。

**明确前提（Explicit Premises）**

- P1 若 T 为真，则 E 出现。
- P2 E 出现。
- P3 若 T 为真，则 Q 为真。
- P4 观测到 R 出现。
- P5 若 R 出现，则 Q 为真。

| 结论（Conclusion） | 依据（Grounds） | 推理类型（Inference Type） | 推理规则（Inference Rule） | 论证结构（Argument Structure） |
| --- | --- | --- | --- | --- |
| C1　T 为真 | P1、P2 | 意图为演绎证明（Deductive Proof） | 实际为肯定后件（Affirming the Consequent），无效（Invalid），记 G1 | 联合（Linked） |
| C2　Q 为真，路线一 | C1、P3 | 演绎（Deduction） | 肯定前件式（Modus Ponens） | 链式与联合（Serial and Linked） |
| C2　Q 为真，路线二 | P4、P5 | 演绎（Deduction） | 肯定前件式（Modus Ponens） | 联合（Linked） |

**最终结论（Final Conclusion）**　C2 有两条汇聚路线（Convergent Paths）。路线一局部有效（Locally Valid），整体支持（Global Support）继承 G1。路线二在接受 P4、P5 时可独立推出 C2。原文“已证明”说明了 C1 的证明意图，不能自行把它改写成解释性猜测。

## 5. 保留非演绎推理的强度

> 在所观察的多次案例中，改变脑活动伴随着某类体验变化。因此，在相似条件下，改变脑活动通常会伴随该类体验变化。

P1 是已观察到的伴随变化。C1 才推广到相似条件下的通常情形。依据（Grounds）为 P1，类型（Type）为归纳（Induction），规则（Rule）为枚举归纳（Enumerative Induction），结构（Structure）为单一（Simple）。支持程度（Degree of Support）取决于样本及条件的相似性。保留“通常”和“伴随”的限定。

## 6. 同一证据支持哪一项比较

> 甲乙两份抄本有三处相同的罕见错字。若乙照抄甲，或两本分别照抄同一份已有这些错误的底本，出现这组共误的可能性一样高。若两本独立写成，出现这组共误的可能性则小得多。只比较这三种解释，这组共误比起独立出错更有利于两种传抄说，而且在两种传抄说中更有利于乙直接抄甲。

**目标与依据（Targets and Grounds）**　末句提出两个独立比较。下表并列两个单独任务的核验记录，分别以各自的比较为唯一目标。P1 是首句的共误记录。P2 是第二句对两种传抄说的相同预期。P3 是第三句对独立出错说的较低预期。暂按原文使用这些判断。

| 结论（Conclusion） | 依据（Grounds） | 推理类型（Inference Type） | 推理规则（Inference Rule） | 论证结构（Argument Structure） |
| --- | --- | --- | --- | --- |
| C1　共误相对于独立出错说更有利于两种传抄说 | P1、P2、P3 | 溯因中的证据比较（Evidential Comparison） | 观察结果在两种传抄说下均更可预期，因而相对支持它们 | 联合（Linked） |
| C2　共误相对于共用底本说更有利于乙直接抄甲说 | P1、P2 | 溯因中的证据比较（Evidential Comparison） | 同样的比较要求直接抄写更能预期共误，P2 却给出相同预期，记 G1 | 联合（Linked） |

**支持范围（Scope of Support）**　P1 用于两项比较，构成发散（Divergent）。C1 保留相对于独立出错说的优势。C2 换了对手，G1 只影响第二项比较。原文没有主张哪种解释的总体可信度最高。
