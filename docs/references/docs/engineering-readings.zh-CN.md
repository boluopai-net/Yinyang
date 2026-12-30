# 工程阅读

[English](engineering-readings.md) · [哲学阅读](philosophical-readings.zh-CN.md) · [心理阅读](psychological-readings.zh-CN.md)

工程使理解取得可运行、可观察、可修改的形式。本指引定位实现所需的概念与来源：
学习地图、命令行、版本历史、软件设计、算法、系统、数据工具和物理条件。
选择有助于实际工作的部分；[世界模型写作指南](../formation/world.zh-CN.md)说明结果怎样连接
预期协作。课程、文档和源仓库配有有用的教材与论文。

工具页帮助找到可用的工具和 Skills；这张阅读地图解释它们背后的概念、方法与实现。文档既支持学习，也可在实际工作中按需查阅。

**选择能接上自己起点的主线。**建议入口包括：程序设计读 CS 61A 与 Composing Programs，
算法读普林斯顿课程与 Algorithms，系统读 CS:APP，计算理论读 MIT 与 Sipser，
再按需深入 Arora–Barak。可以按当前兴趣与问题选择。
课程提供讲授、作业与项目，教材展开连贯概念，文档说明具体接口。链接包含课程讲义、开放教材和出版社书目。

## 先找到地图，再做出一个可用环境

| 材料 | 从哪里开始 |
| --- | --- |
| [CS 自学指南](https://csdiy.wiki/) · [源仓库](https://github.com/PKUFlyingPig/cs-self-learning) | PKUFlyingPig 发起的开放自学地图。先读使用指南，再按已有基础选程序设计、数学、算法、系统等课程。 |
| 清华大学计算机系学生科协：[SAST skill docs](https://docs.net9.org/) | 中文技能引导文档。按具体需要进入问题解决、Git、Linux、编辑器、编程语言与开发框架；适合连接基础课程和实际工作。 |
| [MIT Missing Semester 2026](https://missing.csail.mit.edu/) | 从 shell、命令行环境和开发工作流进入，跟随课程当期讲义做小练习。已有版本通过网站的历年入口查阅。 |
| William Shotts，[The Linux Command Line](https://linuxcommand.org/tlcl.php) | 作者提供的开放书籍。学习文件、权限、进程、管道、重定向与脚本。macOS 和 Linux 共享部分 Unix 概念，具体命令选项与系统管理仍要查看目标系统文档。 |
| [Vim 官方文档](https://www.vim.org/docs.php) · [Vim 用户手册](https://vimhelp.org/usr_toc.txt.html) | 先用 `vimtutor` 理解模式、移动与编辑，再按用户手册学习组合命令、搜索与替换；具体选项查 `:help`。它是编辑工具的学习入口，可以与自己的编辑器选择并存。 |

一个合适的起点是让模型协助建立小项目，自己看懂它的输入、输出、文件和运行结果；遇到不理解的概念，沿这些入口补读。工程阅读可以与正在做的事交错发生。

阅读的深度取决于它需要帮助本人形成什么能力。为了学会实现，本人需要亲自实现软件的机会；为了学会判断程序行为或决定界面需求，则可以借助模型完成并核验的实现来练习。[经济篇](economic-personal-rsi.zh-CN.md#摊销怎样颠倒个人培养推理能力的轻重次序)把这种选择接到取得能力的成本、本人熟练掌握它的收益与时间、注意力的其他用途。值得保有的基础概念包括能够借此理解结果、识别关键错误并将结果接回真实使用的知识。

## Git 与 GitHub：让作品和修改能够接续

| 材料 | 解决的问题 |
| --- | --- |
| Chacon 与 Straub，[Pro Git，第二版](https://git-scm.com/book/zh/v2) | 第 1–3 章理解仓库、提交、分支与合并；需要解释历史结构时读第 10 章。Git 是版本控制系统。 |
| [GitHub 入门文档](https://docs.github.com/en/get-started) | 仓库页面、协作和托管的入口；GitHub 是围绕 Git 的平台，两者各有职责。 |
| [GitHub Pull Requests 文档](https://docs.github.com/en/pull-requests) | 比较修改、提出评审、处理分支与合并。包含变更的理由、结果与操作说明。 |

[Git 术语表](https://git-scm.com/docs/gitglossary)中的提交、父提交与有向无环图说明了一个容易混淆的关系。人可以反复回到同一份描述，修改其中规定的修订方法。每一次修改形成的新提交仍有它自己的前后关系。[递归改进](literary-recursive-improvement.zh-CN.md)所说的递归发生在方法以自身为对象时。[生活轨迹的形成](flow-and-time.zh-CN.md)则追问，除了版本之间的关系，还需要什么记录才能理解当时为什么这样改。

## 软件设计与计算机系统

### 程序设计与抽象：CS 61A 和 SICP

**CS 61A 是这里的基础入口。**它帮助理解程序如何由函数、数据与解释过程构成；后面的软件构造关注怎样把已有编程能力组织成可靠的软件。

| 课程与教材 | 内容与用途 |
| --- | --- |
| Berkeley [CS 61A](https://cs61a.org/) · John DeNero，[Composing Programs](https://www.composingprograms.com/) | 课程与在线教材配对。从函数、高阶函数、递归与数据抽象，进入对象、解释器和不同编程方式。配合课程的小练习与项目，看清程序的行为和抽象边界。 |
| Abelson 与 Sussman，[SICP 第二版](https://mitpress.mit.edu/9780262510875/structure-and-interpretation-of-computer-programs/) · [MIT 提供的全文 PDF](https://web.mit.edu/6.001/6.037/sicp.pdf) | 用 Scheme 展开过程与数据抽象、状态、解释器和求值。它是 CS 61A 思想背景的重要原典，可以在 Composing Programs 之外深入阅读。 |
| [SICP JavaScript 改写与 Scheme 对照版](https://sicp.sourceacademy.org/) | 对照 Scheme 原版与 JavaScript 改写版；站点也链接到可交互阅读与求值的 Interactive SICP JS。选择语言时看已有经验和想理解的问题；版本之间有对应关系，也有实现差异。 |

### 软件构造与设计

| 课程、讲义与参考书 | 内容与用途 |
| --- | --- |
| John Ousterhout，[A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) | 作者书目与课程材料。围绕复杂性、模块、接口和信息隐藏理解软件设计。「哲学」在书名中指设计思想，这里按软件工程用途收录。 |
| [MIT 6.031 Software Construction（2021）](https://web.mit.edu/6.031/www/sp21/) · 同页逐讲阅读 | 在编程基础之后学习规格、测试、抽象数据类型与并发，把「代码能运行」发展为有明确行为契约的软件。这里以课程自带讲义配套；Ousterhout 的书是相邻的设计阅读。 |

### 从程序看到机器、操作系统与网络

| 课程与教材 | 内容与用途 |
| --- | --- |
| CMU [15-213 Introduction to Computer Systems](https://www.cs.cmu.edu/~213/) · Bryant 与 O’Hallaron，[Computer Systems: A Programmer’s Perspective，第 3 版](https://csapp.cs.cmu.edu/3e/home.html) | 即 CS:APP／深入理解计算机系统。从程序员的视角理解数据表示、机器代码、内存层次、链接、进程、虚拟内存与系统 I/O。作者站另有实验与学生资源。 |
| Arpaci-Dusseau 与 Arpaci-Dusseau，[Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | 作者开放教材及项目。从虚拟化、并发与持久化理解操作系统；可以配合系统课程按章节阅读。 |
| MIT [6.1810 Operating System Engineering（2025）](https://pdos.csail.mit.edu/6.1810/2025/) · [同年 xv6 教材与源码入口](https://pdos.csail.mit.edu/6.828/2025/xv6.html) | 通过一个小型 RISC-V 操作系统连接文字、实现与实验。教材和实验需要匹配课程年份与源码版本。 |

## 算法、计算与复杂性

### 算法：从普林斯顿课程与教材开始

| 课程与教材 | 内容与用途 |
| --- | --- |
| Princeton [Algorithms, Part I](https://www.coursera.org/learn/algorithms-part1) 与 [Part II](https://www.coursera.org/learn/algorithms-part2) · Sedgewick 与 Wayne，[Algorithms，第 4 版](https://algs4.cs.princeton.edu/home/) | 主入口。课程与教材围绕排序、查找、图、字符串等数据结构与算法展开；教材配套站提供代码、练习、讲义及课程链接。注意课程主要使用 Java。 |
| Berkeley [CS170](https://cs170.org/) · Dasgupta、Papadimitriou 与 Vazirani，[Algorithms（DPV）作者材料](https://cseweb.ucsd.edu/~dasgupta/book/index.html) | 进一步学习算法设计、正确性与复杂度论证，按问题进入分治、贪心、动态规划、线性规划和归约。这是另一部同名的 Algorithms。 |
| MIT [6.006 Introduction to Algorithms（2020）](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) · CLRS，[Introduction to Algorithms，第 3 版](https://mitpress.mit.edu/9780262033848/introduction-to-algorithms/) | 课程有独立讲义，并把 CLRS 第三版列为补充参考；可用于补强数学建模、数据结构、正确性与渐近分析。另有[第 4 版](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)，使用时核对章节和题号。 |
| Jeff Erickson，[Algorithms](https://jeffe.cs.illinois.edu/teaching/algorithms/) | 作者开放教材、讲义与习题。理解递归、动态规划、贪心与图算法，练习说明正确性和成本。 |

### 计算理论：MIT、Sipser，再到 Arora–Barak

| 课程与教材 | 内容与用途 |
| --- | --- |
| MIT [18.404J Theory of Computation（2020）](https://ocw.mit.edu/courses/18-404j-theory-of-computation-fall-2020/) · Michael Sipser，[Introduction to the Theory of Computation，第 3 版](https://math.mit.edu/~sipser/book.html) | 基础主线。课程提供讲授和习题，教材从自动机、可计算性进入复杂性；书的作者页面提供版本说明与勘误。使用习题时按课程所用版本核对题号。 |
| MIT [6.045J Automata, Computability, and Complexity（2011）](https://ocw.mit.edu/courses/6-045j-automata-computability-and-complexity-spring-2011/) · 课程讲义与教材说明 | 同一基础领域的另一套课程组织，适合按主题补读。 |
| Sanjeev Arora 与 Boaz Barak，[Computational Complexity: A Modern Approach](https://theory.cs.princeton.edu/complexity/) | 进阶主线。已有计算模型、归约与基本复杂性类基础后，再深入复杂性类、随机性、交互证明与下界等问题。作者页面提供公开草稿和配套材料；草稿与出版版应分别标识。 |
| Boaz Barak，[Introduction to Theoretical Computer Science](https://introtcs.org/public/index.html) | 开放教材。从计算模型、可计算性和效率进入复杂性问题。区分做不到、计算代价高和现有程序尚未实现。 |

算法和复杂性分析回答形式条件下的性质；实际系统还受数据、实现和机器资源影响。实际速度测量与渐近复杂度分析提供两种观察尺度。

### 本文集相关比较的原始来源

| 来源 | 与文章的关系 |
| --- | --- |
| A. M. Turing（1936），[On Computable Numbers, with an Application to the Entscheidungsproblem](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf)，尤其第 6 节 | 通用机器为[从个人哲学到工作模型](metaphor-and-self-revision.zh-CN.md)中的解释器类比提供形式参照。 |
| Thomas R. Gruber（1993），[A Translation Approach to Portable Ontology Specifications](https://tomgruber.org/writing/ontolingua-kaj-1993.pdf)，第 1–2 节 | 知识表示中的对象、关系与共享概念化。可对照[借火与创造能力的培养](borrowing-fire.zh-CN.md)发展的工程本体阅读；后者进一步提出自己的解释。 |
| Donald E. Knuth，[Literate Programming](https://www-cs-faculty.stanford.edu/~knuth/lp.html) | 把解释与程序代码组织在一起的既有实践。比较它的技术用途与本文集更广义的文学自然语言编程。 |

Knuth 的文学式编程从人理解程序的次序组织源文，将程序片段及其相互关系保留在富于解释的叙述里，再经处理产生可供编译的程序和可供阅读的文档。[用文学式编程写出个人哲学](literary-programming.zh-CN.md)沿描述与实现的关系进一步追问，自然语言写成的哲学怎样借模型参与软件与环境的构造，实际运行的后果又怎样返回原来的描述。这项延伸所依据的，是模型和实现环境在现实中能够承担的解释及核验工作。

### 容纳不一致的知识表示

Bienvenu 与 Bourgaux 的[《Querying and Repairing Inconsistent Prioritized Knowledge Bases》，第 2–3 节](https://arxiv.org/html/2003.05746v5#S3)，以本体中的约束和可能相互冲突的断言为出发点。修复以极大一致的断言集保留信息，优先关系进一步决定采用哪些修复。给定采用的修复族以后，查询可以要求某个修复蕴涵答案（Brave）、每个修复都蕴涵答案（AR），也可以要求共同的断言蕴涵答案（IAR）。选择修复族和选择答案的接受方式因而是两个不同的形式决定。Bienvenu 与 Rosati（2013）的[Tractable Approximations of Consistent Query Answering for Robust Ontology-Based Data Access](https://ijcai.org/proceedings/2013/121)又从有界的支撑和击败集考察查询的近似语义及复杂性。

[容纳不一致语义](inconsistency-tolerant-semantics.zh-CN.md)说明作者论文对这些框架的扩展及比较结果；[推理篇](reasoning.zh-CN.md#来源候选与当前工作区)和[偏好篇](preference-harness.zh-CN.md)则借这些区别说明共同探究中根据的选择与结论的评价。形式结论依赖明确的知识库、约束、优先关系及蕴涵规则；日常推理还要考察用哪些概念辨认冲突、材料怎样取得以及什么理由支持一项优先关系。

## 自改进研究

| 文档或论文 | 内容 |
| --- | --- |
| 冯·诺伊曼著、Burks 编（1966），[Theory of Self-Reproducing Automata](https://fab.cba.mit.edu/classes/862.16/notes/computation/vonNeumann-1966.pdf)，第五讲，第75—87页 | 部件与环境、A/B/C 构造和复制、D 与可遗传变化，以及继续构造的复杂性阈值。 |
| Kleene（1938），[On Notation for Ordinal Numbers](https://doi.org/10.2307/2267778)，§2；Moschovakis（2010），[Kleene’s Amazing Second Recursion Theorem](https://www.math.ucla.edu/~ynm/papers/1602-002-1.pdf)，第190—193页 | 有效自指：程序怎样在构造中使用自己的索引或描述。 |
| Schmidhuber，[Gödel Machines，第5版](https://arxiv.org/abs/cs/0309048v5)，§§4.1、4.3、6.1 | 证明引导的自改进、对改进程序的修改，以及继续搜索的机会成本。 |
| Zhang、Yuan 与 Zhang（2026），[Self-Referential Introspection in Large Language Models，第2版](https://arxiv.org/abs/2607.04277v2)，§§3.3—3.4与附录A—C | 自描述、模拟、评价、修改和所提出的自省阈值；将形式前提与耦合系统中的解释比较。 |
| Yampolskiy（2015），[From Seed AI to Technological Singularity via Recursively Self-Improving Software](https://arxiv.org/abs/1502.06512)，§§1—2 | 区分自修改、表现改善与产生后续改进的能力改善。 |
| [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954v3) | 以经验评估开展自改进，与证明引导的哥德尔机方案比较。 |
| Bienvenu 与 Bourgaux，[修复与查询语义，§3](https://arxiv.org/html/2003.05746v5#S3) | [语义附录](inconsistency-tolerant-semantics.zh-CN.md)展开这些形式来源，偏好论述连接情境中的选择，RSI 专章进一步考察选择和评价本身怎样改变。 |

[RSI 专章的来源说明](literary-recursive-improvement.zh-CN.md#来源及其贡献)把这些阅读接到身体、
描述与解释器的论证。沿构造考察后继取得什么、怎样继续评价和修改自身，
再比较形式保证与人—模型安排能够取得的实践根据。

### 自指、构造与改进的延续

冯·诺伊曼的构造同时处理描述的两种作用：构造者解释描述并形成机器，复制者则按符号复制描述，使后继也具备关于自身构造的资料。Kleene 的第二递归定理给出一种有效自指的形式根据，在适当的可计算函数编号体系中，使程序使用关于自身编号的构造成为可能。阅读时可联系两项工作所处理的不同对象，一项涉及部件、环境与后继组织，另一项涉及程序的可计算构造。

施密德胡贝的哥德尔机以形式证明来选择怎样改写整个系统。证明搜索本身是可改写的程序，评价修改也包括继续搜索的机会成本。其保证依赖指定的公理、效用及证明条件。Zhang、Yuan 与 Zhang 对自指式自省的研究把重点放在系统读取描述、模拟、评价与修改自身的能力上，并在 §3.4.3 以有条件的猜想讨论自省的临界阈值。由此可以进一步问，这些能力能否在自修改后继续生效，而一次局部修改是否改善这些能力，又需要哪种证据。[YY-08](core-views.zh-CN.md#yy-08)与[文学递归改进专章](literary-recursive-improvement.zh-CN.md)把这项问题发展到人、模型和解释运行环境的接续；方法在现实中的改进要考察后继活动实际取得的能力与结果。

## 持续学习的工程机制

[持续学习附录](continual-learning.zh-CN.md)从顺序训练的几何关系说明灾难性遗忘：即使有能够同时完成新旧任务的参数，单独使用新任务训练也会沿它的梯度改变旧预测。表征共享为知识泛化提供通路，也可能使新任务的更新干扰旧任务。以下原始研究帮助理解这种取舍及相应的学习安排。

- Goldfarb 等（2024），[The Joint Effect of Task Similarity and Overparameterization on Catastrophic Forgetting — An Analytical Model](https://proceedings.iclr.cc/paper_files/paper/2024/file/6cb00ce1a21a090a3dae04cebebd8341-Paper-Conference.pdf)，§§2.1–2.4。在两任务顺序线性回归的设定下，任务相似性和参数冗余共同决定预期遗忘的程度。在高度过参数化的条件下，居中的任务相似性可能导致最大的遗忘，接近插值阈值时则有另一种关系。Jacot、Gabriel 与 Hongler（2018）的[神经正切核](https://arxiv.org/abs/1806.07572)给出了用输出关于参数的梯度内积分析神经网络训练的工具。附录借核的耦合说明更新如何在输入之间传播，一步更新的推导是局部近似。
- Farajtabar 等（2020），[Orthogonal Gradient Descent for Continual Learning](https://proceedings.mlr.press/v108/farajtabar20a/farajtabar20a.pdf)，以旧任务的输出梯度划定更新上的限制，使新的梯度投影到对旧输出的一阶影响较小的方向。Kirkpatrick 等（2017）的[弹性权重巩固](https://doi.org/10.1073/pnas.1611835114)则通过参数重要性的近似来惩罚对旧参数的偏离。附录对照完整曲率和只保存对角信息的情形，说明保留共同工作的参数关系与保留各参数独立信息的差别。随着旧约束占用更多方向，严格保护旧输出会减少更新的自由度。
- Shin 等（2017），[Continual Learning with Deep Generative Replay](https://proceedings.neurips.cc/paper/2017/hash/0efbe98067c6c73dba1250d2beaa81f9-Abstract.html)，把生成的旧任务样本与新数据一起用于训练，使先前的经验继续约束新的更新。其效果受生成材料再现原分布的能力影响。Knoblauch、Husain 与 Diethe（2020），[Optimal Continual Learning has Perfect Memory and is NP-hard](https://proceedings.mlr.press/v119/knoblauch20a.html)，在其形式框架下说明寻找最优持续学习解的计算困难与保留充分旧信息的要求。附录由此区分共同解是否存在、能否找到以及以后能否准确查回旧信息。
- Dohare 等（2024），[Loss of plasticity in deep continual learning](https://doi.org/10.1038/s41586-024-07711-7)，考察网络经历连续任务后学习新任务的能力。研究中观察到长期训练伴随可塑性丧失，持续反向传播通过逐渐重新初始化少量低贡献单元来维持网络可用的表征。这提供了独立于旧任务遗忘的评价问题：网络还能否在此后相当的训练量下学到新的知识。其经验结论受训练任务、网络结构和算法条件约束。

[思考流](flow-and-time.zh-CN.md#持续学习怎样发生)和[YY-10](core-views.zh-CN.md#yy-10)将表征分离、交错回放、持续再生三个功能关系发展到共同学习中。环境使可归属的记录能够查回，模型负责比较新旧材料并修订综合解释，本人在实际参与中形成和更新能够迁移的判断。关于人的学习机制及学习所得的研究，另见[心理阅读中的互补学习系统](psychological-readings.zh-CN.md#互补学习系统与语义认知)。

## 物理条件、测量与反馈

[Åström 与 Murray 的《反馈系统》§1.4](https://www.cds.caltech.edu/~murray/books/AM08/pdf/cds101-complete_20Sep07.pdf)
展开反馈对扰动的作用、正反馈与稳定问题。[阴阳的反馈论述](yinyang-and-taiji.zh-CN.md#转动与纠偏反馈)
借它说明放大与纠偏的设计理由，再由角色中介与贡献保存的论证说明辩证返回。阅读时分别追踪
回路作用的方向、支持它的实际根据，以及这种返回怎样进入下一次活动。

对于工程中的反馈回路，先明确相关变量、条件、观察和返回行动的效果，再判断它的反馈作用。[认知分工与负反馈](cognitive-complexity.zh-CN.md#为自己设计负反馈)把问题展开到人和模型的安排。在这里，双方还可以修订所测量的对象、取得证据的方式、各自承担的工作以及目标本身，再用后续生活中的实际效果考察这些改变。控制理论提供反馈作用的区分，这些更广泛的修订则需要各自的根据。

Ashby（1956），[An Introduction to Cybernetics](https://ashby.info/Ashby-Introduction-to-Cybernetics.pdf)，第四章尤其第 4/11 节，从动态系统中的耦合关系理解反馈。两个系统相互影响时，需要把双方的状态及其变化规则一起纳入考察，才能说明共同活动怎样演变。[具身实验哲学](embodied-experimental-philosophy.zh-CN.md)借这种关系进一步考察人、模型与共同环境如何参与彼此的改变；实践中的状态、变化方向和评价条件都须根据各自的材料与实际结果确定。

[经济现实中的个人 RSI](economic-personal-rsi.zh-CN.md)还用以下来源连接能力、资源和变化的条件：

| 来源 | 工程与社会经济问题 |
| --- | --- |
| Perdomo 等（2020），[Performative Prediction](https://proceedings.mlr.press/v119/perdomo20a.html) | 部署怎样改变目标分布，反复训练在什么条件下能够稳定？ |
| Levy 与 Calvert（2021），[脑计算与通信的能耗研究](https://pubmed.ncbi.nlm.nih.gov/33906943/) | 哪些代谢成本属于计算、通信及其他活动，能耗比较实际测量什么？ |
| Autor（2015），[Why Are There Still So Many Jobs?](https://shapingwork.mit.edu/research/why-are-there-still-so-many-jobs-the-history-and-future-of-workplace-automation/) | 工作自动化中的任务替代、互补贡献与需求怎样相互作用？ |

涉及感知、表征、控制和使用界面的成本时，继续读[心理研究指南](psychological-readings.zh-CN.md#认知表征与努力)。
其中的人机交互与生成式 AI 研究把实现接到实际参与。

工程实现发生在物质世界中：程序要在机器上运行，测量需要设备和时间，界面也要进入人的感知与行动。能量、延迟、误差和身体条件共同影响实际使用。

[费曼物理学讲义](https://www.feynmanlectures.caltech.edu/)提供物理概念的开放在线阅读：第一卷侧重力学、辐射和热，第二卷侧重电磁与物质，第三卷讨论量子力学。各卷提供相应主题的概念、推导与例子。

物理学研究规律，工程在这些条件下设计与实现。
[哲学、心理与工程的三位一体](local-source-and-website.zh-CN.md)展开它们与哲学、心理的联系。

## 语言模型、检索与数据工具

这里收录语言模型、数据库与检索系统的教材、课程和官方工具入口。

| 教材或课程 | 内容 |
| --- | --- |
| Jurafsky 与 Martin，[Speech and Language Processing，第 3 版在线草稿](https://web.stanford.edu/~jurafsky/slp3/) | 自然语言处理与语言模型教材，涵盖词元、嵌入、上下文、信息抽取、时间、话语和检索。官网提供全文与课件；2026-08-19 版的 Agents 章仍未完成。 |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit1/introduction) | 在线课程，介绍模型、消息、工具及行动后的观察。 |
| [Agent Skills 概览](https://agentskills.io/home) · [规范](https://agentskills.io/specification) | 用于组织指令、脚本和参考资源的开放格式。 |

| 工具或项目 | 一般用途与官方入口 |
| --- | --- |
| [SQLite](https://www.sqlite.org/docs.html) | 嵌入式关系数据库，提供 SQL 查询与事务。 |
| [sqlite-utils](https://sqlite-utils.datasette.io/) · [Datasette](https://datasette.io/) | 前者提供 SQLite 数据导入与操作的命令行／Python 接口；后者提供数据库浏览、查询与 JSON 接口。 |
| [PostgreSQL](https://www.postgresql.org/docs/) · [pgvector](https://github.com/pgvector/pgvector) | 关系数据库及向量相似度检索扩展。 |
| [Hindsight](https://github.com/hindsightai/hindsight) | Agent 记忆系统，提供保留、检索、可修订的 Observations 与按问题定义的 Mental Models／Knowledge Pages。阴阳的[原生形成方法](../hindsight.zh-CN.md)把这些能力接到可读的 Personal 文章与相互协调的工作答案。 |
| [Graphiti](https://github.com/getzep/graphiti) | 面向 Agent 的时序知识图谱。 |
| [Mem0](https://github.com/mem0ai/mem0) | 为 Agent 与应用提供持久记忆的组件。 |
| [Letta](https://github.com/letta-ai/letta) | 带有持久状态和记忆管理的 Agent 平台。 |

具体能力和运行条件见各项目文档。

### 模型的言说、解释和运行效果

Turpin 等（2023），[Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract.html)，研究提示中影响答案的因素怎样可能被模型给出的解释遗漏。因而，即使解释具有完整的论证形式，也还需要其他证据来辨认它实际依据的条件。这项研究检验的是特定提示安排下的模型表现，其结果为评价解释的忠实性提出问题。

Bonomo（2026）的三篇预印本依次以[《控制论无意识》](https://www.preprints.org/manuscript/202606.1503)中的话语位置组织模型的工作、在[《机器的倾听》](https://www.preprints.org/manuscript/202606.1658)中处理修订反复产生的影响，并在[《谁倾听那个倾听的装置？》](https://www.preprints.org/manuscript/202606.1803)中将事后的回读、运行观察和记忆连接起来。这组材料属于同一项理论与架构研究计划。[人的分析与模型言说](psychoanalytic-prompts.zh-CN.md)与[YY-06](core-views.zh-CN.md#yy-06)把言说的位置、模型的解释以及执行的改变接到人机合作；这项实践还必须根据实际记录与重新运行的差异来检验。

[Python 函数式编程指南中关于副作用的讨论](https://docs.python.org/3/howto/functional.html#functional-programming)提供了这项检验的技术区分。程序可以沿调用关系返回值，也可以通过运行改变状态，而状态的改变又能影响随后调用的条件。判断同一项规定是否依然支配工作，要考察程序如何执行以及产生了哪些实际效果。修订解释、修订程序和了解生成某次回答的原因，各有相应的证据要求。
