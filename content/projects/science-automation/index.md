+++
title = "Science Automation: Architectures, Autonomy, and Grounding"
weight = 5
date = 2026-03-01
draft = false
summary = "A comparative study of four agentic science systems: how orchestration, human roles, and physical grounding shape what scientific automation can achieve."
card_image = "auto-science-icon.png"
categories = ["Research", "Seminar"]
tags = ["Science Automation", "AI for Science", "Multi-Agent Systems", "LLM Agents", "Human-AI Collaboration", "Embodied AI"]
[params]
featured = true
weight = 5
showInPostList = true

[[params.deliverables]]
name = "Full report"
url = "science-automation-report.pdf"
kind = "pdf"
+++

**Scientific automation depends on the architecture around a model: how it plans experiments, uses tools, checks evidence, and interacts with the world.** In this seminar study, I compared four agentic science systems and examined where human judgment remains essential.


![Architectural comparison of The Virtual Lab, Virtuous Machines, The AI Scientist-v2, and LabOS.](assets/architectures.png)

*Figure 1 from my report. Four ways to organize scientific work: specialist meetings, a hierarchical agent team, experimental tree search, and a digital/physical laboratory interface. These are diagrams of published systems, not systems implemented in this seminar.*

**My contribution:** literature analysis, architectural comparison, and synthesis in a report authored by me, Nikita Maurer. The reviewed systems and their experimental results belong to the cited research teams.

**Context:** seminar *AI4Code Assistance* - Topic: **Science Automation / AI for Science** - Report: *Architectures of Agentic Science: Power, Human Roles, and Real-World Grounding*.


## Why this question matters

Automating code generation or data analysis is only part of scientific work. A research workflow must also choose questions, design tests, interpret unexpected outcomes, and connect conclusions to evidence. These demands become especially visible when a digital agent must interact with a physical experiment.

I organized the study around two questions:

1. **What can agentic science systems accomplish, and which architectural features support their capabilities?**
2. **What role should humans play as scientific workflows become more autonomous?**

Physical grounding runs through both questions. A system that writes and executes experimental code has different capabilities from one that guides a person in a laboratory or directly controls experimental equipment.

## What I contributed

I brought four representative systems into one comparison: **The Virtual Lab, Virtuous Machines, The AI Scientist-v2, and LabOS**. For each, I examined its architecture, capabilities, operational constraints, and human involvement, then synthesized recurring design patterns and limitations.

The report's comparison uses four axes—**scalability, generality, autonomy, and grounding**—with three qualitative levels per axis. I used this lens to distinguish organizational flexibility from domain breadth, and independence from physical interaction.

The deliverables are the written report and seminar presentation. This project demonstrates research synthesis and systems reasoning; it contains no reported implementation, reproduction study, or new robot experiment. The autonomy-role taxonomy discussed later is credited to Feng, McDonald, and Zhang, rather than presented as my invention.

## A framework for comparing scientific agents

**Table 1: Three Levels of System Powers**

| Criterion | Level 1 - Bounded | Level 2 - Adaptive | Level 3 - Open |
| --- | --- | --- | --- |
| **Scalability** | System scale is fixed or manually configured before execution | System can adapt through workload-aware coordination | System autonomously adapts in response to emerging requirements |
| **Generality** | Applicable to narrow domains; strong assumptions | Supports interdisciplinary domains and most stages of research | Domain-agnostic and task-general |
| **Autonomy** | Human-in-the-loop operation where the system acts as execution tool | Human-on-the-loop operation; humans set goals and oversee progress | Human-out-of-the-loop; humans provide high-level intent or constraints |
| **Grounding** | Operates entirely in computational environments with no embodiment | Interfaces indirectly with the physical world | Directly embodied or tightly coupled to experimental environments |

*Table 1 from the report. “Bounded,” “Adaptive,” and “Open” describe architectural and operational properties.*

| Axis | What I examined | Why it matters |
| --- | --- | --- |
| **Scalability** | Whether agents and coordination are fixed, workload-adaptive, or reorganized during execution. | More agents alone do not establish better coordination or more useful research. |
| **Generality** | Dependence on a domain, its tools, data, and experimental interfaces. | A broadly described agent may still require a narrow execution environment. |
| **Autonomy** | Which decisions are delegated, and when humans intervene. | Independence and scientific reliability must be evaluated separately. |
| **Grounding** | Whether feedback comes from code, external experimental results, or ongoing physical interaction. | Executable reasoning needs an interface to the phenomena it studies. |


## Four architectures, four ways to close the research loop

| System | Coordination pattern | Evidence and execution setting | Human role and boundary |
| --- | --- | --- | --- |
| **The Virtual Lab** | A principal-investigator agent coordinates specialist agents and a scientific critic through meetings. | Computational nanobody design with experimental validation by the research team. | Humans supply high-level feedback and perform wet-lab validation; the agents do not autonomously operate the physical lab. |
| **Virtuous Machines** | A master agent coordinates subordinate agents, tools, and iterative research tasks. | Online psychological studies, including new data collection from 288 human participants reported by the authors. | Interaction with real participants through digital experiments; this is not robotic embodiment. |
| **The AI Scientist-v2** | An experiment manager directs agentic tree search over experimental code paths, with feedback on results and figures. | Computational ML research and manuscript generation; its authors report one of three submitted manuscripts exceeding a workshop acceptance threshold. | High autonomy within a computational workflow; workshop-level evidence does not establish general scientific competence. |
| **LabOS** | A digital agent team and tool ecosystem connect to laboratory perception and XR interfaces. | Laboratory assistance linking computational planning to observations and guidance during physical work. | Human–AI collaboration in the wet lab; physical interfaces do not establish unrestricted autonomous laboratory control. |


### The distinction most relevant to robotics

Grounding is more specific than having “real-world” results. The Virtual Lab's proposals receive physical validation, but that validation is mediated by humans. Virtuous Machines collects observations from real people through online interfaces. The AI Scientist-v2 executes computational experiments. LabOS brings laboratory observations into an ongoing guidance loop.


## Findings: what the comparison supports

![Qualitative four-axis comparison of the four systems from the report.](assets/qualitative-comparison.png)

*Figure 2 from my report. The shapes summarize ordinal judgments about scalability, autonomy, generality, and grounding.*

The study identifies recurring patterns worth examining when designing scientific agents:

- **Iterative research loops:** propose, execute, inspect outcomes, and refine rather than generating a single answer.
- **Explicit orchestration:** managers, task decomposition, and defined interfaces coordinate work across agents and tools.
- **Critique and feedback:** reviewers and critics provide opportunities to detect errors, though their presence alone does not prove correctness.
- **Tool integration:** scientific capabilities depend on the available software and experimental interfaces, including how newly generated tools are checked.
- **Grounded feedback:** observations can challenge a plan, but the strength of that feedback depends on how experiments are executed and interpreted.

These are qualitative conclusions from the selected systems. The study does not isolate the causal effect of any component through ablations, nor establish that adding agents improves research quality.

## Human roles are part of the architecture

The report draws on [Feng, McDonald, and Zhang's autonomy framework](https://arxiv.org/abs/2506.12469), which describes five user roles: **operator, collaborator, consultant, approver, and observer**. These roles offer a more precise vocabulary than simply calling a system autonomous.

My synthesis is that scientific responsibility must be designed into the workflow. Humans contribute goal formulation, interpretation, contextual knowledge, and accountability. Delegating execution does not remove the need to decide whether an experiment addresses a meaningful question or whether its evidence supports the conclusion.

The appropriate role can change across stages. Routine analysis may need little intervention, while experimental design or an unexpected physical result may require active collaboration. This stage-specific view is particularly relevant to long-horizon robotic workflows, where perception, planning, execution, and recovery have different failure modes.

## Failure modes and limits

| Failure mode discussed in the report | Implication for system design |
| --- | --- |
| **Plausible output without adequate evidence** | Treat manuscript completion and scientific validity as separate evaluation targets. |
| **Tool-bounded capability** | Inspect assumptions and interfaces rather than inferring generality from the language model. |
| **Correlated model errors** | Multiple agents or critics may share blind spots; agreement is not independent verification. |
| **Weak physical feedback** | Distinguish proposed procedures from observed execution and experimentally verified outcomes. |
| **Automation bias and deskilling** | Preserve meaningful opportunities for researchers to reason, inspect, and challenge results. |

The reviewed systems use different tasks and evidence, so their reported outcomes cannot be combined into a common success rate.
A useful next step would be a controlled comparison under a shared task, interaction budget, and human-intervention protocol.

## Resources

- **[Seminar report](science-automation-report.pdf)** — *Architectures of Agentic Science: Power, Human Roles, and Real-World Grounding*, Nikita Maurer.

Primary publications discussed in the report:

- Swanson et al., [The Virtual Lab of AI agents designs new SARS-CoV-2 nanobodies](https://www.nature.com/articles/s41586-025-09442-9).
- Wehr et al., [Virtuous Machines: Towards Artificial General Science](https://arxiv.org/abs/2508.13421).
- Yamada et al., [The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search](https://arxiv.org/abs/2504.08066).
- Cong et al., [LabOS: The AI-XR Co-Scientist That Sees and Works With Humans](https://arxiv.org/abs/2510.14861).
- Feng, McDonald, and Zhang, [Levels of Autonomy for AI Agents](https://arxiv.org/abs/2506.12469).


