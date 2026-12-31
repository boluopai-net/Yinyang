# Yinyang

![A guide to writing philosophical prompts. Philosophical questions: worldview, epistemology, methodology. Personal philosophical understanding: philosophical position, ways of knowing, practical methods. Forms in the prompt: personal views, working models, methods of recursive self-improvement.](assets/yinyang-cover.en.png)

**Yinyang is a method for the self-directed design of one’s own environment.** You and a language model design your own working and living environment, then improve your approach to design through use. The repository provides **21 Skills you can install as needed**.

<!-- reading-cover:start -->
## Design Your Own Environment

How do you want to live? Which things are you willing to do yourself, and which would you rather hand over to a model? These choices determine how your environment should be designed. [*Core Views*](docs/references/docs/core-views.md) uses philosophical inquiry to ask why you make these choices, and logic to examine whether several reasons can hold together and which conclusions remain valid when the trade-offs change.

Psychoanalysis offers us a way to listen to ourselves. By looking at the requests you repeatedly make of a model alongside the arrangements it makes in response, preferences you had not previously expressed may come to light. With this understanding, you can write your own [“sinthome”](docs/references/docs/writing-a-sinthome.md), setting out how works, counterparts, and your environment can sustain a life and creative practice you want to continue.

Subject to applicable laws and regulations, first consider whether you can adjust the division of labor and agreements with the people involved. Next consider changes to software. Only then consider how you might adapt. **You decide what to change in your life and work, and design those changes with the model.**

Here, personal philosophy means writing that expresses personal views. You can start directly from existing writing and experience, work with a model to write [six working models](docs/references/formation/overview.md), put your chosen approaches into a global prompt and Skills, and then implement them with [tools](docs/references/docs/getting-started.md). If a change also improves how you and the model identify problems, choose approaches, and evaluate results in the future, it constitutes [personal recursive self-improvement (RSI)](docs/references/docs/creation-method.md).

<!-- reading-cover:end -->

<table>
<thead><tr><th width="480" align="left">Purpose</th><th width="480" align="left">Start here</th></tr></thead>
<tbody>
<tr><td>Read online</td><td><a href="https://boluopai.net/yinyang/en/">Essays</a> · <a href="https://boluopai.net/repositories/prometheus/en/">Appendices</a> · <a href="https://boluopai.net/yinyang/resources/en/">Resources &amp; Advice</a></td></tr>
<tr><td>Download the illustrated book</td><td><a href="https://boluopai.net/reading/yinyang.zh-CN.pdf">Chinese PDF</a> · <a href="https://boluopai.net/reading/yinyang.en.pdf">English PDF</a></td></tr>
<tr><td>Repository</td><td><a href="#skills-in-the-collection">Skill catalog</a> · <a href="README.md">简体中文</a></td></tr>
</tbody>
</table>

## The three chapters of the Core views

<table>
<thead><tr><th align="left">Chapter</th><th align="left">Question</th></tr></thead>
<tbody>
<tr><td><a href="docs/references/docs/core-views.md#worldview">Worldview</a></td><td>How do we understand the world and judge whether a claim accords with the facts?</td></tr>
<tr><td><a href="docs/references/docs/core-views.md#epistemology">Epistemology</a></td><td>How do people and models develop, test and revise their understanding through one another?</td></tr>
<tr><td><a href="docs/references/docs/core-views.md#methods-of-recursive-self-improvement">Methods of recursive self-improvement</a></td><td>How can an improvement change the way we make the next one?</td></tr>
</tbody>
</table>

The book brings philosophy, psychology, and engineering to bear on the same activity: what a person wants to do, how they take part, and what conditions let them continue. The essays draw on concepts and imagery from several traditions and explain their sources and use in context. The text takes a heterosexual perspective. Readers can contribute other experiences and sources through Issues.

<!-- repository-only:start -->
## Intended use and mental health

**Self-observation and environmental design.** You can draw on psychoanalytic concepts to observe what you say and write, and how these expressions become practical arrangements through a model. The aim is to revise those arrangements and how you design them. Your psychology need not change. Yinyang’s philosophy does not provide a method for revising psychological material.

**Psychological materials and psychoanalytic discussions.** The regular psychological materials provided in the repository consist mainly of resources such as psychological scales, [books and literature](docs/references/docs/psychological-readings.md), and instructions for using them. A separate [psychological support page](docs/references/docs/psychological-support.md) explains how to use a model to organize personal material, choose scales, verify scoring, understand statistical results, and find practical help. The scope and evidence for each resource and tool should be checked against its original source and instructions for use.

The parts concerning psychoanalysis in Yinyang’s Core Views, main text, and appendices reflect the author’s philosophical views and are **for reference only**. This project does not provide empirical evaluations of these discussions. Personal experiences and version histories can show how an approach developed and changed, but cannot establish that it will have the same psychological effects on others.

**Restrictions on use.** Yinyang must not be used for psychological self-help work, self-diagnosis, mental-health assessment, or treatment, and has not undergone systematic empirical evaluation for these purposes. Apart from the materials, tools, and instructions for use described above, this project provides no psychological services or support. For professional assessment or care, please seek help from a qualified professional. Project text and model output are not a substitute for professional services.

**User responsibility.** If, while conducting personal RSI, a user violates the restrictions on use above by using psychological tools provided in this repository, the user is solely responsible for any real-world consequences arising from their own psychological condition and that misuse.
<!-- repository-only:end -->

## Skills in the collection

Start with **yinyang-empty** if you want to build a personal edition of the method. It supplies writing guides and a structure for your own material. Choose the other packages according to the task. Each package guide lists the tools and companion Skills it needs. For example, to check a claim in a recorded lecture, use **video-subtitle** to locate the passage and **paper-retrieval** to find the paper it cites.

<!-- repository-only:start -->
### Install a package in Codex

Add the marketplace once, then install the package you want. For Empty:

```sh
codex plugin marketplace add boluopai-net/Yinyang
codex plugin add yinyang-empty@boluopai
```

After [installing in Codex](docs/codex.md), start a new chat. To install another package, substitute its name in the second command. For local teaching, install both **local-teacher** and **web-teacher**. Device access, external services, and credentials are configured separately. Keep personal material outside the plugin cache.
<!-- repository-only:end -->

### Develop personal methods

<table>
<thead><tr><th width="300" align="left">Package guide</th><th width="660" align="left">When to use it</th></tr></thead>
<tbody>
<tr><td><a href="skills/yinyang-empty/README.md">yinyang-empty</a></td><td>Develop six working accounts from materials you choose and keep your personal edition privately.</td></tr>
<tr><td><a href="skills/personal-environment-design/README.md">personal-environment-design</a></td><td>Start from an activity and connect the software, tools, and interactions it needs.</td></tr>
<tr><td><a href="skills/prompt-and-skill-lifecycle/README.md">prompt-and-skill-lifecycle</a></td><td>Connect instruction meaning, ownership, delivery, and evidence of use when authoring, auditing, and maintaining Prompts and Skills.</td></tr>
<tr><td><a href="skills/prompt-audit-orchestration/README.md">prompt-audit-orchestration</a></td><td>Audit instructions and execution relationships across learning, work, Web, and automation within the requested scope.</td></tr>
</tbody>
</table>

### Research, learning, and practice

<table>
<thead><tr><th width="300" align="left">Package guide</th><th width="660" align="left">When to use it</th></tr></thead>
<tbody>
<tr><td><a href="skills/research/README.md">research</a></td><td>Check the evidence, cite sources and explain what to do next.</td></tr>
<tr><td><a href="skills/paper-retrieval/README.md">paper-retrieval</a></td><td>Reconcile bibliography, editions, and full text to deliver verifiable scholarly material.</td></tr>
<tr><td><a href="skills/video-subtitle/README.md">video-subtitle</a></td><td>Retrieve source-linked, timed spoken text and check it against the original video.</td></tr>
<tr><td><a href="skills/web-teacher/README.md">web-teacher</a></td><td>Provide shared methods for course material, teaching, learning paths, and learning spaces.</td></tr>
<tr><td><a href="skills/local-teacher/README.md">local-teacher</a></td><td>Explain, review, and practice in a local environment, developing understanding through real work.</td></tr>
<tr><td><a href="skills/singing/README.md">singing</a></td><td>Prepare accompaniment, recordings, and reference performances for evidence-based singing practice.</td></tr>
</tbody>
</table>

### Coordinate models and browsers

<table>
<thead><tr><th width="300" align="left">Package guide</th><th width="660" align="left">When to use it</th></tr></thead>
<tbody>
<tr><td><a href="skills/agent-orchestration-master/README.md">agent-orchestration-master</a></td><td>Divide independent work among models, define the handoffs, and integrate the results.</td></tr>
<tr><td><a href="skills/model-conversation-relay/README.md">model-conversation-relay</a></td><td>Read an existing Web conversation to recover prior exploration, drafts and corrections for local work.</td></tr>
<tr><td><a href="skills/browser-relay/README.md">browser-relay</a></td><td>Use Web Access when Chrome is required. Otherwise prefer Ego Lite for browser work, including parallel work on independent pages.</td></tr>
<tr><td><a href="skills/model-upgrade-check/README.md">model-upgrade-check</a></td><td>Reconcile available models, purpose-specific selections, and actual consumers.</td></tr>
</tbody>
</table>

### Devices and everyday tasks

<table>
<thead><tr><th width="300" align="left">Package guide</th><th width="660" align="left">When to use it</th></tr></thead>
<tbody>
<tr><td><a href="skills/android-control/README.md">android-control</a></td><td>Operate your Android device through ADB and native interfaces, verifying actual effects.</td></tr>
<tr><td><a href="skills/chezmoi/README.md">chezmoi</a></td><td>Capture host settings in their source files and verify the applied configuration.</td></tr>
<tr><td><a href="skills/obsidian-sync/README.md">obsidian-sync</a></td><td>Maintain shared configuration, cloud copies, and synchronization across Obsidian vaults.</td></tr>
<tr><td><a href="skills/network/README.md">network</a></td><td>Diagnose DNS, proxies, website connectivity, and routing from host evidence.</td></tr>
<tr><td><a href="skills/clash-auto-switch/README.md">clash-auto-switch</a></td><td>Maintain Clash node selection, regional fallback, and DNS/TUN protection.</td></tr>
<tr><td><a href="skills/shopping/README.md">shopping</a></td><td>Compare products, prices, offers, and secondhand choices with inspectable evidence and conditions.</td></tr>
<tr><td><a href="skills/random-wheel/SKILL.md">random-wheel</a></td><td>Turn screenshot choices or named options into a speed-adjustable animated wheel with equal-probability random selection.</td></tr>
</tbody>
</table>

## Feedback and license

Use [Issues](https://github.com/boluopai-net/Yinyang/issues) to suggest ways to improve the design, recommend technologies worth adopting, or discuss other questions. Publish your own work independently. The project accepts feedback through Issues and does not accept pull requests.

Original material in the writings and the Empty package is covered by the [Yinyang Personal and Internal Use License](LICENSE). You may use and modify the material privately, including to assist paid work. Redistribution or offering it to others as a product or service requires separate permission. The other Skill packages use MIT. See [the repository license](LICENSE) for infrastructure and third-party materials.
