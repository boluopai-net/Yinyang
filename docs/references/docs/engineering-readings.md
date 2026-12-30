# Engineering readings

[中文](engineering-readings.zh-CN.md) · [Philosophical readings](philosophical-readings.md) · [Psychological readings](psychological-readings.md)

Engineering gives an understanding a form that can run, be observed, and be
changed. Use this guide for the concepts and sources needed by that realization:
learning maps, command lines, version history, software design, algorithms,
systems, data tools, and physical conditions. Choose the part that helps the
actual work; [World Model writing guide](../formation/world.md) explains how its
result connects to the intended collaboration. Courses, documentation, and
source repositories are accompanied by useful textbooks and papers.

Tool pages locate usable tools and Skills; this reading map explains their concepts, methods, and implementation. Documentation can support both learning and reference during actual work.

**Choose a main thread that connects with your starting point.** Suggested
entrances are CS 61A and Composing Programs for programming, Princeton's courses
and Algorithms for algorithms, CS:APP for systems, and MIT and Sipser for
computation theory, with Arora–Barak for further depth. Choose among them according to current interests and questions. Courses offer
teaching, assignments, and projects; books develop connected concepts;
documentation references particular interfaces. Links include course notes, open textbooks, and publisher records.

## Find the map and build a usable environment

| Material | Where to begin |
| --- | --- |
| [CS DIY](https://csdiy.wiki/) · [source repository](https://github.com/PKUFlyingPig/cs-self-learning) | An open self-study map initiated by PKUFlyingPig. Read its usage guide, then select programming, mathematics, algorithms, or systems courses from your existing foundation. |
| Tsinghua's computer-science student association: [SAST skill docs](https://docs.net9.org/) | Chinese introductory skill documentation. Follow the immediate need into problem solving, Git, Linux, editors, languages, and development frameworks, connecting foundational courses with actual work. |
| [MIT Missing Semester 2026](https://missing.csail.mit.edu/) | Begin with the shell, command-line environment, and development workflows, using the current course's notes and small exercises. Earlier offerings remain available through the site's archive; keep each year's lesson sequence distinct. |
| William Shotts, [The Linux Command Line](https://linuxcommand.org/tlcl.php) | The author's open books introduce files, permissions, processes, pipes, redirection, and scripts. macOS and Linux share some Unix concepts, but command options and system administration require the target system's documentation. |
| [Official Vim documentation](https://www.vim.org/docs.php) · [Vim user manual](https://vimhelp.org/usr_toc.txt.html) | Begin with `vimtutor` for modes, movement, and editing, then use the manual for command composition, searching, and substitution; consult `:help` for particular options. This learning entrance can coexist with your own editor choice. |

A useful beginning is a small project built with model assistance whose inputs, outputs, files, and results you can understand. Follow these entrances when a concept becomes unclear. Engineering reading can interleave with the work already underway.

Choose the depth of study according to what the reading must enable. Learning to implement requires occasions to implement software yourself. Learning to judge a program's behavior or decide an interface's requirements can draw on a verified implementation produced with model assistance. The [economic essay](economic-personal-rsi.md#how-amortization-reverses-the-priorities-of-personal-cultivation) connects this choice to the cost of obtaining a capability, the benefit of personal proficiency, and competing uses of time and attention. Retain the concepts that allow you to understand, detect consequential errors, and reconnect the result with actual use.

## Git and GitHub: continuing a work through its changes

| Material | What it addresses |
| --- | --- |
| Chacon and Straub, [Pro Git, second edition](https://git-scm.com/book/en/v2) | Chapters 1–3 introduce repositories, commits, branches, and merges; chapter 10 explains the structure beneath history. Git is the version-control system. |
| [GitHub getting-started documentation](https://docs.github.com/en/get-started) | An entrance to repository pages, collaboration, and hosting. GitHub is a platform built around Git; the two have distinct responsibilities. |
| [GitHub Pull Requests documentation](https://docs.github.com/en/pull-requests) | Compare changes, request reviews, and handle branches and merges. Read the reasons and outcomes of a change, as well as the interface operations. |

The commits, parent commits, and directed acyclic graph described in the [Git glossary](https://git-scm.com/docs/gitglossary) clarify a relationship that is easy to confuse. A person can return repeatedly to the same description and revise the method of revision it prescribes. Each new commit formed by a revision still has its own before-and-after relationships. The recursion discussed in [Recursive improvement](literary-recursive-improvement.md) occurs when a method takes itself as its object. [The formation of a life trajectory](flow-and-time.md) asks what records, beyond relations between versions, are needed to understand why a change was made at the time.

## Software design and computer systems

### Programming and abstraction: CS 61A and SICP

**CS 61A is the foundational entrance here.** It develops an understanding of programs through functions, data, and interpretation. Software construction then organizes existing programming ability into reliable software.

| Course and book | Content and purpose |
| --- | --- |
| Berkeley [CS 61A](https://cs61a.org/) · John DeNero, [Composing Programs](https://www.composingprograms.com/) | A course paired with its online text. From functions, higher-order functions, recursion, and data abstraction, proceed to objects, interpreters, and different programming approaches. Small exercises and projects make behavior and abstraction boundaries concrete. |
| Abelson and Sussman, [SICP, second edition](https://mitpress.mit.edu/9780262510875/structure-and-interpretation-of-computer-programs/) · [full PDF hosted by MIT](https://web.mit.edu/6.001/6.037/sicp.pdf) | Develop procedural and data abstraction, state, interpreters, and evaluation through Scheme. This original work is an important intellectual background for CS 61A and a deeper reading beyond Composing Programs. |
| [SICP JavaScript adaptation / Comparison Edition](https://sicp.sourceacademy.org/) | Compare the Scheme original with its JavaScript adaptation; the site also links to Interactive SICP JS for reading and evaluation. Choose according to existing language experience and the question; the versions correspond while differing in implementation. |

### Software construction and design

| Courses, notes, and reference books | Content and purpose |
| --- | --- |
| John Ousterhout, [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) | Author's book and course resources. Study complexity, modules, interfaces, and information hiding. “Philosophy” names design thinking in the title; this map locates the book by its software-engineering purpose. |
| [MIT 6.031 Software Construction (2021)](https://web.mit.edu/6.031/www/sp21/) · readings listed on the course page | After programming foundations, study specifications, testing, abstract data types, and concurrency to develop working code into software with explicit behavioral contracts. Its own notes are the paired reading; Ousterhout is adjacent design reading. |

### From programs to machines, operating systems, and networks

| Course and book | Content and purpose |
| --- | --- |
| CMU [15-213 Introduction to Computer Systems](https://www.cs.cmu.edu/~213/) · Bryant and O’Hallaron, [Computer Systems: A Programmer’s Perspective, 3rd edition](https://csapp.cs.cmu.edu/3e/home.html) | CS:APP introduces data representations, machine code, the memory hierarchy, linking, processes, virtual memory, and system I/O from a programmer's perspective. The authors' site also provides labs and student resources. |
| Arpaci-Dusseau and Arpaci-Dusseau, [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | The authors' open textbook and projects. Understand operating systems through virtualization, concurrency, and persistence, selecting chapters alongside a systems course. |
| MIT [6.1810 Operating System Engineering (2025)](https://pdos.csail.mit.edu/6.1810/2025/) · [the same year's xv6 text and source entrance](https://pdos.csail.mit.edu/6.828/2025/xv6.html) | Connect text, implementation, and labs through a small RISC-V operating system. Match the text and labs to the course year and source version. |

## Algorithms, computation, and complexity

### Algorithms: begin with Princeton's courses and textbook

| Course and book | Content and purpose |
| --- | --- |
| Princeton [Algorithms, Part I](https://www.coursera.org/learn/algorithms-part1) and [Part II](https://www.coursera.org/learn/algorithms-part2) · Sedgewick and Wayne, [Algorithms, 4th edition](https://algs4.cs.princeton.edu/home/) | The principal entrance. Courses and book develop sorting, searching, graphs, strings, and their data structures. The companion site supplies code, exercises, notes, and course links. The courses primarily use Java. |
| Berkeley [CS170](https://cs170.org/) · Dasgupta, Papadimitriou, and Vazirani, [Algorithms (DPV), author resources](https://cseweb.ucsd.edu/~dasgupta/book/index.html) | Deepen algorithm design, correctness, and complexity arguments through divide-and-conquer, greedy methods, dynamic programming, linear programming, and reductions. This is a different Algorithms from the Princeton textbook. |
| MIT [6.006 Introduction to Algorithms (2020)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) · CLRS, [Introduction to Algorithms, 3rd edition](https://mitpress.mit.edu/9780262033848/introduction-to-algorithms/) | The course supplies its own notes and lists CLRS's third edition as supplementary reading. Use it to strengthen mathematical modeling, data structures, correctness, and asymptotic analysis. A [4th edition](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/) is also available; match chapter and exercise numbers when using it. |
| Jeff Erickson, [Algorithms](https://jeffe.cs.illinois.edu/teaching/algorithms/) | Author's open textbook, notes, and exercises. Study recursion, dynamic programming, greedy methods, and graph algorithms, including correctness and cost. |

### Computation theory: MIT and Sipser, then Arora–Barak

| Course and book | Content and purpose |
| --- | --- |
| MIT [18.404J Theory of Computation (2020)](https://ocw.mit.edu/courses/18-404j-theory-of-computation-fall-2020/) · Michael Sipser, [Introduction to the Theory of Computation, 3rd edition](https://math.mit.edu/~sipser/book.html) | The foundational thread. The course offers lectures and exercises; the book moves from automata and computability into complexity. The author's book page provides edition information and errata. Match exercise numbers to the edition used by the course. |
| MIT [6.045J Automata, Computability, and Complexity (2011)](https://ocw.mit.edu/courses/6-045j-automata-computability-and-complexity-spring-2011/) · course notes and textbook information | Another organization of the foundational field, useful for supplementary topic reading. |
| Sanjeev Arora and Boaz Barak, [Computational Complexity: A Modern Approach](https://theory.cs.princeton.edu/complexity/) | The advanced thread. With a foundation in computational models, reductions, and basic complexity classes, investigate classes, randomness, interactive proofs, and lower bounds. The authors provide a public draft and companion resources; distinguish the draft from the published edition. |
| Boaz Barak, [Introduction to Theoretical Computer Science](https://introtcs.org/public/index.html) | Open textbook connecting models of computation, computability, and efficiency to complexity. Distinguish impossibility, high computational cost, and something not yet implemented by the current program. |

Algorithms and complexity analysis establish properties under formal conditions; real systems also depend on data, implementation, and machine resources. Speed measurements and asymptotic analysis offer two scales of observation.

### Original sources behind this collection's comparisons

| Source | Connection to the essays |
| --- | --- |
| A. M. Turing (1936), [On Computable Numbers, with an Application to the Entscheidungsproblem](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf), especially §6 | The universal machine supplies the formal reference for the interpreter analogy in [From personal philosophy to working models](metaphor-and-self-revision.md). |
| Thomas R. Gruber (1993), [A Translation Approach to Portable Ontology Specifications](https://tomgruber.org/writing/ontolingua-kaj-1993.pdf), §§1–2 | Objects, relations, and shared conceptualization in knowledge representation. Read alongside the engineering ontology developed in [Borrowing fire and cultivating creative capacity](borrowing-fire.md); that essay extends the source into its own account. |
| Donald E. Knuth, [Literate Programming](https://www-cs-faculty.stanford.edu/~knuth/lp.html) | The established practice of organizing explanation and program code together. Compare its technical purpose with this collection's broader literary natural-language programming. |

Knuth's literate programming organizes source text in the order in which people understand a program, preserving program fragments and their relationships within an explanatory narrative. Processing that source produces both a compilable program and readable documentation. [Writing a personal philosophy through literate programming](literary-programming.md) follows the relation between description and implementation to ask how a philosophy written in natural language can participate, through models, in constructing software and environments, and how the consequences of actual operation can return to the original description. This extension relies on the interpretive and verification work that models and implementation environments can perform in reality.

### Knowledge representations that accommodate inconsistency

Bienvenu and Bourgaux's [“Querying and Repairing Inconsistent Prioritized Knowledge Bases,” §§2–3](https://arxiv.org/html/2003.05746v5#S3) starts from constraints in ontologies and assertions that may conflict. Repairs preserve information through maximally consistent sets of assertions, while priority relations further determine which repairs are adopted. Given an adopted family of repairs, a query can ask whether some repair entails an answer (Brave), whether every repair entails it (AR), or whether the common assertions entail it (IAR). Choosing a repair family and choosing how answers are accepted are therefore two distinct formal decisions. Bienvenu and Rosati (2013), in [“Tractable Approximations of Consistent Query Answering for Robust Ontology-Based Data Access”](https://ijcai.org/proceedings/2013/121), also examine approximate query semantics and complexity through bounded support and hitting sets.

[Inconsistency-tolerant semantics](inconsistency-tolerant-semantics.md) explains the author's extensions of these frameworks and their comparative results; the [reasoning chapter](reasoning.md#sources-candidates-and-the-active-workspace) and [preference chapter](preference-harness.md) use these distinctions to discuss the selection of grounds and evaluation of conclusions in joint inquiry. Formal conclusions depend on explicit knowledge bases, constraints, priority relations, and entailment rules. Everyday reasoning must also consider which concepts are used to identify conflicts, how materials are obtained, and what reasons support a priority relation.

## Self-improvement research

| Documentation or paper | Content |
| --- | --- |
| von Neumann, edited by Burks (1966), [Theory of Self-Reproducing Automata](https://fab.cba.mit.edu/classes/862.16/notes/computation/vonNeumann-1966.pdf), Lecture V, pp. 75–87 | Components and environment, A/B/C construction and copying, D and heritable variation, and the complexity threshold for continued construction. |
| Kleene (1938), [On Notation for Ordinal Numbers](https://doi.org/10.2307/2267778), §2; Moschovakis (2010), [Kleene’s Amazing Second Recursion Theorem](https://www.math.ucla.edu/~ynm/papers/1602-002-1.pdf), pp. 190–193 | Effective self-reference: how a program can use its own index or description in a construction. |
| Schmidhuber, [Gödel Machines, v5](https://arxiv.org/abs/cs/0309048v5), §§4.1, 4.3 and 6.1 | Proof-guided self-improvement, modification of the improvement program, and the opportunity cost of continuing search. |
| Zhang, Yuan, and Zhang (2026), [Self-Referential Introspection in Large Language Models, v2](https://arxiv.org/abs/2607.04277v2), §§3.3–3.4 and Appendices A–C | Self-description, simulation, evaluation, modification, and the proposed introspection threshold; compare the formal premises with the coupled-system interpretation. |
| Yampolskiy (2015), [From Seed AI to Technological Singularity via Recursively Self-Improving Software](https://arxiv.org/abs/1502.06512), §§1–2 | Distinguish self-modification, improved performance, and improved capacity to produce subsequent improvements. |
| [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954v3) | An empirical self-improvement comparison alongside the proof-guided Gödel-machine proposal. |
| Bienvenu and Bourgaux, [repair and query semantics, §3](https://arxiv.org/html/2003.05746v5#S3) | The [semantics appendix](inconsistency-tolerant-semantics.md) develops these formal sources; the preference essay connects them to situated selection, and the RSI chapter asks how selection and evaluation themselves can change. |

The [RSI chapter's source notes](literary-recursive-improvement.md#sources-and-their-contributions)
connect these readings to its body–description–interpreter argument. Follow
the construction from what a successor receives to how it can continue
evaluating and changing itself; compare a formal guarantee with the practical
evidence available for a person–model arrangement.

### The continuation of self-reference, construction, and improvement

Von Neumann's construction addresses two functions of description at once: the constructor interprets a description and forms a machine, while the copier reproduces the description symbolically, so that the successor also has information about its own construction. Kleene's second recursion theorem provides a formal basis for effective self-reference, making it possible, in suitable numberings of computable functions, for a program to use a construction involving its own index. In reading these works together, consider the different objects they address: one concerns components, environments, and the organization of successors; the other concerns computable constructions of programs.

Schmidhuber's Gödel machine uses formal proofs to select how to rewrite the system as a whole. The proof search itself is a rewritable program, and evaluating a modification also includes the opportunity cost of continuing the search. Its guarantee depends on specified axioms, utility, and proof conditions. Zhang, Yuan, and Zhang's study of self-referential introspection focuses on a system's ability to read its description, simulate, evaluate, and modify itself, and discusses a conditional conjecture about an introspection threshold in §3.4.3. This invites a further question: can these abilities continue to function after self-modification, and what evidence would show that a local modification improves them? [YY-08](core-views.md#yy-08) and the [dedicated chapter on literate recursive improvement](literary-recursive-improvement.md) develop this question in terms of continuity among people, models, and interpretive operating environments. Improvement of a method in reality must be assessed by the capabilities and results that subsequent activity actually achieves.

## Engineering mechanisms for continual learning

The [continual learning appendix](continual-learning.md) explains catastrophic forgetting through the geometry of sequential training: even when parameters exist that can perform both old and new tasks, training on the new task alone changes old predictions along its gradient. Shared representations provide a route for knowledge to generalize, but can also let updates for a new task interfere with an old one. The following original research helps explain this tradeoff and the corresponding learning arrangements.

- Goldfarb et al. (2024), [“The Joint Effect of Task Similarity and Overparameterization on Catastrophic Forgetting — An Analytical Model”](https://proceedings.iclr.cc/paper_files/paper/2024/file/6cb00ce1a21a090a3dae04cebebd8341-Paper-Conference.pdf), §§2.1–2.4. In a setting of sequential linear regression on two tasks, task similarity and parameter redundancy jointly determine the extent of expected forgetting. Under high overparameterization, intermediate task similarity can lead to the greatest forgetting, while behavior near the interpolation threshold differs. Jacot, Gabriel, and Hongler's (2018) [neural tangent kernel](https://arxiv.org/abs/1806.07572) provides a tool for analyzing neural-network training through inner products of output gradients with respect to parameters. The appendix uses kernel coupling to explain how updates propagate across inputs; its derivation of a single update is a local approximation.
- Farajtabar et al. (2020), [“Orthogonal Gradient Descent for Continual Learning”](https://proceedings.mlr.press/v108/farajtabar20a/farajtabar20a.pdf), constrains updates using output gradients from old tasks, projecting new gradients into directions with little first-order effect on old outputs. Kirkpatrick et al.'s (2017) [elastic weight consolidation](https://doi.org/10.1073/pnas.1611835114) instead penalizes deviation from old parameters through an approximation of parameter importance. The appendix contrasts full curvature with retaining only diagonal information, explaining the difference between preserving parameter relationships that jointly support performance and preserving independent information about each parameter. As old constraints occupy more directions, strictly protecting old outputs leaves less freedom to update.
- Shin et al. (2017), [“Continual Learning with Deep Generative Replay”](https://proceedings.neurips.cc/paper/2017/hash/0efbe98067c6c73dba1250d2beaa81f9-Abstract.html), trains on generated samples from old tasks together with new data, so previous experience continues to constrain new updates. Its effectiveness depends on how well the generated material reproduces the original distribution. Knoblauch, Husain, and Diethe (2020), [“Optimal Continual Learning has Perfect Memory and is NP-hard”](https://proceedings.mlr.press/v119/knoblauch20a.html), show, within their formal framework, the computational difficulty of finding an optimal continual-learning solution and the requirement to retain sufficient old information. The appendix distinguishes whether a joint solution exists, whether it can be found, and whether old information can later be retrieved accurately.
- Dohare et al. (2024), [“Loss of plasticity in deep continual learning”](https://doi.org/10.1038/s41586-024-07711-7), examine a network's ability to learn new tasks after experiencing a sequence of tasks. The study observes a loss of plasticity with prolonged training and reports that continual backpropagation maintains usable representations by gradually reinitializing a small number of low-contribution units. This offers an evaluation question distinct from forgetting old tasks: can the network still learn new knowledge after a comparable amount of subsequent training? Its empirical conclusions are bounded by the training tasks, network architectures, and algorithmic conditions studied.

[The stream of thought](flow-and-time.md#how-continual-learning-happens) and [YY-10](core-views.md#yy-10) develop the functional relations of representation separation, interleaved replay, and continual regeneration into joint learning. The environment makes attributable records retrievable; the model compares new and old material and revises a synthesis; and the person forms and updates judgments that can transfer through actual participation. For research on human learning mechanisms and what learning yields, see also [complementary learning systems in the psychological readings](psychological-readings.md#complementary-learning-systems-and-semantic-cognition).

## Physical conditions, measurement, and feedback

[Åström and Murray's *Feedback Systems*, §1.4](https://www.cds.caltech.edu/~murray/books/AM08/pdf/cds101-complete_20Sep07.pdf)
develops feedback's effects on disturbances, positive feedback, and stability.
[Yinyang's feedback account](yinyang-and-taiji.md#turning-and-corrective-feedback) draws on it for the
design rationale of amplification and correction, with role mediation and preservation of contributions
explaining dialectical return. Follow separately the loop's direction, the actual grounds supporting
it, and how the return enters the next activity.

Ashby (1956), [An Introduction to Cybernetics](https://ashby.info/Ashby-Introduction-to-Cybernetics.pdf), especially §§4 and 4/11, understands feedback through coupling in dynamic systems. When two systems influence one another, their states and rules of change must both be considered to explain how their joint activity evolves. [Embodied experimental philosophy](embodied-experimental-philosophy.md) uses this relation to further examine how people, models, and a shared environment participate in changing one another; states, directions of change, and conditions of evaluation in practice must be determined from their respective materials and actual outcomes.

For an engineering loop, specify the relevant variable, conditions, observation, and effect of the returning action before judging its feedback function. [Cognitive labor and negative feedback](cognitive-complexity.md#designing-your-own-negative-feedback) extends the question to a person–model arrangement. There the participants can also revise what they measure, how evidence is obtained, who performs which part of the work, and the aim itself. Compare these changes with subsequent effects in life. The practical account draws on control theory's feedback distinctions while its wider revisions require their own grounds.

The [economic RSI essay](economic-personal-rsi.md) also uses these sources
to connect capability, resources, and changing conditions:

| Source | Engineering and socioeconomic question |
| --- | --- |
| Perdomo et al. (2020), [Performative Prediction](https://proceedings.mlr.press/v119/perdomo20a.html) | How can deployment change the target distribution, and under what conditions can repeated training become stable? |
| Levy and Calvert (2021), [brain computation and communication energy](https://pubmed.ncbi.nlm.nih.gov/33906943/) | Which metabolic costs belong to computation, communication, and other activity, and what does an energy comparison actually measure? |
| Autor (2015), [Why Are There Still So Many Jobs?](https://shapingwork.mit.edu/research/why-are-there-still-so-many-jobs-the-history-and-future-of-workplace-automation/) | How do task substitution, complementary contributions, and demand interact in workplace automation? |

For perception, representation, control, and the costs of using an interface,
continue to the [psychological research guide](psychological-readings.md#cognition-representation-and-effort).
Its HCI and generative-AI studies connect implementation to actual participation.

Engineering realization happens in the material world. Programs run on machines, measurement requires devices and time, and interfaces enter human perception and action. Energy, latency, error, and bodily conditions shape actual use.

[The Feynman Lectures on Physics](https://www.feynmanlectures.caltech.edu/) provide open online reading: volume I mainly covers mechanics, radiation, and heat; volume II electromagnetism and matter; volume III quantum mechanics. Each volume develops its topics through concepts, derivations, and examples.

Physics investigates regularities; engineering designs and realizes under those
conditions. [The trinity of philosophy, psychology, and engineering](local-source-and-website.md) develops their connection
with philosophy and psychology.

## Language models, retrieval, and data tools

Books, courses, and official tool references for language models, databases, and retrieval systems.

| Book or course | Content |
| --- | --- |
| Jurafsky and Martin, [Speech and Language Processing, third-edition online draft](https://web.stanford.edu/~jurafsky/slp3/) | A natural-language-processing and language-model textbook covering tokens, embeddings, context, information extraction, time, discourse, and retrieval. The official site provides the text and slides; the Agents chapter remains unwritten in the August 19, 2026 release. |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/en/unit1/introduction) | An online course introducing models, messages, tools, and observations following actions. |
| [Agent Skills overview](https://agentskills.io/home) · [Specification](https://agentskills.io/specification) | An open format for organizing instructions, scripts, and reference resources. |

| Tool or project | General purpose and official source |
| --- | --- |
| [SQLite](https://www.sqlite.org/docs.html) | An embedded relational database supporting SQL queries and transactions. |
| [sqlite-utils](https://sqlite-utils.datasette.io/) · [Datasette](https://datasette.io/) | The former supplies command-line and Python interfaces for importing and manipulating SQLite data; the latter provides database browsing, queries, and JSON interfaces. |
| [PostgreSQL](https://www.postgresql.org/docs/) · [pgvector](https://github.com/pgvector/pgvector) | A relational database and its vector-similarity-search extension. |
| [Hindsight](https://github.com/hindsightai/hindsight) | An agent memory system with retention, retrieval, revisable observations, and question-defined Mental Models/Knowledge Pages. Yinyang's [native formation method](../hindsight.md) connects those capabilities to readable Personal articles and coordinated working answers. |
| [Graphiti](https://github.com/getzep/graphiti) | Temporal knowledge graphs for agents. |
| [Mem0](https://github.com/mem0ai/mem0) | Persistent-memory components for agents and applications. |
| [Letta](https://github.com/letta-ai/letta) | A platform for agents with persistent state and memory management. |

See each project’s documentation for its capabilities and operating requirements.

### Models' speech, explanations, and operational effects

Turpin et al. (2023), [“Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting”](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract.html), study how factors in prompts that influence answers may be omitted from explanations given by models. Thus, even when an explanation has a complete argumentative form, other evidence is needed to identify the conditions on which it actually depends. This study tests model behavior under particular prompting arrangements; its results raise questions for evaluating the faithfulness of explanations.

Bonomo's (2026) three preprints successively organize a model's work through positions of discourse in [“The Cybernetic Unconscious”](https://www.preprints.org/manuscript/202606.1503), address the effects of repeated revisions in [“The Machine’s Listening”](https://www.preprints.org/manuscript/202606.1658), and connect retrospective rereading, operational observation, and memory in [“Who Listens to the Listening Apparatus?”](https://www.preprints.org/manuscript/202606.1803). These materials belong to a single research program in theory and architecture. [Human analysis and model speech](psychoanalytic-prompts.md) and [YY-06](core-views.md#yy-06) connect positions of speech, model explanations, and changes in execution to human–model collaboration; this practice must also be tested against actual records and differences upon rerunning.

The [Python functional-programming guide's discussion of side effects](https://docs.python.org/3/howto/functional.html#functional-programming) provides a technical distinction for this test. A program can return values along a chain of calls, or change state through execution, and that state change can affect the conditions of subsequent calls. To judge whether the same prescription still governs the work, examine how the program executes and what actual effects it produces. Revising an explanation, revising a program, and understanding why a particular answer was generated each have their own evidentiary requirements.
