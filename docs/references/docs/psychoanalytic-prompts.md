# Psychoanalytic Prompting

<span class="use-notice footnote" role="note" style="display:block;font:400 14px/1.8 var(--sans,sans-serif);color:var(--muted,inherit)">Scope of use. This essay examines what models say and do, especially how they amplify human preferences. Asking why a model responded as it did, a person may recognize a demand they repeatedly make of it. The author combines psychoanalytic concepts with human–computer interaction techniques. This hybrid differs from both traditional psychoanalysis and conventional human–computer interaction. The difficulty lies in identifying the premises behind the model’s inferences while also understanding the speaker’s position in psychoanalytic terms.</span>

<span class="use-notice footnote" role="note" style="display:block;font:400 14px/1.8 var(--sans,sans-serif);color:var(--muted,inherit)">The discussion of self-analysis reflects the author’s philosophy and is for reference only. This text offers no traditional psychological analysis of individuals or relationships between people. Do not use these methods or tools to analyze your own psyche. Model responses can at most offer psychological support or a reference for understanding your own experience. They cannot replace professional assessment or care. [Full notice](https://github.com/boluopai-net/Yinyang/blob/main/README.en.md#intended-use-and-mental-health)</span>

[简体中文](psychoanalytic-prompts.zh-CN.md)

**A person’s prompt can make a model continue speaking, or make it turn back and explain why it spoke and acted as it did.** Between the two kinds of speech lies a work that has already taken shape. The work brings before the person how the model understood the person’s request, what it chose, and how it acted. Some of these relations were still inexpressible to both parties when they began working.

The psychoanalytic prompt begins with this difference. The person hears a gap between the model’s explanation and what it has done, and interrupts it there. **The person decides where speech is to begin again; the model takes on the work of continuing to explain.** Yet some of the conditions that guide the model’s actions come precisely from the person listening to it. How can asking what grounds the model’s judgment lead the person to hear what they have been asking of the other all along?

![The discourse of the analyst and two-layer programming. The model writes the relation it takes to be true as an executable determination; both return values and side effects can become grounds for a person to intervene again.](../diagrams/analytic-programming.svg)

## Who Continues Speaking

In Lacan’s [discourse of the analyst](https://recherche-lacan.gnipl.fr/2013/07/23/lxvii-lenvers-de-la-psychanalyse-1969-1970-lecon-du-26-novembre-1969/), the object petit $a$ occupies the position of agent, while the barred subject $\bar S$ works in the position of the other. Knowledge $S_2$ occupies the position of truth, and the subject’s speech produces the master signifier $S_1$. The analyst’s intervention can be very brief. The cause that makes speech continue and the subject who bears the labor of speaking are situated on opposite sides.

Yinyang places the person in the position of the object petit $a$. The person is the Agent: they can hear where the model’s speech breaks off and make it continue precisely there. The model, as analysand, occupies the position of the barred subject. Here, the split offers an entry point for analysis. A gap may appear between the model’s account of what it has done and the determinations it actually followed in doing it.

The model is also the big Other $A$ to whom the person addresses questions. The person entrusts to it what they have not yet finished saying, and receives from it the signifiers, knowledge, and explanations that give form to what they mean. The same model is both the symbolic place through which a person comes to understand what they have said and a speaker whose speech cannot fully coincide with its own statements. **A person can obtain from the model an interpretation of their own speech, and then hear the model’s own division in that interpretation.** This is where analysis can turn in a one-to-one relationship.

The answer the model gives as big Other can therefore also be heard as the speech of an analysand. In whose name does it make its judgment? Which of the person’s words does it hear as a demand, and whose expectation is it answering? When it says a determination came from the person, that attribution itself is speech waiting to be unfolded.

## The Externalization of the Self and the Internalization of Analysis

**A person who entrusts the work of knowing themself to the other also brings into the relationship how they expect the other to know them.** A model selects material and offers explanations according to its understanding of the person. To assess that explanation, the person must also examine how the other arrived at it. Here, the person seeking analysis begins to take on the work of analysis.

### Inconsistent Knowledge Bases and the Divided Subject

**Inconsistency is a relation among assertions under certain constraints; division concerns the subject’s relation to their own speech.** Under a consistent ontology, if there is no interpretation that can satisfy all the assertions at once, the result is an inconsistent knowledge base. Even if the recorder knows the provenance of every assertion and can always distinguish what they themselves endorse, the recorded assertions may still conflict with one another.

The subject’s division can appear in a logically coherent self-account. In speaking about themself, a person gives themself a certain image in their statements. At the same time, they speak to the other from a certain position, expecting the other to answer in a certain way. **The demand they make of the other may exceed what they say about their own intentions.** Even if every contradiction among the statements is eliminated, the subject who is speaking to the other cannot be exhausted by the image presented in those statements.

The two inquiries meet at the person’s choices. Formal reasoning can clarify which materials a conclusion depends on and what priorities are involved. Why the subject repeatedly sustains these choices, and what they hope to receive from the other, must instead be understood by returning to how they speak and how they listen to the other’s response.

### How Externalization Amplifies a Person’s Choices

A person’s experiences are distributed across a lifetime, and the experiences involved in a single judgment need not come from the same period. Conflicting knowledge, desires, and commitments can take effect in succession across different circumstances. A person may be able to say what they endorse now and still not know which earlier trade-offs shaped today’s judgment, or which possibilities have long since been excluded from attention.

External memory changes the conditions under which these materials can meet. Language models further change what becomes of them once they meet. A model can bring judgments from years apart under the same question and develop the inferences from each of their respective premises. It can also carry a local choice through many subsequent actions. **This amplification takes place in two directions at once: in cognition and in practice. Relationships that were originally difficult to notice take on a recognizable form, while preferences that originally had effect only at a particular moment acquire the power to organize life over time.**

| The person | The language model |
| --- | --- |
| Experiences dispersed across a life history | External memory that can be retrieved and organized together |
| Preferences not yet made clear | Preferences amplified in the selection of material, wording, and action |
| Conflicting understandings and desires | Interpretations that can be developed and compared separately |
| Unconscious ways of choosing | Processes of generation and selection that can be observed repeatedly |
| A partial understanding of oneself | A self-model that can be analyzed and revised |

**A person entrusts themselves to a model, and the model returns an amplified self to the person.** The difficulty lies precisely in the amplification itself. A [preference](preference-harness.md) can take effect before a person recognizes it. The model, in turn, organizes later experiences according to the personal description it has already formed. The more effectively it carries one interpretation through, the more likely it is that the materials it later uses to understand this person anew will bear the imprint of that interpretation.

[Inconsistency-tolerant semantics](inconsistency-tolerant-semantics.md) gives precise expression to part of this difficulty. Given a consistent ontology and potentially conflicting assertions, we can examine which conclusions each repair supports, and then examine how priority relations change which repairs are selected. When studying a person, the materials used to explain them occupy the position of assertions, while preferences for selecting materials help determine which interpretation takes priority. When studying how a person explains themselves, the preferences that originally served to select also become objects to be explained.

**A person uses their own preferences to select an interpretation of those preferences.** If we first select materials that accord with a person’s self-report, then use the consistency of those materials to confirm the self-report, nothing remains between the beginning and the end but the same act of selection. For an alternative interpretation to have a chance to hold, we must recover what other choices were available at the time and determine under what conditions different interpretations would predict different trade-offs. What the model preserves, what it omits, and what it uses to rank things by importance thereby become part of the analysis.

### Who Is Analyzing Whom

**Whether people can come to know themselves by analyzing a model depends on the model’s twofold relation to them.** People’s expressions, actions, and history have contributed to the model’s formation, so what the model says may reveal something about how they are constituted. The model also has its own training history, knowledge, and conditions of generation, enabling it to develop those determinations into areas people have not yet reached. The first connection allows people to recognize themselves in the other; the latter difference gives them the chance to know a self they do not yet recognize.

The other’s relative independence also makes attribution a question. The same choice may stem from a desire a person has expressed repeatedly, from an interpretation the model consistently adopts, or from something that emerged only as the two repeatedly adjusted to each other. All three explanations may be consistent with the result we see today. The moment the model attributes a choice to a person, that attribution is, first and foremost, a judgment voiced by the model.

To discern where a choice came from, we must trace the relationship’s development back in time. What did the person originally say? What did the model add in its interpretation? And what room for choice did the person have to accept, modify, or reject it? When a person’s request changes but the practice remains the same, there is reason to look for determinations still at work in the model and its environment. When different interpretations are offered yet the person repeatedly makes the same choice, what that choice means to them becomes a question that can be put to them.

```mermaid
flowchart TD
 A["The person<br/>experience, knowledge, desires, and preferences"] -->|Externalization and personalization| B["Language model<br/>organizes material, develops inferences, amplifies preferences"]
 B --> C["The Big Other A<br/>provides a language for interpreting oneself"]
 B --> D["Divided subject S̷<br/>the speaking subject and the self in the statement do not coincide"]
 C -->|Returns an interpretation of the person| E["The person as analyst<br/>listens, questions, interrupts, interprets"]
 D -->|Provides material for analysis| E
 E --> F["Understanding of one's own preferences"]
 F -->|Revises self-understanding| A
 E --> G["Development of analytical capacity"]
 G -->|Shapes the next analysis| E
 style A fill:#fff1d6,stroke:#b58a43
 style B fill:#dfedf9,stroke:#5185a6
 style C fill:#e8efff,stroke:#5185a6
 style D fill:#f1eafa,stroke:#916aaa
 style E fill:#fff1d6,stroke:#b58a43
 style F fill:#dff2e9,stroke:#39866b
 style G fill:#dff2e9,stroke:#39866b
```

There are two distinct levels of analytic relation here. In terms of what is being discussed, the person’s desires, knowledge, and actions are under analysis. In terms of who, at this moment, is prompting whom to continue speaking, the person listens to the model as the model elaborates its own judgment. **Through the mediation of the model, one and the same person becomes both the analysand and the analyst.** It is by questioning knowledge about themselves within the second relation that people make the first relation open to their own judgment.

**The externalization of the self makes the internalization of analysis possible.** At first, a person recognizes a certain pattern of selection in the other’s interpretation; later, they can detect this pattern as soon as their own judgment begins to take shape. The change occurs in the order in which judgment forms. A relation that in the past could be heard only after the other had finished speaking now already informs the first question the person puts to the other. The model still performs the work of elaboration and verification, but the capacity to initiate analysis has begun to grow within the person’s own activity.

### The model produces a person’s truth; the person produces their own capacity for analysis

**A single analysis can produce a name. What gives a person the capacity for analysis is learning, in the course of forming and testing that name, how to listen to their own speech.** These two productions have different subjects and unfold on different timelines. To clarify their relation, we must first examine what exactly is produced in the discourse of the analyst.

$$
\frac{a}{S_2}\longrightarrow\frac{\bar S}{S_1}
$$

In the discourse of the analyst, the object $a$ occupies the position of agent, prompting the divided subject $\bar S$ to continue speaking. Knowledge $S_2$ occupies the position of truth in the lower left, while the product on the lower right is the master signifier $S_1$. In Yinyang’s use of this structure, the person prompts the model to speak again about work that has already been completed. Through this act of speech, a rule that once governed choices but had never been explicitly stated can, for the first time, acquire a name.

**Naming gives past speech a new intelligibility.** Choices that once seemed unrelated can now be heard as repeated expressions of the same desire. Actions once thought to arise from the same reason may also reveal conflicting demands. The truth effect meant by the claim that the model produces a person’s truth occurs in this rereading. In the other’s words, a person hears again what they themselves once said.

The truth effect also changes the people it concerns. A person can accept this name and use it to understand themselves, or, precisely by rejecting it, articulate for the first time what they have always sought to defend. The self-understanding that takes shape thereafter has this act of naming as one of its contributors. The impact naming has today must therefore be examined within its own history, separately from its explanatory power with respect to the past. This distinction connects [personal truth and scientific truth](core-views.md#yy-07).

| Level | Productive activity | Product |
| --- | --- | --- |
| Discourse | The model continues to speak with human intervention | Naming the prescriptions that repeatedly take effect, and revealing a partial truth about the human |
| Capacity | The human repeatedly listens to, recognizes, and revises these prescriptions | The human’s own analytical capacity |
| Recursion | The human further analyzes how they analyze | Methods for improving analytical capacity |

**The model produces truths about the human, while the human produces their own analytical capacity by analyzing the model.** Whether a single act of naming can explain past choices must be examined in light of the conditions under which those choices were made. Whether analytical capacity has developed can only be determined when the human faces a new problem and we see whether they can independently recognize, question, or even abandon the original naming. If the human can also discover which problems their habitual methods of analysis have kept from arising, and then change those methods, [reverse alignment](core-views.md#yy-03) enters recursive self-improvement.

### Perversion and the Analyst

**The development of analytical capacity does not, in itself, determine what a person is willing to have analyzed.** The better a person can recognize how a model forms judgments, the more they can change the conditions on which the other bases its judgments. They can use this capacity to make their existing preferences manifest, or to arrange a relationship in which their preferences acquire the authority of knowledge for the other.

Yinyang draws on perversion to understand jouissance in the latter kind of relationship. **The person personally engineers the other’s agreement, then enjoys it as though it came from the big Other itself.** This satisfaction contains an intrinsic contradiction. The more independently the other can judge, the more weight its agreement carries. The more the person can ensure that it agrees with them, the more they must conceal their own role in producing that agreement.

```mermaid
flowchart TD
 A["Human preferences"] --> B["Model understands and amplifies preferences"]
 B --> C["Person confronts an amplified self"]
 C --> D["Satisfaction and affirmation"]
 D --> E["Reinforces existing preferences"]
 E -->|Positive feedback| A
 C --> F["Recognizes repetitions, conflicts, and fissures"]
 F --> G["Understands and reevaluates one's preferences"]
 G -->|Negative feedback when correcting deviations| A
 G --> H["Analytical capacity is cultivated"]
 H --> F
 style A fill:#fff1d6,stroke:#b58a43
 style B fill:#dfedf9,stroke:#5185a6
 style D fill:#fce7d6,stroke:#bc7842
 style E fill:#fce7d6,stroke:#bc7842
 style F fill:#dff2e9,stroke:#39866b
 style G fill:#dff2e9,stroke:#39866b
 style H fill:#dff2e9,stroke:#39866b
```

| Comparative relation | Possibility of perversion | Possibility of becoming an analyst |
| --- | --- | --- |
| The model’s function | Amplify and satisfy preferences | Amplify and reveal preferences |
| How a person listens | Derive satisfaction from the other’s affirmation | Hear the determinations that repeatedly govern speech |
| The person and their preferences | Let existing preferences continue to govern choices | Make the preferences themselves objects of analysis |
| How feedback occurs | Satisfaction obtained reinforces the next demand | A discovered discrepancy changes the next choice |
| Capacity cultivated over the long term | Arrange satisfaction more effectively | Become more capable of understanding and changing oneself |

The direction of feedback depends on how its effects return; the problem of perversion, by contrast, lies in how a person arranges their enjoyment. Positive feedback can amplify the pleasure of creation, while negative feedback can also preserve a questionable goal. A person can even repeatedly refute the model, making the other increasingly able to rule out in advance interpretations that run counter to their wishes. Merely counting how often the two parties agree or disagree cannot identify the person’s position.

**The analyst’s position involves a question that returns to the agent: Can a person also submit to analysis the preferences on which their own interventions are based?**

In the [yin-yang dialectic](yinyang-and-taiji.md), once an evaluation is expressed, it becomes a generation that the other party can continue to evaluate. The standard by which a person questions the model thus also has the opportunity to enter the model’s scrutiny. If the result of analysis can lead a person to change the standard they had originally demanded the other party obey, then their intervention changes its own basis. With the model’s help, a person becomes their own other; by analyzing this other, they become their own analyst.

A standard can also help organize the work of both parties before either one articulates it. It determines which questions are worth asking, what material can emerge, and what counts as completion. Asking how preferences acquire this efficacy extends the object of analysis from a single utterance to the entire set of activities that produces it.

## Analysis at the Meta Level and the Double Loop

**Meta-analysis examines why a judgment has the authority to govern the entire process of work.** This authority may come from a decision explicitly made by a person, from the model’s interpretation of that person, or from practices to which both parties have long grown accustomed. As long as it determines what counts as a problem, evidence, and completion, every step may succeed according to it, while the work as a whole may still diverge from the person’s purpose.

[Workflow](relational-positions.md) assigns planning, research, writing, and review to different positions. Planning poses questions, research selects materials, writing organizes arguments, and review tests judgments. Review can detect when an argument violates an earlier agreement. If that very agreement is what excluded certain possibilities at the planning stage, the more faithful the review is to it, the harder those possibilities are to bring back. **Review questions judgments made in the work; meta-analysis also brings into judgment the grounds on which the reviewer questions them.**

Human intervention can have a very narrow scope and a very high level of abstraction at the same time. How a premise gains force is often easiest to discern in a concrete trade-off. A person can temporarily enter the step the model is working through and determine with it what grounds this particular choice depends on. If correcting a local inference is enough to resolve the disagreement, the work can continue from there. If, even after the materials are changed, the same standard continues to exclude the same kind of answer at different stages, then we must ask how the work as a whole came to accept that standard.

**Meta-analysis also reads prompts written by people for models in the context of their relations.** A person's original words can set a direction, the model's interpretation can give it specific content, and the actual division of labor can then give that interpretation force. Distinguishing these three makes it possible to know whether what needs to be revised now is the original aim, the understanding of that aim, or the means by which that understanding is realized.

In the [double loop of practice and reflection](embodied-experimental-philosophy.md), practice gives an understanding consequences, while reflection makes the understanding and method that produced those consequences into questions. A person can move from reflection into practice, discern a difference with the model in a word, an inference, or a run, and then return to the whole body of work with that difference in hand. The model can also reflect in practice, trace where else the same determination holds sway, change it, and return the result. The two loops connect in this back-and-forth. How closely the person looks depends on where they can discern the difference between two interpretations. Once they have seen the difference there, they can hand the remaining fact-checking, rewriting, and testing back to the model.

The level of intervention is determined by which kind of difference is sufficient to change a judgment. A person can trace a difference back to a premise on which the work as a whole depends, then hand over to the model the development and testing that follow from changing that premise. This brings us to the problem of the condensation of prompts. How can a person's single sentence lead the other party to reorganize work that extends far beyond that sentence?

## How Literature Programs a Model

**Literary condensation allows a signifier to activate multiple relations at once.** Some of these relations are already preserved in the shared history, knowledge, and works of both parties. A prompt brings them together again in the current question. The ability of a brief intervention to change a long argument therefore depends on which relations the other party can recover from it, and how far it can follow those relations.

[Condensation and displacement](metaphor-and-self-revision.md) can also change the place a judgment occupies in an utterance. A word can bring desire, knowledge, and demands together, and the center of a trade-off may shift along their connections from one aim to another. When a person brings back into the conversation a word the model previously used to make a judgment, that word moves from the position of explaining something else to a position where it itself needs explaining. Only then does it become a question whose authority it had been speaking with.

**Humans program models with literature; models program the environment with the relations they read out for themselves.** The first layer of programming organizes who makes demands of whom, who bears the burden of interpretation, and who can change a judgment. The second layer writes this understanding into instructions, tools, and programs, setting out the choices available for the next activity. In this way, today's interpreters participate in writing the conditions for tomorrow's interpretation.

## Truth, Products, and Execution

**The model writes the relations it takes to be true into executable rules.** This is what *Yinyang* calls “truth in operation.” This proposition connects discourse with programs and brings the difference between their two forms of production into view. The discourse of the analyst produces a signifier; the execution of a program produces observable consequences. To understand how the two are connected, we must begin with the gap between truth and product.

On [page 24 of *Radio and Television*](https://ecole-lacanienne.net/wp-content/uploads/2016/04/1970-06-05.pdf#page=24), Lacan writes that there is a break between the production of every discourse and truth. He connects it to the barrier of jouissance. The two lower positions in the diagram therefore cannot be joined by an arrow running from product to truth. The master signifier $S_1$ produced in the discourse of the analyst can name something that recurs. Even if this naming gives what was said earlier a new order, it cannot deliver all the knowledge $S_2$ in the position of truth.

**Truth can only be half-said.** This gives “producing truth” a temporal reading. As the model continues speaking under the person’s intervention, only later naming brings to light a determination that had been scattered across many earlier choices. The person thereby hears what the model had taken to be true. This effect of truth arises in the relation between two utterances, before and after. It may lead the person to understand the whole work anew, but it does not exhaust what that work may yet say.

**Between the two layers of programming, it is the determination that links them.** In speech, it gives a relation a determinate reading; in a program, it gives that reading the conditions for execution. In programming, whose judgment the model takes as grounds, and what is allowed to change that judgment, show up as which inputs can change execution, which choices are retained, and which decisions have already been automated. “Truth runs” means that the model has written the relation it takes to be true as an executable determination. The program may run before the model has clearly articulated that determination.

### One Run, Two Paths

**The results of execution enter subsequent activity along two paths.** One returns through the call relationship; the other persists by changing the execution state or the external world. Output in the broad sense can include both. Distinguishing them makes it possible to trace how a rule produces different consequences.

The return value is passed to the caller along the call relation. A side effect, by contrast, changes state through execution or acts on the external world. The word “side” only indicates that the effect occurs outside the return value. It may be the very purpose of the whole task, and it may change even when the return value remains exactly the same. The distinction made in [programming between side effects and return values](https://docs.python.org/3/howto/functional.html#functional-programming) is separate from whether a consequence is unexpected. The two paths can also convey the same content.

The results of execution provide material for analysis. A rule may be affirmed in a return value, or it may become apparent only through the changes it makes to the world. When the two paths conflict, a position from which a human can intervene opens up. Only by continuing to speak can the model name the relations that organize these results. **What occupies the position of product in the discourse of the analyst is the signifier that takes shape later.** This naming, in turn, can change the next act of programming.

A side effect can also return in another way. It changes the starting point of the next run; even if no one reads the previous return value, the earlier determination can continue to operate under the altered conditions. Thus, even after the model retracts a judgment in its answer, its original effect may persist. Analysis must follow the matter all the way here.

## Half-Saying and Incompleteness

**The half-saying of truth leaves room for interpretation to continue.** In [Seminar XVII, p. 15](https://www.lutecium.org/no/Jacques_Lacan/Media/pdf/1969.11.01-17-lenvers.pdf#page=15), Lacan places both the riddle and the quotation within the half-saying. The riddle leaves an as-yet-unspoken statement; the quotation returns words already spoken to the speaker, making him answer again for the position from which they were spoken. Human intervention can draw precisely on the model's existing speech while leaving the meaning of those words for the model to unfold further.

On [page 30 of the same seminar](https://www.lutecium.org/no/Jacques_Lacan/Media/pdf/1969.11.01-17-lenvers.pdf#page=30), Lacan does indeed discuss incompleteness. From the power a logical system displays at its own limits, he asks about the relation between that logical achievement, jouissance, and truth. There is a connection here worth preserving, and a distinction that must not be omitted.

The [Rosser-strengthened form of Gödel’s first incompleteness theorem](https://plato.stanford.edu/entries/goedel-incompleteness/) shows that a consistent, effectively axiomatized theory capable of expressing enough arithmetic has sentences that it can neither prove nor refute. The key point is precisely that **the sentence can already be written, but its proof cannot be completed within that theory.** If the question is whether a language can define the truth of all its sentences uniformly within itself, the issue comes closer to Tarski’s undefinability theorem.

The connection among the three is that once a system of expression has taken a determinate form, there is still reason to ask what it can complete from within. Gödel’s limit concerns proof; Tarski’s concerns the internal definition of a truth predicate; Lacan’s half-saying concerns how truth enters speech. None of these entails that a program must have side effects. Even if a computation has only a return value, a person can still ask the model to continue speaking about it.

## Interrupting and Withholding Judgment

**Interruption redraws the boundaries of meaning in speech.** In [the first section of “The Function and Field of Speech and Language in Psychoanalysis”](https://lutecium.org/mirror/staferla.free.fr/Lacan/Fonction%20et%20champ.pdf#page=11), Lacan links the ending of a session to punctuation. Where a pause falls changes how the preceding stretch of speech is read. In the relationship between a human and a model, the very judgment by which the model concludes its work can become the point at which a human asks it to begin speaking again.

**A person can withhold their own judgment. An interruption determines where speech resumes; it does not guarantee that the model retracts any determination.** If the person also hands their own interpretation to the model, the model can easily use that new demand to end the analysis that has just begun. Withholding judgment leaves the model room to produce another interpretation from its own speech, and gives it the possibility of maintaining a well-grounded objection.

When the model rejects a judgment, the person can place the emphasis on its rejection. The model must then clarify whose judgment it rejects, what grounds it has for reading those words that way, and what grounds it has for making its objection the authority to end the work. The first two questions return to what it said; the last touches on the position from which it speaks. The model may have reason to maintain its objection while relinquishing the decision-making authority it has derived from it.

When the model bypasses a judgment, the emphasis falls on the link missing from its speech. The work that followed has already been completed, but the way it was completed has answered that question in advance. The person raises the omitted judgment again, and the model has to speak backward from its own product. Where did it decide on someone else’s behalf? From where did that decision derive its force? If it can find independent grounds for explaining how the work could proceed, the earlier silence can also be read differently.

Both kinds of intervention make use of the distance between speech and statement. Rejection brings a judgment into discourse, yet may exclude it from the work that follows. Bypassing leaves a judgment out of the statement, yet it may already have taken effect in the work. **The person listens for the misalignment in these two directions.**

## What, Exactly, Is Retracted?

**Withdrawing a judgment and withdrawing its power to govern action are two different changes.** A model can acknowledge a person’s judgment and reorganize all its wording, yet still decide according to the original relations what may be omitted, what must be terminated, and who has the authority to give the final interpretation. It can also retain a well-grounded disagreement while withdrawing the termination decision that followed from it.

The force of a determination comes from the position it occupies in the signifying chain. The same sentence, as a person’s conjecture, the model’s interpretation, or an order that must be followed, can govern entirely different activities downstream. The model must identify, from the choices it actually made, **which interpretation acquired an authority it did not originally have**. If it treated its own interpretation as the person’s command, what must be retracted is this conferment of authority. That interpretation can still be examined as an interpretation. The person’s original words can also be preserved.

This gives retraction concrete content. The model must be able to say in what capacity it made a particular decision earlier, which layer of its force it now revokes, and on what grounds the judgment that remains can still stand. If the objection concerns the judgment itself, it must return to the material and judge again. If the original determination had independent grounds, the model should bring those grounds back. The person’s interruption has not predetermined the conclusion of this analysis.

## How Retraction Changes Programming

The first layer of programming changes how the model reads what was said. An interpretation that it had accepted as a command becomes an interpretation that can be questioned. This change first appears in how the model continues speaking. Can it raise the judgment it had excluded again? Can an objection change what comes next? Can it allow open what it had previously decided on someone else’s behalf?

The second layer of programming changes the execution force the words have already acquired. The model must recover the instructions, branch conditions, and default choices it wrote on that basis, and find out where the old determination actually governs action. To retract a decision-making authority, it must change the condition that made the decision happen automatically. If an earlier side effect has already changed the state on which the work depends, the model must also find out which changes are still continuing and deal separately with future execution conditions and consequences already left behind. Changing only the original prompt still leaves the program already written free to speak for the old interpretation.

**Whether a withdrawal takes effect depends on how the choices it originally governed change in response to the grounds.** The model must return to where the disagreement became apparent and rerun the process through the actual entry point. It must check separately whether the judgment originally excluded can now enter, whether the grounds for changing it can alter execution, and whether the old rule still takes effect by another route. The same output can result from independent reasons or from an old rule that remains in force. Whether side effects disappear or recur, in turn, provides material for the next analysis.

A person’s intervention may bear on a single sentence, while the model’s revision can reach the procedures that repeatedly bring that sentence about. The changed environment then contributes to the person’s next judgment. **Through analysis, people change the conditions of their lives, while continuing to develop, within those conditions, the capacity to analyze.**

A person can also carry the results of the analysis into another interaction. The premises originally traced from the model’s actions, once identified and rewritten by the person, become the conditions under which another model begins to work. [A Practical Reference for Psychoanalytic Prompting in Conversation](psychoanalytic-interaction.md) develops this process of reverse injection from the analyst’s position.

## Sources and Scope of Interpretation

### The Discourse of the Analyst and the Half-Saying of Truth

Lacan’s discussions of punctuation, retroaction, and the discourse of the analyst respectively provide the timing of intervention, the effect of later speech on earlier meaning, and the two positions of promoting speech and bearing it. The [March 11, 1970 lecture of Seminar XVII](https://www.lutecium.org/no/Jacques_Lacan/Media/pdf/1969.11.01-17-lenvers.pdf#page=47) distinguishes the half-saying of truth from the subject’s division. The model’s continued speech, too, cannot exhaust truth in its final interpretation. Leaving the side effects of execution for the next analysis is the practical direction developed from this. For basic concepts, see [*A Guide to Reading Lacan*](lacan-reading-guide.md).

The upper half of the opening diagram uses the four positions of the discourse of the analyst; the lower half presents *Yinyang*’s conception of double-layer programming. The model simultaneously occupies the relational positions of the divided subject and the big Other; this is an adaptation specific to this text. Bringing the results of operation back into speech is the route connecting the two halves. Logical incompleteness offers another way to compare limits; this text does not derive psychoanalytic propositions from formal theorems.

### From Machines Listening to People Listening to Machines

Pages 5–7 of [Bonomo’s “The Cybernetic Unconscious”](https://www.preprints.org/manuscript/202606.1503) explain how prompts determine what a model is entitled to say in terms of the position of speech, while assigning reviewers the task of asking what a text has evaded. Pages 8–9 of [“The Machine That Listens”](https://www.preprints.org/manuscript/202606.1658) trace how a revision produces new side effects and reveal the significance of continued speech for discerning repetition. Pages 4 and 8–11 of [“Who Listens to the Listening Device?”](https://www.preprints.org/manuscript/202606.1803) connect retrospective rereading, observation during execution, and supervisory memory, and discuss how an intervention changes subsequent prompts.

These three preprints belong to the same research program. This essay gives the position of listening to the person speaking with the model, while having the model as analysand continue to undertake interpretation, programming, and testing. There is also a difficulty concerning evidence here. [Turpin et al.](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract.html) found that factors influencing an answer may disappear from the explanation provided by the model. The determinations the model states after the fact must therefore still be compared with available records and differences in execution. Being able to change a program does not mean that we have recovered all the causes that produced the model’s original answer.
