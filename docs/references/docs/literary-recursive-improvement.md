# Writing one's own recursive improvement through literature

[中文](literary-recursive-improvement.zh-CN.md)

People borrow fire, create works, and change themselves through creation. Among these works another takes shape: a description of how one perceives, understands, generates, and acts. Personal philosophy gives it direction, a working model brings it close to actual life, and a language model unfolds it into new interpretations, tools, and activities. The description continues into itself: how understanding forms, how possibilities are compared, how a change is judged worth keeping, and how these practices can themselves be revised.

**Recursive improvement happens in this return: what one round of practice yields changes how the next round produces improvement.** A better work gives a person a useful result; a more fitting method gives later work a new starting point; and capacities developed through repeated participation can change how the person poses questions, understands feedback, and organizes help. Yinyang expresses these connections as a personal arrangement that can be read, used, and revised.

**A system composed of people and models can take joint activity itself as an object of understanding and transformation.** The reverse alignment discussed in [“Borrowing Fire and Cultivating Creative Capacity”](borrowing-fire.md) provides a direction for human development; embodied participation and listening, speaking, reading, and writing provide entry points into activity; role reversal organizes joint judgment; trajectory retention provides grounds; reasoning organizes candidates; and the trinity connects description with implementation. These relations constitute a functional self-model of human–machine coupling, enabling the system to improve people’s technical and everyday capacities while also making the methods that produce these improvements objects of practice.

Zhang, Yuan and Zhang describe self-referential introspection in terms of understanding one’s operation, simulation, evaluation and directed modification [[8]](#source-8). Returning to individual lives, we must first ask which part of a shared life the person and model can directly change.

## Evolution of the personal electronic environment

**The main object a person continually reshapes with a model is the Harness of their electronic environment.** How a person lives depends on the body, habits, economic circumstances and relationships sustained with others. Even when one person changes their mind, the others have purposes and choices of their own. Changing shared arrangements often requires negotiation. Within the electronic environment they control, people can put a new division of work into practice, live with it and see what follows.

Prompts, memory and Skills describe part of that division of work. Tools, interfaces and programs implement other parts. A model can read the provisions, use tools to rewrite a substantial portion of them and automate many comparisons and checks. **The Harness that organizes the model’s work becomes an object the model can help transform.**

Evolution takes place across versions. The person and model develop alternative revisions of existing arrangements and select among them in light of consequences in use. Retained changes provide the starting point for further variation. One generation of models can participate in many such rounds. [Google’s account of Harness evolution](https://developers.googleblog.com/en/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/) and [DeepMind’s AutoHarness research](https://arxiv.org/abs/2603.03329) describe how feedback from execution can improve the programs organizing a model’s actions while its weights remain fixed. The person also judges how the changes affect their work and life and what is worth retaining.

Evolution here concerns arrangements in the electronic environment that can vary, undergo selection and persist. Over the same period the person experiences practice, fatigue and recovery and develops capacities through activity. People can keep pace with successive models by integrating new tools into their environment and cultivating capacities transferable to the next generation of tools. This account of personal development makes no claim about the biological evolution of a population.

## Begin with self-reproduction: A, B, C, and two uses of a description

Von Neumann places the problem in an environment supplying elementary parts: how can a machine construct another with the same constructive capacity and pass on the description needed to continue construction? The constructor itself must enter the object being constructed [[1]](#source-1).

Let $\phi(X)$ encode a machine $X$. Three modules do different work:

| Module | Function | Use of the description |
| --- | --- | --- |
| $A$: universal constructor | Assemble $X$ from available parts according to its description. | Interpret $\phi(X)$ as construction instructions. |
| $B$: description copier | Copy the description tape. | Treat the same $\phi(X)$ as reproducible data. |
| $C$: controller | Coordinate copying, construction, attachment, and release so the new machine can continue with its description. | Arrange the passage between those two uses. |

Set $X=A+B+C$. The controller has $B$ copy the description, lets $A$ construct $X$ from one copy, and attaches a retained description to the new machine. The successor receives the complete organization

$$
X+\phi(X)=(A+B+C)+\phi(A+B+C)
$$

and can repeat the process. The plus signs denote composition. **The same description is interpreted to construct the machine and copied to support later construction.** A machine alone leaves the successor without its construction specification; a description alone still needs an organization able to interpret, copy, and realize it. Connecting the two uses supplies a concrete mechanism.

## Add D: how mutation becomes heritable function

Add a module $D$ with an auxiliary function, and let the description cover all of $A+B+C+D$. The constructor can build $D$ alongside the reproductive organization, while the copier transmits its encoding. **$D$ carries the additional function that reproduction can transmit; mutation is a change to a machine or its description.** Each has a distinct explanatory role [[1]](#source-1).

Suppose the part of the description specifying $D$ changes to specify $D'$, while construction, copying, and control remain functional. A successor can then have

$$
(A+B+C+D')+\phi(A+B+C+D'),
$$

and pass on that difference. Changing a working component while retaining the old description can instead restore the old arrangement at the next construction. Where a change occurs determines its heritability. A change that disrupts construction or control can interrupt transmission.

This opens developmental possibilities within reproduction: an organization can preserve the means of transmission while its transmitted functions vary. Use, persistence, and selection in an environment determine which variations are beneficial. Self-improvement introduces a further question: can a system actively examine consequences, select candidates, and change how it generates and selects them?

## The complexity threshold: organization that can continue construction

On printed pages 78–80, von Neumann examines a tension: ordinary machines appear to manufacture things simpler than themselves, whereas living organisms produce successors of equal or greater functional complexity. His discussion concerns the complexity of purposeful operations and proposes a critical organization beyond which suitably arranged construction can continue producing equal or richer capacities [[1]](#source-1).

A, B, C, and the encoded description make this question concrete. Continuing construction needs parts, interpretation, description copying, and successors that retain these functions. D shows how continuity can also carry variation. **The threshold concerns whether these capacities form an organization able to continue.** The chosen elementary parts, the environment's contribution, and the interpreter affect what must be realized.

Constructive capacity is jointly borne by description and the environment that interprets it. Borrowing a general-purpose interpreter from the environment can reduce the description one needs to retain oneself; if the interpreter too is included among the objects that must be reconstructed and changed, then grounds for its construction must be provided. This dependency likewise determines the role and cost of literary descriptions when they are used in conjunction with language models.

## Self-reference makes a method its own object

The descriptive relation in self-reproduction can be constructed in programs through encoding and interpretation. A Quine outputs its own source; Kleene's Second Recursion Theorem supplies a more general effective self-reference. Write $\varphi_e$ for the partial function computed by program index $e$. For every total computable transformation $F$ of indices, an index $e$ exists such that

$$
\varphi_e \simeq \varphi_{F(e)}.
$$

This equation gives a fixed point, in the sense of computational behavior, for a program-number transformation. By construction, a program can pass its own number to a given transformation and obtain behavior identical to that of the program produced by the transformation. Kleene’s original text and Moschovakis’s construction explain this possibility [[2]](#source-2), [[3]](#source-3). To use self-reference for improvement, the transformation must also be assigned actual work in simulation, evaluation, and modification.

With current source $e_t$, bounded simulator $f_{T_t}$, evaluator $V_t$, and modifier $M_t$, write one successor-producing step as

$$
e_{t+1}=M_t\!\left(e_t,V_t\!\left(f_{T_t}(e_t)\right)\right),
\qquad S_t=\operatorname{Run}(e_t).
$$

The simulator obtains a run trajectory in finitely many steps; the evaluator compares the result against the objective; and the modifier receives the current source code and evaluation result to produce successor source code. To connect this set of operations to the recursion theorem above, use wholly computable evaluation and modification operators, so that each finite processing step yields a result. The next stage executes $e_{t+1}$. This turns description from material to be copied into material for examining its own behavior and generating candidates. Evaluation and modification themselves can also be encoded, regenerated, and continued, provided that the successor retains an organization capable of accessing and processing its own description.

## The introspection threshold: why the first system is foundational

In **§3.4.3**, Zhang, Yuan, and Zhang connect a single construction to a recursive sequence: an initial introspective system $S_0$ produces $S_1$, which continues the relevant work, yielding $S_0,S_1,S_2,\ldots$. They call the initial organization enabling this continuity an introspection threshold; Appendices A.2 and A.5 discuss uniform self-reference and its preservation under the stated editing conditions [[8]](#source-8).

**The first system is foundational because it can make itself an object of modification and pass that capacity to its successor.** Producing new source leaves a further question: how will the new version recover its own description, use its evaluation and modification methods, and produce another executable successor? Recursion must realize this continuity too. The initial construction establishes the organizational conditions in which later changes can occur.

The evaluator, modifier, and scope of simulation can also become objects of modification. Expanding the range of outcomes on which evaluation is based, improving the simulation’s coverage of actual inputs, and changing how the modifier searches for candidates can all improve the capacity to produce improvements. Strong RSI is concerned precisely with this capacity being improved, as evidenced by the effectiveness of subsequent improvements [[5]](#source-5).

The threshold poses an architectural question: what organization can sustain this self-referential modification chain? Continuing gains pose evaluative questions: does a candidate improve the objective, does simulation predict actual effects, and is further search worth its cost? The paper frames its threshold thesis as a conditional conjecture; realized gains depend on these conditions. Schmidhuber's Gödel machine further uses formal proof to compare the utility of modifying now with continuing the search, incorporating opportunity cost [[4]](#source-4). Structural continuity and worthwhile improvement become connected questions.

## What completeness, functional properties, and structural properties establish

The paper's §3.5 distinguishes three levels. Completeness concerns the range of modification, functional properties concern what a system can do, and structural properties concern how those functions are organized [[8]](#source-8). Applied to the present question:

| Level | Central question | Contribution to continued improvement |
| --- | --- | --- |
| Completeness of self-modification | Can task code, parameters, and the modifying mechanism itself all become reachable objects of change? | Methods can change themselves; reachability and selection of a beneficial path are examined separately. |
| Self-modeling, self-simulation, self-evaluation, self-modification | Can the system describe its operation, explore candidates, compare predictions with outcomes, and bring changes into execution? | Understanding itself connects with changing itself. |
| Reflexivity | How does an executing organization correspond to its generative description? | A changed description can reconstruct a corresponding successor organization. |
| Recurrent processing | How do successor results become the next stage's inputs and conditions of modification? | One construction becomes an activity that can continue. |

Completeness here concerns **the space of self-modification**. Appendix A examines finite viable paths and changes to different code regions. The cost of finding beneficial paths and the reliability of evaluation require their own analysis. For a continuing chain, examine whether intermediate versions retain introspection and how control passes to a prepared successor when the mechanism doing the modifying is updated.

Reflexivity connects description with execution; recurrence lets that connection repeatedly participate in operation. Descriptions require actual encoding, interpreters, and supporting environments. Including more functions in the modifiable unit increases the relations that must be expressed and realized; borrowing existing environmental capabilities lets shorter descriptions do richer work. We can now bring these distinctions into human–model practice.

## Body, generative description, and interpreter

Understanding how a change to the Harness affects a person requires examining the person, the model and the actual relations of support together. The body participates in life; description makes the relevant operations understandable and open to revision; interpretation and implementation enable modifications to enter subsequent activity. The same participant may perform all three functions, or they may be distributed across different parts of a shared practice.

| Function | What it bears in Yinyang | How it produces subsequent consequences |
| --- | --- | --- |
| Body $B_t$ | A person's senses, actions, habits, and capacities, together with devices, records, tools, and counterparts that continually support activity. | Perceives, participates, acts, learns, and bears consequences. |
| Generative description $\Delta_t$ | Philosophical direction, understanding of the person and counterpart, their interaction, a world model of relevant conditions, arrangements, and possible consequences, and methods of revision. | Enables participants to understand, unfold, and reorganize the practice. |
| Interpreter $I_t$ | A process of interpretation and realization centered on a language model and equipped with actual tools. | Forms plans from the description and current situation, constructs works, and adjusts the environment. |

Body here has a distributed practical meaning. When a capacity is maintained jointly by a person's judgment, a model's elaboration, available tools, and records one can return to, we understand it along those actual connections. The person's body is the center of life and the entrance to feeling and action; the model makes more expression, comparison, and construction available as contributions. As support, the model belongs to this organization, and in reading and unfolding the description it also serves as interpreter.

A generative description sets out relationships that can be further developed. It specifies activity in terms of the purpose of a contribution, key distinctions, and dependencies, enabling the model to organize inquiry, candidate generation, production, checking, and revision in light of new conditions. The consequences of these activities also change how both parties understand these specifications. Both parties participate in interpretation, while engineering provides practical means for the parts that need to be carried out.

The [trinity of philosophy, psychology, and engineering](local-source-and-website.md#trinity-and-sinthome) thus acquires a set of technical connections: philosophy develops the description and its reasons, psychology understands the activity of embodied participants, and engineering organizes interpretation and realization. The three change one another along the same practice.

## Six perspectives form one functional self-model

The self-model concerns the human–model system that is currently understanding, judging, and acting together. The person's philosophy already includes how they understand themselves and relate to models and other people; the model uses these descriptions to adjust its contribution. Description therefore both represents the system and participates in its operation. **Introspection happens when participants use this description to examine their own inputs, interpretations, choices, actions, and consequences.** Both participants, records, and tools can share this work.

The six working accounts unfold this object through six connected perspectives:

| Working account | Relationship the self-model needs to explain | Contribution to a change |
| --- | --- | --- |
| Orientation and direction | What is worth developing and which gains and costs matter. | Selects substantive purposes for evaluation and lets consequences in life reopen them. |
| Model of the person | How the person perceives, expresses, learns, and acts, and which conditions make capacities available. | Anticipates what participation a change would enable and what actual attempts it requires. |
| Counterpart model | How the current model receives material, reasons, generates, uses tools, and fails. | Judges what it can undertake and which judgments still need human experience or other evidence. |
| Interaction model | How contributions continue, exchange, correct one another, and return. | Compares how different divisions of work affect understanding, judgment, and action. |
| World Model | How the conditions of their world constrain or enable what each role can do across philosophy, psychology, and engineering. | Anticipates consequences of changes to the personal environment and checks expectations against what happens. |
| Revision method | How candidates form, consequences are simulated, results evaluated, and the system modified. | Keeps these practices and the revision method itself available for improvement. |

These six perspectives jointly support self-reflection. A practical difficulty may simultaneously involve the conditions of human participation, how the model interprets an expression, how the environment organizes activity, and the original mode of evaluation. Only by relating these conditions can we understand the same process of operation. The personal model, partner model, and interaction model thereby also constrain one another: changes in the person alter what kind of partner is needed; the partner’s new capabilities alter the division of labor; and the division of labor and the environment, in turn, alter the person’s practical participation.

**Functionality** requires the description to help answer “How does this work under these conditions, and what would changing this affect?” **Fidelity** requires checkable correspondence between those answers and actual operation. The description retains distinctions that change the present judgment: sound or transcription, difficulty understanding or initiating action, original source or summary, a saved edit or an edit actually in use. Natural language, examples, tables, and local mathematical models can all contribute; the contemplated change determines the needed precision.

For a description to have explanatory power, it must be able to identify the conditions on which actual performance depends and how changing a relationship would alter that performance. Candidates developed in this way must be compared in the relevant activities, so as to determine whether the differences stem from the representation, the environment, the division of labor, or the participants themselves. When the cause remains uncertain, retain explanations that can undergo further testing, so that the self-model can continue to learn.

## How modeling, simulation, evaluation, and modification work

The self-model makes the current process intelligible; simulation unfolds candidate changes into possible processes; evaluation compares those processes and actual results; modification brings selected relationships into the body, description, or supporting environment. These four capacities can interleave within one conversation and act of making.

| Capacity | What happens in practice | What remains available for the next occasion |
| --- | --- | --- |
| Modeling | Recover purposes, inputs, participants, states, conditions, and dependencies from concrete activity; compare explanations. | A working understanding that explains decisive differences and locates possible changes. |
| Simulation | Explore “What if we changed it this way?” under stated conditions, using scenarios, role rehearsal, sketches, prototypes, or executable models. | How a candidate would work, where it might fail, and expectations that distinguish candidates. |
| Evaluation | Compare expectations with observation, considering participation, gains, maintenance costs, and consequences borne by others. | Reasons to adopt, modify, retain, or abandon an arrangement. |
| Modification | Rewrite descriptions; change tools, interfaces, materials, roles, and actual practice; observe successor activity. | A usable successor arrangement and corrections to the self-model and improvement method. |

Simulation can begin qualitatively. Two reading entrances, practice methods, or divisions of work often already have comparable differences; actual trials can then test the decisive expectations. A model-generated scenario develops a possibility, while the person's and world's responses establish how it is realized here. Runnable programs and tools permit direct experiments; changes in human learning and life require calibration through the person's activity, experience, and subsequent results.

This model has mathematical and physical aspects. Mathematics expresses relationships, conditions, inferences, and local state changes; physical realization gives perception, computation, action, time, and resources their actual consequences. Person, model, and tools change at different rhythms: an interface can update immediately, proficiency develops through use, and a new social arrangement needs other participants' responses. An account of the coupled system connects these rhythms.

**Continual learning** lets one activity change what the participants can understand and do later. Understanding accumulated through earlier experiences can carry into a new problem, and new experience can change relationships that have become familiar. Effective practices need recoverable grounds, and differences that emerge later need a way to change them. By preserving the earlier conditions, candidates, and consequences and comparing them with new evidence in later activity, person and model can examine two things. Can they still use a relationship they learned? Can they learn a distinction they could not make before? This is the kind of [continual learning that a life trajectory can support](flow-and-time.md#how-continual-learning-happens).

Recursion occurs when such learning changes **the method that produces improvements**. How relationships are selected for modeling, how simulations are generated, what evaluation overlooks, and why a modification failed to take effect can all become objects of the next round. A more accurate model can improve the next simulation, failed expectations can revise modeling, and implementation difficulty can change candidate generation so that later work considers actual entrances earlier. The changed method then organizes an actual activity. Whether it reveals important conditions sooner, helps distinguish candidates, or makes modifications more likely to take effect provides evidence of improvement to the method. The object improved is therefore **the human–model system's capacity to improve the person's living and technical capacities**.

Through the division of work across listening, speaking, reading, and writing developed in [From personal philosophy to working models](metaphor-and-self-revision.md#listening-speaking-reading-and-writing-across-roles), the participants can notice where their self-model diverges from experience. [Role exchange](yinyang-and-taiji.md) lets either participant offer an explanation or correct the other's. Recording the discrepancy, the reason for revision, and the changed practice in the relevant working account lets the next activity test whether the revision improved subsequent judgment and action.

## Self-referential introspection and the Gödel machine: the reach of the argument

The introspection paper connects reading one's own description, bounded simulation, evaluation, and modification in a program construction, and examines complete rewritability and Gödel-machine correspondence in Appendices A–C [[8]](#source-8). Its direct contribution to Yinyang is to make a functional self-model participate in actual selection and modification, with the simulator, evaluator, and modification method included in the description. The person belongs inside the coupled system under consideration, so human judgment can be part of the system's own judgment.

This supports a concrete conditional argument: when a description faithfully represents the relevant functions, participants can use it to form and compare modifications, selected modifications actually change subsequent activity, and results return to the self-model, the system has functional introspection and directed self-modification. When changes improve its later capacity to model, simulate, evaluate, or modify, they provide practical grounds for recursive improvement. Self-reference is a traceable causal relationship here: the method in use processes its own description, and the successor method carries forward the result. It shares the Gödel machine's concern with improving the improvement program and includes the cost of continuing search in comparison.

The paper's strict conclusions have stronger premises that need separate treatment:

| Condition or conclusion in the paper | Correspondence and unresolved proof obligation in coupled practice |
| --- | --- |
| Self-containment H1 | The system obtains its source description internally. Taking person and model together can internalize material they provide one another; complete source self-supply still requires demonstration. Belonging to one natural world is a different claim from this formal condition. |
| Directedness H2 | The system computes and selects modifications from accessible data, including external input. Reasoned human–model comparison can supply directed selection; correctness of each choice needs separate evidence. |
| Complete directed self-modification A6 | Any source region can receive any prescribed content while the capability to continue modification survives. Human bodies, model weights, platforms, and physical conditions have actual access limits; this practice currently has no completeness proof. |
| No internally immutable region | The paper derives this from its complete rewriting construction. Practice can reopen all six descriptions and their revision method; actual modification capabilities establish that scope. |
| Rewrite equivalence with a Gödel machine | Appendices B–C use specified axioms and utility, a proof-checking evaluator, and a proof-search modifier, matching rewrite events and intervening input–output behavior. This practice uses empirical models, limited simulation, and human judgment; those formal components and equivalence proof have yet to be realized. |

The result here is **an argument for human–model practice with a self-referential improvement structure**. Runnable local constructions and actual activity can progressively strengthen it. Gödel-machine global optimality requires its particular formal conditions; the introspection paper's proposed threshold has no quantified, empirically validated value for this practice. A sufficient initial aim is an increasingly faithful self-model for relevant uses that actually improves the four capacities.

“Written down and hardcoded again” identifies an implementation problem: a file may be editable while the categories, evaluation criteria, or modification routes interpreting it remain outside reflection. Addressing this requires making those relations identifiable, comparable, and replaceable, and bringing changes into the next use. A current version's definite wording supplies a checkable object; making that version material for subsequent practice preserves openness. Continuing change is judged by use: an effective method can stabilize and later change in response to a new counterexample.

## Retaining conflict and forming a view for action

Improvement requires seeing possibilities beyond the current arrangement. A failure, reports from different people, and an earlier abandoned proposal may point to incompatible explanations. Retaining them as material for comparison allows the current description to continue encountering difference. Action also requires sufficiently definite grounds: what object is to be addressed, which relations matter, and what predictions and choices follow?

The earlier essay's **working view** answers the latter questions. It organizes the materials, interpretations, and reasons worth using in the present task. [Inconsistency-tolerant semantics](inconsistency-tolerant-semantics.md) distinguishes the selection of readings from acceptance of a judgment. [How preference participates in choice and reasoning](preference-harness.md) carries its selection-and-acceptance distinction [[6]](#source-6) into natural-language judgment throughout the Harness. A grounded reading can continue on its own merits. Where the user has an applicable preference, give it priority and develop the possibilities that still have grounds. In the absence of such a preference, the model's customary choice remains one approach open to examination.

This leaves room to revise the method itself. A result can make a deferred reading newly important, or lead the person to reconsider an earlier preference. History connects the reasons for taking up or deferring a reading with actual attempts and their consequences, so the partners can recover and reconsider those reasons later.

Here inconsistency tolerance meets recursive improvement. **Local reasoning produces a result under selected relations; reflection also makes the way those relations are selected an object.** A repair comparison holds the ontology fixed while selecting consistent assertion sets and testing an answer. The participants can later revise the assertions, source priorities, or acceptance test separately. They can also revise the ontology, changing which conflicts and consequences need examination. Making these distinctions part of the revision method helps a later correction reach its actual object. New facts can change a judgment, a new purpose can alter a practical trade-off, and a new interpretation can reconstruct the original options.

## From rewriting words to changing the next activity

A method is written into the description, making it an identifiable and modifiable object. How it actually works also takes its substance from the model’s understanding, the tools, human habits, and current conditions. Comparing candidates requires determining the object of evaluation, the means of obtaining evidence, the differences that would change the choice, and the division of labor needed for comparison. The process of actual comparison also becomes material for the next round of revision.

A set of working notations gathers the relationship:

$$
A_t=I_t(\Delta_t,B_t),\qquad
(B_{t+1},E_{t+1})=\operatorname{Encounter}(B_t,A_t,\Omega_t).
$$

$\Delta_t$ is the current description, $B_t$ the embodied participation and support conditions at that time, and $I_t$ unfolds them into activity $A_t$. The activity encounters the world $\Omega_t$, bringing actual participation and environment into a subsequent state $B_{t+1}$ and leaving experience and results $E_{t+1}$ available for understanding. The notation expresses dependencies to investigate; a particular study must explain which changes occur, how, and how they can be observed.

Revision brings these results back into the description. Let $R_t$ be the revision method actually used at the time, and $\Delta^R$ the part of the description concerning revision:

$$
\Delta_{t+1}=\operatorname{Revise}_{R_t}(\Delta_t,E_{\leq t+1}),\qquad
R_{t+1}=\operatorname{Realize}(\Delta^R_{t+1};I_{t+1},B_{t+1}).
$$

The first step compares current understanding with relevant experience and writes a successor description. The second brings its method into the next round of work through interpretation and actual organization. The method in the description may be rewritten first, software may update relatively quickly, and a person's habits may form gradually over many activities. Each change follows the rhythm of its actual realization.

**The reflexive relationship lies between these two steps: a revision method participates in modifying the description of itself, and the revised description, once realized, changes later revision practice.** New words offer a candidate that can be realized; subsequent selection of material, comparison, judgment, and action show what function it has acquired.

## How one reading changes the way reading is improved

Improvements to the reading environment must take actual reading activity as their object. The material being accessible, lines of argument being recoverable, and readers being able to continue developing their judgments are interdependent outcomes, each with its own evidence. [External Memory and the Continuation of Activity](core-views.md#yy-09) explains that continuation requires regaining the question, the progress made, and the grounds that bear on judgment. Version history can locate changes to entry points; only the actual course of reading and the reader’s own expression can show whether the lines of argument were recovered and which relations still need support.

Recursion now focuses on methods for improving reading. Choosing ways to check against the actual purpose of reading makes it possible to discover at the design stage the gap between opening material and carrying on with understanding. Whether later activity can identify key conditions earlier and select support more effectively tests whether this method has improved. The overview needed for new reading and the direct access needed to continue reading can also be determined together by the conditions of each activity, allowing reasons preserved earlier to enter into reconstruction.

On this basis, distinguish three levels of effectiveness.

| Object of improvement | How it is improved | Where to find grounds afterward |
| --- | --- | --- |
| Work | The page supports returning to the required passage. | How this page works in actual reading. |
| Method | Choose ways to check according to the activity to be continued. | How, in later related tasks, more effective and appropriate arrangements are produced. |
| Capacity | People and their support environments can more easily recover, understand, and continue reading. | The activities that can actually be initiated, judged, and sustained thereafter. |

These results can support one another and can also appear at different speeds. Support that remains available can itself become part of a person's distributed capacity.

## How evaluation continues to develop

Improvement requires something worth improving. Personal philosophy supplies a direction for life, particular tasks unfold that direction into comparable outcomes, and methods organize how those outcomes are obtained and understood. Evaluation therefore also has content that can be revised.

Revising evaluation methods can change the indicators being checked, the means of implementation, or the original purpose. For the same reading purpose, developing an accessibility indicator into a test of whether reading can actually be continued changes the grounds for evaluation. The different conditions of participation in new reading and continued reading mean that the value of the same navigational tool changes with the activity. When a person reconsiders how much reading, creating, and resting they wish to devote themselves to, this changes the higher-level purposes of life.

By connecting the original direction, difficulties encountered, reasons for change, and later results, changes in evaluation acquire an intelligible continuity. The participants can explain what a new standard sees, what the earlier one missed, and what gains and costs the new choice brings. The model contributes comparison, explanation, and realization; the person contributes lived experience, direction, and judgment; the world supplies further material through use of the work and responses from others.

This gives “better” a concrete meaning. It may mean noticing important differences more readily, forming more intelligible judgments, spending less effort repeatedly recovering context, realizing a wish more reliably, or being freer to change a pursuit that no longer fits. Recursive improvement thus serves a life and can also enrich the interpretation of values through which that life is organized.

## Git/GitHub: making change comparable and continuable

Both literary description and its engineering realization can retain versions. Git makes a change to text or code an inspectable difference; GitHub lets selected public works be read, discussed, and developed further. Connecting records with versions lets the model return to the understanding adopted at a time and compare what happened later.

| Version operation | Contribution to recursive inquiry |
| --- | --- |
| Save a commit | Retain a description or realization as a definite object for later comparison. |
| Inspect a diff | Show which relationship, method, or code changed. |
| Develop a branch | Give an alternative arrangement worth trying a place where work can continue. |
| Merge and reconstruct | Organize selected contributions into the next arrangement actually used. |
| Return to an earlier version | Recover old material under new conditions and form a new choice. |

These are means of retention and construction. One file can contain several candidate explanations, and one explanation can be expressed jointly through several works. The meaning of the writing and actual use show which view is adopted; version relationships locate how these expressions formed. Connecting reasons for choices with relevant experience allows version history to help explain the meaning of a revision.

**A recursive loop and a directed acyclic commit history can both hold.** The loop describes a functional relationship that repeatedly returns: a work puts a method to the test, and the method changes the next work. The history records each return as a later event: the first modification, first use, and second revision each have their own place. Returning to a question produces a new event; adopting old content again can also form a new commit. Git's parent–child edges record version ancestry [[7]](#source-7); the meaning of reflection comes from the actual connections among versions, reasons, and consequences.

Descriptions of how to revise methods can enter the same history. The participants can compare how material was selected before, why that changed, and whether the change took effect in the next work. Public philosophy, private understanding, and records of actual use each reside in suitable places; shared inquiry connects them according to the question. Website, repository, and local environment respectively support reading, maintenance, and operation, making self-description work that can be continued.

## The benefits of condensation come from existing interpretive capacity

Literature can use an image to organize many connected activities. “Borrowing fire” links acquiring abilities, cultivating oneself, and continuing to create. Readers unfold the content of a short sentence because language, culture, and shared experience have already taken part in shaping their understanding.

Discussing genetic descriptions, von Neumann paid particular attention to how a description operates in an already organized environment: sometimes it need only provide cues for selection and triggering, with existing organization doing much of the work [[1]](#source-1). This helps illuminate the cooperation of a short description and a capable interpreter. Yinyang's literary expression likewise entrusts much of the unfolding to participants who already possess knowledge and contextual understanding.

The benefits of condensation must be assessed across the whole practice. Easier writing and maintenance are one benefit; faster recovery of shared direction by the model is another; the costs of interpretation, checking, and repair also enter the account. A phrase that reliably recalls fitting relationships can reduce coordination among scattered instructions; when a new distinction needs elaboration, longer writing, examples, and original material provide room for continued understanding.

Good condensation therefore has both **organizing and unfolding power**: it can bring practices in different places back into one relationship, and can elaborate its reasons and conditions where they matter. It retains distinctions that would change judgment and entrusts other details to the interpreter and environment currently able to bear them. Revising a set of core relationships can consequently change many related activities together.

Complexity is distributed across descriptions, interpreters, bodies, tools, and shared histories. A condensed division of labor must be able to function sustainably at an affordable cost and, when new problems arise, still make it possible to find and change the relevant relations. Literature thus becomes a means of revision through which we can return, rewrite, and generate new arrangements.

## Developing with a changing interpreter

**Model iteration and the evolution of a personal Harness have rhythms of their own.** A new generation of models can arrive while a person’s environment remains unchanged. The environment can undergo many revisions between model generations. The two processes meet in use. A more capable model can draw previously infeasible work from the same description. Provisions once written to compensate for earlier limitations can in turn constrain the new model.

This is one concrete form of reverse alignment. The person develops an understanding of how to create together with generative capacity; the model adjusts its contribution according to the personal description; and both reconsider who undertakes what. Work that previously needed item-by-item specification can gradually be entrusted to clearer purposes and relationships, giving the person's attention an opportunity to enter new perception, comparison, and creation.

External model upgrades and local development of methods support each other in the same practice. When explaining an improvement, retaining the models, tools, materials, and conditions of participation involved helps clarify which capacities came from new support and which relationships formed through shared work. The person's body, habits, and environment each change at their own pace; the personal description connects them in a time to which the participants can continue to return.

The interpreter’s progress becomes a condition for recursive improvement when it can change how subsequent progress is absorbed. Reassessing capability judgments in light of actual performance on existing tasks with the new model can then inform adjustments to the division of labor, supervision, and testing. Subsequent activity can show whether these arrangements are better at detecting new capabilities and reliably changing the division of labor. A model upgrade provides new external capabilities, creating an opportunity to improve the methods for absorbing them as well. The time I actually gain, my participation, and my ability to call on these capabilities sustainably each provide evidence for this improvement.

Yinyang's RSI therefore centers development on this person and their actual relationships of support. Literature makes self-understanding a readable work, philosophy explains why to cultivate in this way, model and engineering give it function, and embodied experimental philosophy lets consequences continue to participate in the argument. **Creation changes the work and the creator; when that change further improves how the next round learns, judges, and creates, recursive self-improvement acquires its own practical content.**

## Sources and their contributions

1. <a id="source-1"></a> John von Neumann, edited by Arthur W. Burks (1966), Theory of Self-Reproducing Automata, Lecture V, printed pp. 75–87. [Public scan](https://fab.cba.mit.edu/classes/862.16/notes/computation/vonNeumann-1966.pdf). Pages 75–77 discuss components and environment; pp. 78–80 the critical size of complication; pp. 84–85 the A/B/C reproductive organization; pp. 86–87 D and heritable variation; p. 79 and the later discussion connect descriptions with existing organization. This chapter develops a functional comparison of description and supporting environment from that account.
2. <a id="source-2"></a> Stephen Cole Kleene (1938), On Notation for Ordinal Numbers, §2, printed p. 153. [DOI](https://doi.org/10.2307/2267778). Effective construction using one's own index as a parameter.
3. <a id="source-3"></a> Yiannis N. Moschovakis (2010), Kleene’s Amazing Second Recursion Theorem, theorem statement on printed p. 190, and §1, Theorem 1.1, pp. 192–193. [Author's full text](https://www.math.ucla.edu/~ynm/papers/1602-002-1.pdf). Concrete constructions of effective self-reference and output of one's own description.
4. <a id="source-4"></a> Jürgen Schmidhuber (2006, v5), Gödel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements, §4.1, Theorem 4.1 (printed p. 11), §4.3 (p. 12), and §6.1 (pp. 15–16). [Version read](https://arxiv.org/abs/cs/0309048v5). The utility comparison includes the opportunity cost of continued search, and modification may concern the improvement program itself. This chapter borrows that problem structure to develop a person–model method grounded in interpretation, practice, and subsequent results.
5. <a id="source-5"></a> Roman V. Yampolskiy (2015), From Seed AI to Technological Singularity via Recursively Self-Improving Software, §§1–2, PDF pp. 2–4. [Paper](https://arxiv.org/abs/1502.06512). Distinguishes self-modification, improved performance, and change in capacity for subsequent improvement.
6. <a id="source-6"></a> Meghyn Bienvenu and Camille Bourgaux, Querying and Repairing Inconsistent Prioritized Knowledge Bases: Complexity Analysis and Links with Abstract Argumentation, §3. [Author's version](https://arxiv.org/html/2003.05746v5#S3); [Semantics appendix](inconsistency-tolerant-semantics.md). The semantics appendix develops the formal comparison; this chapter examines how such selection rules themselves become objects of revision.
7. <a id="source-7"></a> Git project, Git Glossary, entries including DAG, commit, branch, and merge. [Official glossary](https://git-scm.com/docs/gitglossary). Version ancestry gives technical meaning to historical location; actual materials establish the connection between versions and consequences in life.
8. <a id="source-8"></a> Jiang Zhang, Bing Yuan, and Qian Zhang (2026), Self-Referential Introspection in Large Language Models: The Critical Threshold for Recursive Self-Improvement, v2, 2026-09-18, §§3.3–3.4 and Appendices A–C, especially H1/H2 and Definitions A6, A8–A11. [Version read](https://arxiv.org/abs/2607.04277v2). The paper proposes a program construction for reading one's own description, simulation, evaluation, and modification. This chapter develops a coupled human–model version from its functional questions and distinguishes its practical argument from the premises needed for the formal conclusions.
