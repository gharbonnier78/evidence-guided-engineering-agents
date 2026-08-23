# RUN-001 — Public-data screen to two serious prospects

**Date:** 2026-08-23  
**Status:** evidence run — review required before outreach  
**Harness:** `gharbonnier78/scientific-research-harness@1cead5808c126fd38e7505c27502fb3e7671c69a`  
**Parent plan:** `initiatives/market-discovery-v0/PLAN.md`

## Startup record

```yaml
harness_ref: 1cead5808c126fd38e7505c27502fb3e7671c69a
manifest: initiatives/market-discovery-v0/harness-adoption.yaml
task_id: MDV0-RUN-001
scientific_object: public-data market screening workflow
current_gates:
  - G0 Baseline recorded: PASS in parent PR
  - G1 Candidate protocol usable: TESTED HERE
  - G2 Signal quality demonstrated: PROVISIONAL / REVIEW REQUIRED
  - G3 Interview evidence obtained: NOT STARTED
intended_action: identify two evidence-backed prospects without paid data
prohibited_inference:
  - public signals do not prove pain, budget, authority, willingness-to-engage, or willingness-to-pay
  - a screening score is not a probability of sale
  - participation in an accelerator is not evidence that an external consultant will be purchased
```

## 1. Question

Can the current Tier-0 public source stack identify two organizations with a **specific, current and observable complex-engineering/AI problem** that maps to one or more Market Discovery v0 capabilities strongly enough to justify a human discovery conversation?

This is deliberately narrower than the original `20 → 10 → 3 → 1` funnel. The run applies the minimum-sufficient-mechanism principle: validate the source and selection method on a small sample before paying the cost of producing 20 full candidate records.

## 2. Source stack explored

| Source family | What it contributed in RUN-001 | Marginal value in this run |
|---|---|---|
| Bpifrance — Accélérateur IA & Industrie #2 | High-signal cohort of 25 industrial PME/ETI already committing management time to AI transformation; 18-month program, 38 days of tailored consulting | **High** for timing/action signal |
| Visiativ current public participant interviews | Concrete words from current executives about operational problems and AI objectives | **Very high**; this changed the ranking |
| Annuaire des Entreprises / Sirene / RNE | Legal identity, activity, enterprise category, employee band, current status | **Medium**; validates target identity/scale |
| Official company sites | Engineering scope, system complexity, regulatory/certification context, group structure and current strategic facts | **High** for problem/capability fit |
| France Travail / current hiring pages | Active methods, quality, automation and transformation work; operational evidence that the functions exist now | **High** for CCA; useful corroboration for Velec |
| BODACC / RNE event layer | Governance/transition context where available | **Low** for prospect ranking in this run |
| BOAMP / TED direct-name checks | No stronger discriminating signal surfaced in this micro-run for the two retained private industrial firms | **Low here**; likely more useful for public-sector and public-contracting prospects |
| Paid corporate/prospecting databases | Not used | **No demonstrated need yet** |

### Source-ablation observation

The top two prospects were already visible from the combination **Bpifrance cohort + current executive problem statements**. Annuaire, official sites and hiring evidence were useful to falsify weak interpretations and make the problem/capability mapping more defensible. BODACC/BOAMP/TED did not change the ranking in this run.

This is an important Lean result: the current workflow does **not** justify buying a premium corporate/prospecting database yet.

## 3. High-signal discovery cohort

The most productive public starting point was the second `Accélérateur IA & Industrie`, launched by Bpifrance, Dassault Systèmes and Visiativ in June 2026. Bpifrance states that it contains 25 industrial PME/ETI, with median revenue of €34M (cohort range €11M–€1.2B), and that the program provides 38 days of tailored consulting to diagnose Data/AI maturity, build a roadmap and prioritize/deploy high-value use cases.

Primary source:
- https://presse.bpifrance.fr/bpifrance-dassault-systemes-et-visiativ-unissent-leurs-expertises-pour-lancer-la-seconde-promotion-de-laccelerateur-ia-industrie/?lang=fra

The 25-company cohort was used as a **discovery set**, not as proof of commercial openness to us.

## 4. Screening method v0

To avoid fake precision, RUN-001 uses a small ordinal screen rather than a sales-likelihood percentage.

Each dimension is scored `0` (weak/absent), `1` (plausible), or `2` (strong public evidence):

- **P — Problem specificity:** is there a current observable problem beyond generic “we want AI”? 
- **F — Capability fit:** does it map directly to an existing H-CAP hypothesis? 
- **T — Timing/action:** is there evidence that the organization is acting now? 
- **E — Executable first pilot:** can a small bounded intervention be imagined without building a platform first? 
- **W — White-space / complementarity:** is there plausible room for a differentiated evidence/engineering intervention rather than duplicating an incumbent?

Maximum = 10. This is a **selection proxy**, not an estimator of sale probability. It must be revised or removed if interview evidence shows it does not discriminate useful opportunities.

## 5. First screen

The following candidates were retained for a second look because their published description or current signals overlapped materially with systems engineering, test/qualification, AI assurance, automation, hybrid systems, regulated delivery or evidence-heavy processes.

| Candidate | P | F | T | E | W | Total | Disposition after RUN-001 |
|---|---:|---:|---:|---:|---:|---:|---|
| **Velec Systems / Velec Group** | 2 | 2 | 2 | 2 | 1 | **9** | **Retain — prospect #1** |
| **Corse Composites Aéronautiques (CCA)** | 2 | 2 | 2 | 1 | 1 | **8** | **Retain — prospect #2** |
| Waga Energy | 2 | 1 | 2 | 1 | 1 | 7 | Reserve — explicit AI ethics/action need, but current fit is more governance-heavy |
| DOWNS / Dubrulle | 1 | 1 | 2 | 2 | 1 | 7 | Reserve — already using AI since 2017; next service-AI challenge is interesting but less aligned with strongest current capabilities |
| ENORISE | 2 | 2 | 2 | 1 | 0 | 7 | Reclassify primarily as potential **capability/technology partner**; it already sells test automation, simulation, qualification and AI-enabled test systems |
| Mersen | 2 | 1 | 2 | 0 | 0 | 5 | Defer — strong signal but very large organization and substantial incumbent/internal capability likely |
| PathoQuest | 1 | 2 | 1 | 0 | 1 | 5 | Defer — acquired by Charles River in 2026; decision ownership and procurement context are changing |
| TELMA | 1 | 2 | 2 | 1 | 1 | 7 | Keep for later research — strong hybrid/electrification fit but no equally specific public pain found in this pass |
| Société des usines QUIRI et Cie | 1 | 2 | 2 | 1 | 1 | 7 | Keep for later research — complex energy/defence/transport engineering; public problem evidence not yet specific enough |
| HEF-DURFERRIT | 1 | 1 | 2 | 1 | 1 | 6 | Keep for later research — sophisticated materials/tribology but weaker immediate match in this pass |

The table is intentionally a **screen**, not ten complete candidate studies. Only the two retained prospects receive full records below.

---

# Prospect 1 — Velec Systems / Velec Group

## A. Legal / operational identity

- **Velec Systems — SIREN 407 876 093**, active.
- Annuaire des Entreprises: engineering/technical studies; PME category; 50–99 employees in 2023.
- Official Velec Systems site currently describes 110 people, 450% growth in five years and 80% export for the entity/site presentation.
- Official Velec Group site describes a multi-entity international group, approximately $70M revenue, 300 talents, 90% export, with production units in France and the United States; Comea Process joined the group in 2026.

Sources:
- https://annuaire-entreprises.data.gouv.fr/entreprise/407876093
- https://www.velecsystems.com/a-propos/
- https://velecgroup.com/qui-sommes-nous/

**Evidence status:** observed public facts. Note that group figures and legal-unit figures refer to different scopes and should not be conflated.

## B. Observable problem signal

A current Visiativ publication from the second AI & Industry accelerator reports Velec CEO Loïc Pollet describing the operational challenge as seven subsidiaries with seven different specialist capabilities that must collaborate across the world to deliver one coherent production line to one customer. The post explicitly mentions time zones, differing units of measure and different electronic components across subsidiaries as integration difficulties. It also raises the next challenge of automating tasks while retaining human visual quality control, calibration and fine operator expertise.

Source:
- https://ie.linkedin.com/company/visiativ (current update series, episode 3, retrieved 2026-08-23)

**Evidence status:** public statement attributed to the CEO through an accelerator partner. It supports the existence of an integration/automation challenge; it does **not** prove pain severity, budget, or willingness to buy from us.

## C. Engineering complexity corroboration

Velec states that it delivers customized complete production lines spanning industrial process, mechanics, electricity, automation and robotics, with high-throughput requirements and food-industry regulatory/hygienic constraints. Its group structure combines complementary specialists and international production sites.

Current recruiting also includes automation/commissioning roles, consistent with active delivery and integration work.

Sources:
- https://www.velecsystems.com/a-propos/
- https://velecgroup.com/qui-sommes-nous/
- France Travail / L'Industrie recrute public Velec recruitment pages, retrieved 2026-08-23

## D. Inferred problem statement — hypothesis, not fact

> On multi-subsidiary turnkey-line projects, Velec may have a recurring cost/risk in maintaining coherent requirements, interfaces, responsibilities, component assumptions, qualification evidence and change propagation across heterogeneous specialist teams and countries.

Competing explanations that must be tested:

1. the problem may already be solved sufficiently by existing project-management/PLM/ERP practices;
2. the CEO statement may describe normal complexity, not a budgeted pain;
3. Visiativ/Dassault/Bpifrance may already cover the relevant need through the accelerator;
4. the highest-value AI use case may actually be machine vision/operator-assistance rather than engineering integration;
5. the bottleneck may be organizational authority rather than information/engineering tooling.

## E. Capability fit

Strongest matches:

- **H-CAP-01 — Evidence-guided complex engineering diagnostic**
- **H-CAP-02 — Requirements / RFP / contract intelligence**
- **H-CAP-03 — Qualification and test evidence design**
- **H-CAP-05 — Integration / delivery system design**

Secondary future fit:
- H-CAP-04 for any ML/vision component, but only after a real use case and classical baseline are defined.

## F. Smallest credible first conversation

Do **not** pitch “AI transformation”. Ask about one recently delivered multi-subsidiary complete line:

1. where did cross-subsidiary inconsistencies actually appear?
2. which artifacts carried interfaces and responsibility today?
3. which late changes caused rework or commissioning risk?
4. what evidence was needed before FAT/SAT/customer acceptance?
5. which parts required expert human judgment and could not safely be automated?
6. what did the current accelerator already solve or plan to solve?

Plausible buyer/sponsor hypothesis: CEO/COO, group technical/engineering leadership, or director responsible for cross-entity project delivery. **Buyer not yet validated.**

## G. Smallest paid experiment hypothesis

**Cross-Subsidiary Integration Evidence Sprint — one real project, bounded scope.**

Possible output:

- requirement/interface map across participating subsidiaries;
- responsibility and decision-boundary map;
- component/unit/configuration inconsistency checks;
- critical FAT/SAT evidence chain;
- top unresolved integration risks and reversible actions;
- explicit division between deterministic checks, AI assistance and accountable human decisions.

No platform build. No autonomous design decisions. Prefer existing customer artifacts under strict confidentiality, or a sanitized/closed project if access constraints are high.

**Price is intentionally not set in RUN-001.** The discovery interview must establish value and procurement friction before a commercial proposal.

## H. Why prospect #1

The signal is unusually close to the Market Discovery thesis: the CEO publicly states a **system-of-systems integration problem**, the company has enough scale and growth to make the problem consequential, and a bounded pilot can be formulated around one delivered line without requiring a marketplace, premium database or product platform.

**Current disposition:** `INTERVIEW CANDIDATE — REVIEW BEFORE OUTREACH`.

---

# Prospect 2 — Corse Composites Aéronautiques (CCA)

## A. Legal / operational identity

- **Corse Composites Aéronautiques — SIREN 325 396 471**, active.
- Annuaire des Entreprises: construction aéronautique et spatiale; ETI category; 100–199 employees in 2023; three active establishments.
- Official site: Tier-1 partner to major aircraft manufacturers, Design & Build positioning covering design, development, certification and manufacturing, with Risk Sharing Partner responsibilities and a multi-site / subcontractor network.

Sources:
- https://annuaire-entreprises.data.gouv.fr/entreprise/325396471
- https://www.corse-composites-aeronautiques.com/

## B. Observable AI/transformation signal

In the current Visiativ accelerator series, CEO Jean-Yves Leccia states that CCA faces global competitors already equipped with AI. Jessica Gaziello, identified as Director of Transformation and Operations, states an objective of defining an AI strategy that improves competitiveness, provides tools usable now and also integrates with R&D projects.

Source:
- https://ie.linkedin.com/company/visiativ (current update series, episode 2, retrieved 2026-08-23)

**Evidence status:** current public executive statement. It proves strategic action/timing, not a specific purchase intention toward us.

## C. Observable evidence-engineering pressure

Current public recruiting gives a more concrete operational signal:

- a July 2026 **Contrôleur Qualité Produits** role must verify products against specifications, standards and quality requirements, detect/isolate non-conformities, issue quality notices and validate manufacturing files against factory-control instructions;
- a July 2026 **Technicien Méthodes** role supports transformation and must create/update production documentation, keep it aligned with customer technical requirements, manage technical data and improve process robustness/profitability;
- a current **Ingénieur Qualité Système** role is explicitly framed as supporting the company's transformation.

Sources:
- https://candidat.francetravail.fr/offres/recherche/detail/210QYVV
- https://candidat.francetravail.fr/offres/recherche/detail/210RDFQ
- https://fr.linkedin.com/jobs/view/ing%C3%A9nieur-qualit%C3%A9-syst%C3%A8me-f-h-at-corse-composites-aeronautiques-4432775851
- https://corse-composites-aeronautiques.com/carrieres.html

These signals are especially relevant because they show a live chain of **customer requirements → production documentation → control instructions → conformity/non-conformity evidence**.

## D. Inferred problem statement — hypothesis, not fact

> CCA may have a high-value opportunity to use bounded AI assistance for traceability, consistency checking and evidence preparation across customer technical requirements, methods/production documentation and quality records, while keeping aerospace quality/certification authority human.

Competing explanations:

1. existing PLM/QMS/SAP/CATIA processes may already solve the traceability problem sufficiently;
2. AI priorities may be elsewhere (design, simulation, production optimization, commercial functions);
3. aerospace customer/IP/export-control constraints may make external access impractical;
4. the current accelerator may already include an incumbent implementation path;
5. false positives or untraceable LLM outputs could cost more reviewer time than they save.

## E. Capability fit

Strongest matches:

- **H-CAP-01 — Evidence-guided complex engineering diagnostic**
- **H-CAP-02 — Requirements / RFP / contract intelligence**
- **H-CAP-03 — Qualification and test evidence design**
- **H-CAP-04 — AI/ML engineering assurance**

## F. Smallest credible first conversation

Focus on one bounded document/evidence chain, not an enterprise AI roadmap:

1. choose one non-sensitive or sanitizable work package;
2. identify the customer requirement/document set and downstream methods/quality artifacts;
3. ask where inconsistency, outdated documentation or manual reconciliation actually consumes time;
4. establish what evidence is needed to accept a change;
5. identify what an AI assistant must never decide;
6. ask what metrics would make a 1–2 week experiment worth running.

Plausible sponsor hypothesis: Transformation & Operations, Quality System, Methods/Industrialization or Technical leadership. **Not yet validated.**

## G. Smallest paid experiment hypothesis

**Requirements-to-Quality Evidence Pilot — one work package.**

Candidate pre-registered metrics:

- reviewer time to trace a requirement to current production/control evidence;
- number of real inconsistencies found and confirmed by a human reviewer;
- false-positive rate of suggested inconsistencies;
- reviewer correction/rejection rate;
- time to prepare an evidence package before vs with assistance;
- categories of items where human-only authority is required.

Ablations should compare:

1. current human workflow;
2. simple search/rules/templates;
3. AI-assisted retrieval/consistency checks.

The AI layer survives only if it adds decision-relevant value beyond simpler mechanisms.

## H. Main barrier

CCA is the scientifically stronger test bed but commercially harder than Velec because aerospace data, customer IP, certification and procurement constraints can block an external micro-pilot. Start with public, synthetic, historical-cleared or explicitly authorized data. Never treat AI output as quality/certification authority.

**Current disposition:** `INTERVIEW CANDIDATE — REVIEW BEFORE OUTREACH`.

---

## 6. Why the other attractive candidates were not selected now

### ENORISE — reclassified as ecosystem capability provider
ENORISE publicly sells test benches, test automation, data management, co-simulation/SIL/HiL, qualification and increasingly AI-enabled systems across automotive, aerospace, rail, marine and energy. It is strongly aligned technically but may be more valuable as a future specialist/tool provider than as the first client for services it already masters.

Sources:
- https://enorise.fr/
- https://enorise.fr/solutions-de-bancs-d%27essai-a%C3%A9rospatiaux/

### Waga Energy — reserve prospect
Current public leadership language gives a strong need around rapid AI deployment plus concrete ethics/responsibility guardrails. That is real timing evidence, but the initial problem appears closer to AI governance than to the current differentiating complex-engineering/evidence offer. Keep it as a reserve if Market Discovery later packages AI assurance/governance more explicitly.

### DOWNS — reserve prospect
The company says AI has been inside its machines since 2017 and is now considering an AI-service challenge across languages/continents. This is interesting, but current capabilities are less differentiated for that specific problem than they are for Velec integration or CCA evidence chains.

### Mersen — defer
Strong AI/data transformation signal, but 7,000 employees and 60 sites imply much higher procurement, trust and incumbent-advisor barriers for an initial micro-enterprise pilot.

### PathoQuest — defer during transition
PathoQuest announced in January 2026 that it would be acquired by Charles River Laboratories. The technical fit is strong (GMP biosafety/NGS), but ownership, procurement and transformation context are changing. Revisit after integration becomes clearer.

Source:
- https://pathoquest.com/press-release-pathoquest-to-join-charles-river-laboratories-2/

## 7. Source economics / paid-data decision

**Decision RUN-001: DO NOT BUY A PROSPECTING DATABASE.**

The two retained prospects were identified and materially qualified with public sources. The missing information now is not “more companies”; it is mostly:

- whether the inferred problem is painful enough;
- who owns the problem and budget;
- what incumbent tooling/advisors already cover;
- whether a small external pilot is contractually and technically feasible;
- willingness to allocate data/time/money.

Those questions require human discovery, not Orbis/Prospecto-style volume enrichment.

A paid source would become testable only if it addresses a specific repeated bottleneck such as identifying the correct buyer, current financial capacity, group ownership or procurement timing **and** can be compared against the public-data baseline.

## 8. Gate state after RUN-001

| Gate | Status | Rationale |
|---|---|---|
| G0 Baseline recorded | PASS | Existing context and plan already traced in parent work |
| G1 Candidate protocol usable | **PASS for micro-run** | Another reviewer can reconstruct why these two were retained from public sources and stated inferences |
| G2 Signal quality demonstrated | **PROVISIONAL PASS** | Both retained firms have current specific signals beyond generic firmographics; requires independent review before canonical promotion |
| G3 Interview evidence obtained | NOT STARTED | No contact/interview yet |
| G4 Willingness-to-pay tested | NOT STARTED | Public accelerator participation is not WTP evidence for us |
| G5 Delivery economics observed | NOT STARTED | No pilot executed |
| G6 Reuse decision justified | NOT STARTED | One screen is insufficient for productization |

## 9. What RUN-001 actually changes

### Prior strengthened

Public/open sources appear sufficient to find **specific candidate problems**, not merely generic leads. C-MD-001 receives preliminary supportive evidence.

### Prior not yet moved

No evidence has yet been obtained for C-MD-003 (willingness to engage), C-MD-004 (willingness to pay), C-MD-005 (economics), C-MD-006 (reuse), or C-MD-007 (marketplace/capability-ecosystem value).

### Lean change to original plan

Do not produce 20 deep records before testing whether the first two discovery conversations reveal useful information. The next experiment should be **2 reviewed targets → 2 discovery attempts**, then decide whether scaling the screen to 20 is warranted.

This is a deliberate ablation of batch size, not abandonment of the original funnel.

## 10. Human-understanding check

A reviewer should be able to explain the selection in plain language:

- **Velec** is retained because its CEO has publicly described a live cross-subsidiary system-integration problem that maps almost directly to the current systems/integration/evidence capabilities.
- **CCA** is retained because it is actively seeking practical AI for competitiveness while current methods/quality hiring reveals a concrete, traceable, evidence-heavy engineering workflow where bounded AI assistance can be measured against a human baseline.
- Neither is validated as a customer. The next evidence must come from human interaction.

## 11. Exact next admissible action

1. Independent review of this run and the two candidate records.
2. Check professional conflict-of-interest, confidentiality/IP and external-activity constraints before any outreach.
3. If review passes, prepare **one short discovery approach per prospect**, centered on the observed problem rather than on “AI consulting”.
4. Record response/no-response and interview evidence append-only.
5. After the two attempts, replay the selection workflow and decide whether to scale toward the original 20-candidate sample.

No premium data purchase, automation build, marketplace build or commercial claim is authorized by RUN-001.
