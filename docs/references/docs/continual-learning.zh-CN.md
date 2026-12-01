# 持续学习

**学习**是经验给知识、技能或行动倾向带来的较持久的变化。当场答对可以由提示促成。隔一段时间还能独立作答，考察的是**保持**。到了新情境还能用上学到的关系，考察的是**迁移**。**持续学习**将这几个问题放到陆续到来的经验中。**稳定性**让仍然适用的旧知识能继续使用，**可塑性**让学习者能形成新能力、修订已有理解。当新旧任务共用表征时，学会新任务所需的改动也可能损害旧预测，而严格保护旧预测又会缩小可用于新任务的更新空间。两者怎样兼顾，要看旧能力依赖哪些关系，新任务能沿哪些方向更新，以及旧经验能否继续参与检验。

## 持续学习为什么难

### 顺序更新怎样偏离旧解

模型学完任务 A 再只用 B 的数据训练，若它在 A 上的表现急剧下降，就发生了**灾难性遗忘**。即使同一个模型可以同时学好 A 和 B，单独训练 B 也可能把参数带离 A 的解。模型容量和任务相容性决定有哪些解，训练时可见的数据及更新规则决定参数走向哪个解。下面用单样本的例子说明这个过程，更一般的情形可参见 Goldfarb 等对顺序线性回归的分析[^goldfarb]。

设线性模型为 $f_w(x)=w^\top x$，有两个参数。任务 A 只有一个样本 $(a,y_A)$，平方损失为 $L_A(w)=\tfrac12(a^\top w-y_A)^2$。它的零损失解是一条直线，梯度 $(a^\top w-y_A)a$ 始终沿这条线的法向。B 也只有一个样本，且两条零损失直线相交。在能收敛的步长下，先学 A 到收敛会把初始化点正交投影到 A 线上，再学 B 到收敛会把这个点投影到 B 线上。交点本来就是共享解，第二次投影却由 B 的梯度单独决定。

设 A 线上的出发点离交点有距离 $D$，两线的夹角为 $\theta$。投到 B 线后，离交点还有 $D\cos\theta$，离 A 线则有 $D\cos\theta\sin\theta$。据此可以直接算出 A 的损失增量

$$
\Delta L_A=\frac{\lVert a\rVert^2 D^2}{8}\sin^2(2\theta).
$$

固定 $D$ 和 $\lVert a\rVert$ 后，在这个模型里两方向接近一致时遗忘很小，在 $45^\circ$ 达到最大，在 $90^\circ$ 时降为零。接近一致时，新旧约束的方向相近。正交时，修正 B 所沿的方向恰好平行于 A 的解线。居中的角度让 B 能推动参数移动，这个移动又有相当一部分横穿 A 的解线。真实任务还会有输出目标与特征结构的差异。

还可以沿两条线做**交替投影**。从 A 线出发，投到 B 再投回 A，每轮把离交点的距离乘以 $\cos^2\theta$。夹角小时，要把距离缩到固定比例，轮数按 $1/\theta^2$ 增长。混合训练通常用小步梯度更新，和整次投影共享一个要点。旧约束反复进入更新，参数才会持续受新旧两边的要求牵引。历史数据、摘要和其他能表达旧要求的证据，会改变这一步可以往哪里走。

### 同一次参数更新怎样产生泛化和干扰

**表征**决定模型用哪些特征组织经验、对哪些输入作相近处理。同一组参数服务于多个输入时，在一个样本上学到的关系就能传播到其他输入。可以用标量输出模型的一步更新看得更清楚。对新样本 $(x',y')$ 走一步平方损失梯度下降，任意输入 $x$ 的输出一阶变化为

$$
\Delta f(x)\approx-\eta\,K_w(x,x')\bigl(f_w(x')-y'\bigr),\qquad
K_w(x,x')=\nabla_w f_w(x)^\top\nabla_w f_w(x').
$$

$K_w$ 是当前参数处的**神经正切核**[^ntk]（NTK）。梯度内积的符号给出变化方向，绝对值度量一步更新在两个输入之间的耦合强度。如果变化使未见样本更接近正确答案，产生的是泛化。如果变化使需要保留的旧预测偏离正确答案，产生的就是干扰。两种效果都来自参数共享，区别在于同一方向的改动在另一个输入上有没有根据。在线性模型中核就是 $x^\top x'$，输入正交时，这一步对另一输入的影响为零。

在无偏置、权重方向各向同性的 ReLU 层里，夹角为 $\alpha$ 的两个输入同时激活一个随机单元的概率为 $(\pi-\alpha)/(2\pi)$，这个概率来自弧余弦核的几何推导[^cho-saul]。因为单元在整个正半空间激活，较远的输入仍可能共用单元。这说明了全局耦合的一种来源。逐条独立写入的查找表则位于另一个极端。它可以完整保留已经见过的条目，单靠这些彼此独立的条目只能查到已经存过的输入。学习者可以分开互相冲突的方向，在同一规律可以使用的地方保留共享。

<a id="update-curvature"></a>

### 保护旧能力，要看更新方向的曲率

在旧任务损失的一个局部极小值 $w_\ast$ 附近，移动一小步 $\Delta w$ 的代价近似为 $\tfrac12\Delta w^\top H\Delta w$，其中 $H=\nabla^2 L_{\mathrm{old}}(w_\ast)$ 是**海森矩阵**。同样长的两步，沿高曲率方向移动会使旧损失增加得更多，沿平坦方向移动则变化很小。深度网络的曲率测量[^ghorbani]发现，在部分网络中，少数方向的曲率远高于其余方向。这样的低损失区域就像一条有陡坡的谷地。要兼顾新旧任务，可以把梯度投影到旧预测不敏感的方向。**正交梯度下降**[^ogd]用旧样本的输出梯度来确定这些方向，使更新在一阶近似下保住相应输出。

**弹性权重巩固**[^ewc]（EWC）用旧参数处的对角 Fisher 信息估计各参数的重要性，并对偏离旧值加上二次惩罚。保存一列重要性很省空间，却失去了参数怎样配合改变的信息。设一个二维损失谷地只有一个高曲率方向 $n=(\cos\phi,\sin\phi)$，曲率为 $\lambda>0$。完整矩阵 $H=\lambda nn^\top$ 的行列式为零，垂直于 $n$ 的谷底方向可以自由移动。只保留对角项后，行列式变为 $\lambda^2\sin^2(2\phi)/4$。当谷地斜穿坐标轴时，原本平坦的方向也受罚，真正陡峭的方向受到的惩罚则比完整形式弱。取 $\phi=45^\circ$，两方向都会被赋予 $\lambda/2$ 的曲率，原本一个为零、一个为 $\lambda$。这说明同一组坐标上的独立惩罚，无法完整表达旧能力依赖的共同变化。

严格保住所有旧输出也要消耗更新余地。若有 $d$ 个参数，累积的旧约束在局部一共有 $r$ 个独立方向，剩下的一阶自由维度便是 $d-r$。相互重叠的约束可以共用维度。若每个任务确实增加 $R$ 个独立方向，学过 $T$ 个任务便只剩 $d-TR$ 维。当累积约束占满参数空间，能一阶保持全部旧输出的更新只剩零向量。这给出了稳定性与可塑性的取舍条件。独立的旧约束越多，可用于新任务的方向越少。新任务如果可以沿旧损失的谷底学习，就有机会保住旧能力，同时形成新能力。

### 有限记忆与可塑性丧失

长期积累还会遇到信息容量的约束。若 $K$ 个任务各带来 $M$ 比特独立信息，而未来可能要求逐项精确取回，那么系统必须区分 $2^{KM}$ 种可能的答案，至少需要 $KM$ 比特的可保留状态。有限状态终会让两段不同历史落到同一状态，在恰好问到两者不同之处时就无法都答对。共享规律、可接受的近似或可再次访问的外部记录会改变需要在模型内部保留多少信息。

另一个问题是找到共同可行解的计算代价。当任务能够表达足够丰富的可行集合，求满足全部新旧任务的参数，就至少和判定这些集合有没有交集一样难。Knoblauch 等据此证明了相应最优持续学习问题的 NP 困难性[^knoblauch]。在相应条件下，系统还必须保留能区分各个可能被后续任务检验的旧可行选项的信息。前者关心怎样找到共同解，后者关心要保留哪些信息才能在以后识别共同解。

更新干扰和信息容量都关心以前学到的东西。**可塑性丧失**则发生在学习下一件事的时候。Dohare 等用连续到来的任务训练深度网络[^dohare]，每次测的是模型能在固定训练量内把当前任务学到什么程度。一些网络在经历大量任务后，连当前任务也越学越差。伴随这一变化可观察到三种现象。部分 ReLU 单元对当前输入长期不激活，沿这些单元传递的训练信号就变少。权重范数变大时，同样大小的参数改动有时只能带来很小的相对变化。隐藏层表征的有效秩下降时，少数主导方向解释了激活的大部分变化，模型可用来区分新材料的特征也更少。

## 三个机制怎样分工

### 表征分离与正交

给有冲突的要求留出不同的表征方向，就可以在更新其中一项时，减小对另一项的影响。正交的特征方向在前面的线性模型里实现了直接解耦。非线性、共享参数的模型还可以借助情境门控[^flesch]形成不同任务的表征，或把更新投影到对旧预测影响较小的子空间。分离留下空间让冲突的部分各自学习，共享则让同一任务及相容任务的样本能够彼此支持。

### 交错回放

回放让历史再次成为当前更新的证据，交错使新旧任务的要求反复一起参与。可以重放保存的样本，也可以用生成式回放[^replay]近似旧经验。保留常见关系能维持整体结构，保留重要例外则能维持它的适用边界。回放越能覆盖仍然有效的旧关系，混合训练就越接近联合学习。旧例让保持什么有据可查，新例则能推动适用条件发生改变。

### 持续再生

持续再生维持的是以后还能学习的可塑性。做法之一是让已形成的表征能继续产生新的特征。**持续反向传播**[^dohare]在训练中逐步替换少量低贡献的成熟单元，将其输入权重重新随机初始化，并把输出权重置为零，给新特征生长的机会，也使替换当下对预测的影响较小。L2 正则化对较大权重施加更重惩罚，提供向零的收缩。在部分实验中两者都有助于保住学习能力。这类做法要用两项结果一起检验。长时训练后，模型能不能继续学好下一项任务？替换特征以后，仍然有效的旧能力保留了多少？

## 人类的互补学习系统

机器学习中的干扰说明，迅速留下一个新事例，与从众多事例中修订共享知识，会给学习提出不同的要求。人的互补学习系统通过快慢过程的配合来处理这两个要求。一次经历可以留下两种知识。**情节记忆**保留某一次发生的事及其情境，关键在于能分辨这是哪一次。**语义记忆**保留可以跨情境使用的事实和关系，关键在于从许多经历中提取共同结构。前者可能只有一次写入的机会，后者要让不同经历共同决定各自能支持什么概括。互补学习系统理论[^cls]（Complementary Learning Systems，CLS）用海马系统和新皮层的不同学习方式解释这两种要求怎样得到满足。

| 人类的学习过程 | 怎样处理新旧经验 | 对应的机器学习机制 |
| --- | --- | --- |
| **海马系统快速编码情节** | 以较稀疏、彼此分离的活动模式绑定一次经历中的线索。相似经历也能留下可分辨的痕迹。这是**模式分离**。 | **表征分离／正交**。减小不同记忆所用方向的重叠，可以减小一次写入对其他记忆的直接影响。 |
| **新皮层缓慢整合规律** | 用分布式表征处理经验。相近经验共享部分连接，分多次、小幅修改连接权重，逐渐把经常同时出现的特征与关系整合进已有知识。 | **持续学习（continual learning）**。共享模型随连续到来的经验更新，同时让仍然有效的旧结构参与和约束新学习。 |
| **海马相关的情节再激活** | 清醒休息和睡眠期间都可以出现回放[^cls-update]。过去的经历重新激活相关皮层活动，与近期经历一起影响此后的学习。 | **交错回放**。让代表过去任务的样本和当前样本交错进入训练，重新给更新提供新旧两方面的依据。 |

快速编码使新事件可以先以独立组合留下来。部分线索后来能通过**模式补全**唤起这组经历的其他成分，并带动相关的皮层表征重新活动。这样，每次快写下来的东西有机会多次进入缓慢的学习过程。新皮层的分布式表征会把一次改动传播到许多相近经验上，交错让这些经验能一起影响改动的范围。反复出现的关系逐渐进入一般知识，变化较大的特征则更多保留为情节差异。新经历因此能很快留下可用痕迹，而皮层原有知识的改变受多次经验约束。这项分工让新经验能改变共同知识，也支持原有规律的稳定性。这个过程使部分知识可在更多情境中使用，也是 CLS 对记忆巩固[^cls]的解释之一。

慢速整合的关键是新经验怎样进入已经学成的结构。CLS 的后续发展[^cls-update]强调已有**图式**的作用。图式是一套由多次经验形成、能组织新材料的关系。材料和图式吻合时，已经学过的关系可以直接支持新的联系，有些知识很快就能纳入其中。材料触及需要重组的关系时，交错比较让仍然成立的关系与新经验揭示的差别共同影响更新。

修订概念时，可以先查将要改变的关系在其他判断中起什么作用。很多推理若都依赖同一个关系，动这条关系就需要把相关证据、区别和后果重新摆在一起比较。若新经验只要求改变已有概括的适用范围，调整适用条件就可能同时容纳新例与仍然成立的旧例。若多类证据共同指向原关系本身需要修订，就要把依赖它的判断一并复查。两种修订的差别在于它们改动了认识中的哪些关系、又要求哪些其他关系跟着变。Rogers 和 McClelland 的语义认知模型[^rogers]展示了学习不同类型的关系怎样改变事例之间的相似性，从而改变后续推断。

## 快速权重中的同一更新问题

一些序列模型用快速权重矩阵 $W$ 储存随序列变化的关联。键 $k$ 读出 $Wk$，写入的目标为值向量 $v$。简单写法 $W\leftarrow W+vk^\top$ 会把新关联加到现有记忆上。键不正交时，一处写入也会改变其他键的读出。**Delta 规则**[^delta]先读出现有预测，只沿当前键写入残差

$$
W^+=W+\beta(v-Wk)k^\top
   =W(I-\beta kk^\top)+\beta vk^\top.
$$

对非零键 $k$ 取 $\beta=1/\lVert k\rVert^2$，这一步就是 Frobenius 范数下到约束 $Wk=v$ 的正交投影。它把当前键的读出改成 $v$，保持与 $k$ 正交的键的读出，有部分分量重叠的键也会受到影响。较慢训练得到的网络学习怎样从输入构造键和值，快速矩阵则随着序列在线更新。这给出了快速写入和慢速学习在同一个机器系统中怎样配合的具体例子。

## 七条结论

1. **容量足够时仍会发生灾难性遗忘。** 有共享解只说明旧任务和新任务可以一起做好。顺序训练使参数朝当前任务的解移动，重要的是这一步与旧约束的几何关系。比较同一个模型的顺序训练和联合训练，可以判断有共同解却走不到的情形。
2. **历史可见性决定旧要求怎样参与更新。** 交替投影把参数一次次拉回到新旧两组约束附近，回放在训练中恢复这项功能。重要的不只是取回多少历史，也包括回放有没有覆盖仍然有效的规律、条件和例外。
3. **泛化与干扰经由同一条共享通路发生。** 神经正切核描述一步改动怎样从一个样本传播到另一个样本。传播有益时能改善没见过的样本，传播到需要不同判断的地方则会产生干扰。学习需要形成合适的相似性，使知识在可以通用的地方传递。
4. **逐条隔离保护记录，共享结构支持跨事例推断。** 查找表可以精确守住每条记录，它得到的是已见输入上的答案。表征分离的价值在于分开相互冲突的更新，同时让规律仍能在适用范围内共享。保护旧能力也要看到它依赖的是哪些共同变化，高曲率方向和坐标轴并不总是重合。
5. **有限状态只能无损保留有限数量的独立信息。** 当精确答案的可能组合随任务数增长，每个独立细节都增加必须区分的历史。长期持续学习需要选择哪些细节确实要精确保留、哪些可以通过共同规律重建，以及何时可以再次使用外部记录。
6. **长期训练会改变下一次学习的可塑性。** 单元失活、权重增大和表征有效秩降低，可以与新任务学习能力下降一起出现。评估长期学习，要直接测量系统给定新材料和同样训练量后，还能形成多少有效的新能力。
7. **持续学习需要同时检验稳定性与可塑性。** 表征分离减少本来就应当分开的内容之间的干扰，交错回放使旧证据继续参与整合，持续再生维持下一次学习所需的特征和更新余地。互补学习系统揭示了人的这项能力怎样组织起来：海马先快速留下可分辨的经历，新皮层在历次经验约束下持续学习，回放把两种学习速度连在一起。

本附录展开正文[「持续学习怎样发生」](flow-and-time.zh-CN.md#持续学习怎样发生)的理论，并为[「外置记忆与事件痕迹」](flow-and-time.zh-CN.md#working-memory-and-revisitable-history)中分开保存记录、让旧经验重新参与修订、维持形成新区分的条件提供依据。[「两种练习的机会成本」](economic-personal-rsi.zh-CN.md#两种练习的机会成本)进一步把保持、迁移和更新联系到有限时间的分配：在模型能够可靠承担检索、推导与核验的条件下，优先练习可以迁移并接受修正的直觉与判断。

## 来源及主张范围

几何部分由顺序线性回归、神经正切核、弧余弦核和 Hessian 谱研究支撑；更新方法部分依据正交梯度下降、弹性权重巩固、生成式回放、持续反向传播和快速权重 Delta 规则；人类部分依据 CLS 原论及其后续发展、情境门控与语义认知研究，说明快慢学习、回放、图式整合和关系学习。

[^goldfarb]: Daniel Goldfarb、Itay Evron、Nir Weinberger、Daniel Soudry 与 Paul Hand，[The Joint Effect of Task Similarity and Overparameterization on Catastrophic Forgetting — An Analytical Model](https://proceedings.iclr.cc/paper_files/paper/2024/file/6cb00ce1a21a090a3dae04cebebd8341-Paper-Conference.pdf)，ICLR，2024。§§2.1–2.4，页 2–6。在可拟合的顺序线性回归中，说明任务相似性及参数冗余怎样共同影响遗忘。

[^ntk]: Arthur Jacot、Franck Gabriel 与 Clément Hongler，[Neural Tangent Kernel: Convergence and Generalization in Neural Networks](https://arxiv.org/abs/1806.07572)，NeurIPS，2018。会议版第 1、3–4 页定义神经正切核并讨论训练极限。

[^cho-saul]: Youngmin Cho 与 Lawrence K. Saul，[Kernel Methods for Deep Learning](https://proceedings.neurips.cc/paper_files/paper/2009/file/5751ec3e9a4feab575962e78e006250d-Paper.pdf)，NeurIPS，2009。§2 与弧余弦核定义，PDF 第 2–4 页，给出随机权重 ReLU 单元的共同激活几何。

[^ghorbani]: Behrooz Ghorbani、Shankar Krishnan 与 Ying Xiao，[An Investigation into Neural Net Optimization via Hessian Eigenvalue Density](https://proceedings.mlr.press/v97/ghorbani19b.html)，ICML，2019。会议版第 1–3、5–7 页考察 Hessian 谱估计及孤立的大特征值。

[^ogd]: Mehrdad Farajtabar、Navid Azizan、Alex Mott 与 Ang Li，[Orthogonal Gradient Descent for Continual Learning](https://proceedings.mlr.press/v108/farajtabar20a/farajtabar20a.pdf)，AISTATS，2020。第 2–4 页及算法 1 说明如何使用旧任务梯度约束新任务更新。

[^ewc]: James Kirkpatrick、Razvan Pascanu、Neil Rabinowitz、Joel Veness、Guillaume Desjardins、Andrei A. Rusu、Kieran Milan、John Quan、Tiago Ramalho、Agnieszka Grabska-Barwinska、Demis Hassabis、Claudia Clopath、Dharshan Kumaran 与 Raia Hadsell，[Overcoming catastrophic forgetting in neural networks](https://doi.org/10.1073/pnas.1611835114)，*Proceedings of the National Academy of Sciences* 114(13)，2017，页 3521–3526。作者完整稿 arXiv v2（2017 年 1 月 25 日），第 2–4 页介绍 EWC 方法及对角 Fisher 近似。

[^knoblauch]: Jeremias Knoblauch、Hisham Husain 与 Tom Diethe，[Optimal Continual Learning has Perfect Memory and is NP-hard](https://proceedings.mlr.press/v119/knoblauch20a.html)，ICML，2020。PMLR 正式版第 1–7 页摘要及理论分析讨论最优持续学习的复杂性与完美记忆结果。

[^flesch]: Timo Flesch、David G. Nagy、Andrew Saxe 与 Christopher Summerfield，[Modelling continual learning in humans with Hebbian context gating and exponentially decaying task signals](https://doi.org/10.1371/journal.pcbi.1010808)，*PLOS Computational Biology* 19(1)，2023，e1010808。图 4–5 展示模型怎样借助情境线索形成分离的任务表征，并减少顺序学习中的干扰。

[^replay]: Hanul Shin、Jung Kwon Lee、Jaehong Kim 与 Jiwon Kim，[Continual Learning with Deep Generative Replay](https://proceedings.neurips.cc/paper/2017/hash/0efbe98067c6c73dba1250d2beaa81f9-Abstract.html)，*Advances in Neural Information Processing Systems* 30，2017。§§2.2–3 与图 1 说明如何生成近似的旧经验并与新样本交错训练。

[^dohare]: Shibhansh Dohare、J. Fernando Hernandez-Garcia、Qingfeng Lan、Parash Rahman、A. Rupam Mahmood 与 Richard S. Sutton，[Loss of plasticity in deep continual learning](https://doi.org/10.1038/s41586-024-07711-7)，*Nature* 632，2024，页 768–774。图 1b–c 比较连续二分类任务中学习当前任务的表现及不同干预，图 2 在类增量学习实验中考察可塑性。扩展数据图 3 与方法节 “Understanding loss of plasticity” 讨论单元失活、权重规模和表征有效秩；方法节算法 1 说明低贡献单元的筛选与重置。

[^cls]: James L. McClelland、Bruce L. McNaughton 与 Randall C. O’Reilly，[Why There Are Complementary Learning Systems in the Hippocampus and Neocortex: Insights From the Successes and Failures of Connectionist Models of Learning and Memory](https://stanford.edu/~jlmcc/papers/McCMcNaughtonOReilly95.pdf)，*Psychological Review* 102(3)，1995，页 419–457。页 423–427 提出快速记录、模式分离与重现怎样支持渐进整合；页 432–433 及图 10 比较新配对对旧配对回忆的干扰，页 433–435 及图 11 对比集中与交错学习企鹅例外的结果。

[^cls-update]: Dharshan Kumaran、Demis Hassabis 与 James L. McClelland，[What Learning Systems Do Intelligent Agents Need? Complementary Learning Systems Theory Updated](https://doi.org/10.1016/j.tics.2016.05.004)，*Trends in Cognitive Sciences* 20(7)，2016，页 512–534。页 518–521 讨论清醒休息与睡眠中的回放怎样为交错整合提供机会；页 524–527 和专栏 8 讨论已有图式怎样支持更快的学习。

[^rogers]: Timothy T. Rogers 与 James L. McClelland，[Semantic Cognition: A Parallel Distributed Processing Approach](https://doi.org/10.7551/mitpress/6161.001.0001)，MIT Press，2004。页码来自作者出版前定稿（版权页标 2003 年）。第 2–3 章页 30–37、45–56 说明表征形成和归纳；第 7 章页 151–166、模拟 7.1–7.3，考察获得新关系怎样改变相似性判断及其后续推断。

[^delta]: Imanol Schlag、Kazuki Irie 与 Jürgen Schmidhuber，[Linear Transformers Are Secretly Fast Weight Programmers](https://proceedings.mlr.press/v139/schlag21a/schlag21a.pdf)，ICML，2021。会议版第 2–4 页说明快速权重写入及其与线性 Transformer 的关系。
