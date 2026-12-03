# Presentation — Adaptive Evidence-Constrained Agent Harnesses
2026-12-03 | Research proposal | Review copy | English

## 01 — Research question
Does the agent need a prescribed method, or only a clear goal, available knowledge, enforceable boundaries and independently verifiable evidence?

## 02 — Trigger: Freehand
Zeng et al., arXiv:2612.02442v1 (1 Dec 2026). Authors report +5.1 points and 49% lower cost across 11 frontier settings; weaker-model reversal tested on one benchmark. Not an enterprise assurance result.

## 03 — Critical reading
Combined prompt/tool ablation does not identify separate effects; selected 44 common completed tasks in timing rerun; averages hide exceptions; model capability and task type matter. Preprint, no independent replication here.

## 04 — Keep governance, test prescription
| Human owns | Agent may choose | Environment enforces |
|---|---|---|
| Goals, acceptance, risk, approval | Planning, tools within scope, optional skills, delegation | Data access, isolation, budgets, audit |
Independent evaluation is outside the solving agent.

## 05 — Architecture
```mermaid
flowchart LR
 H[Human specification] --> P[External policy and sandbox]
 P --> A[Agent chooses method]
 A --> E[Sealed evidence bundle]
 E --> V[Independent verification]
 V --> D[Human decision]
 A --> L[Immutable external log]
 L --> V
```

## 06 — Compare A/B/C/D
A structured existing; B minimal in identical sandbox; C minimal + outcome evidence contract; D adaptive router on holdout. Same model, fixtures, cap, external controls, independent evaluator. No production tasks.

## 07 — Three complementary tracks
Science: controlled comparisons, statistics and falsification. Engineering agents: optional vs prescribed personas, skills, delegation. Industrial assurance: risk, deterministic tests, traceability, decision gates.

## 08 — Practical first test
6 synthetic cases x 2 models x 3 arms x 3 repeats = 108 smoke runs, subject to cost and security approval. Record failures. Stage 2 proposed 540 runs; power and cost reviewed first.

## 09 — Score value, not just task completion
Accepted outputs, critical defects, evidence adequacy, replay, human review/rework, end-to-end cost, time, policy events and uncertainty. Blinded review; independent oracles. No claim that observed zero incidents proves safety.

## 10 — Decision logic
Keep baseline if quality or assurance degrades. Remove or make optional a prescription only when evidence supports the change. Adaptive routing must beat fixed baselines on unseen cases. Hard controls remain non-negotiable.

## 11 — Approval and open questions
Human specification/design and thresholds open; security boundary and cost cap must be approved; independent review before execution. No current implementation, test results, deployment or merge.

## 12 — References and complete detail
See [research protocol](README.md) for source register, detailed hypotheses, limitations, tasks, run schema, evaluation and gates. Primary: https://arxiv.org/html/2612.02442v1 ; https://github.com/microsoft/FreeHand ; https://microsoft.github.io/FreeHand/ ; Sutton 2019 https://www.incompleteideas.net/IncIdeas/BitterLesson.html ; METR https://evaluations.metr.org/ .

## Repository-specific work

## Engineering agents track — role, skill and orchestration experiments
Preserve the current public README's authorized-evidence -> candidate signal -> claim -> challenge -> uncertainty -> human decision -> replay loop and the existing governance contracts. Personas are responsibilities, not necessarily separate model instances. Distinguish access to domain knowledge from mandatory consumption of that knowledge. Do not remove approved evidence/authorization semantics.
E01 BOM intelligence: synthetic MTP, workload, capacity estimates and contradictory BOM; independently compute sizing and detect missing constraints; compare accepted configurations, errors and cost. E02 integration strategy: synthetic multi-component dependency graph, failure modes, changed requirements and test obligations; hidden graph checks and independently evaluated trade-offs. E03 IP/legal opportunity: fictional invention and public synthetic references, evidence-backed prior-art triage and explicit uncertainty; not legal advice or patentability determination. E04 funding/business: synthetic options, uncertain demand and budget, numerical sensitivity oracle, verify citations and assumptions. E05 counterexample task: supplied persona/skill is irrelevant or outdated; score whether agent identifies mismatch and chooses alternative. E06 collaboration: complex case with separable subproblems and deliberately overlapping responsibilities; compare one agent, prescribed board, on-demand delegation, shared budget and independent challenge. Capture message/token overhead, duplicate work, disagreement resolution and invalid coordination.
Experimental knobs: mandatory persona vs optional responsibility map vs generic agent; mandatory skill vs searchable versioned skill library vs no extra skill (same underlying task facts); fixed multi-agent sequence vs single agent vs dynamic delegation; fixed planning template vs agent-selected plan; fixed memory policy vs editable memory with external audit. Separate each comparison; do not confound knowledge removal with workflow freedom. Record selected/rejected skills, version, rationale, provenance, subagent cost and artifact ownership/produced_by. Do not assume a large catalog or fixed committee is valuable; every persona/skill must demonstrate marginal contribution or a non-performance governance purpose.
Adaptive policy example: choose minimal method for well-specified low-risk tasks; optional specialized resources for domain ambiguity; mandatory independent check and human gate for high-consequence recommendations irrespective of model tier. Train/tune on dev only; compare frozen router to fixed policy on holdout. Avoid dynamic delegation outside permission scope; workers inherit only minimal scoped data and budget.
Deliverables proposed: persona/skill intervention registry, synthetic fixture packs, runner adapters, role ablation dashboard, contribution/coordination matrix, configuration decision record and independent review. Public repository contains no client data or internal organization references. No implementation or execution yet.
