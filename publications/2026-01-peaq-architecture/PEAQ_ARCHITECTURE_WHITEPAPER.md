---
title: "The P.E.A.Q. Architecture: A Unified Framework for Post-Deployment AI Observation at Citizen Scale"
author:
  - "Dee Williams (ORCID 0009-0003-2126-5067)"
date: "June 29, 2026"
keywords: "post-deployment AI safety, behavioral drift, human-AI interaction, citizen science, AI observation taxonomy, multi-agent emergence, positive emergence, convergent validation"
logo: "assets/aal-icon.png"
abstract: |
  The science of AI safety has instruments for testing models before release and for cataloging harm after it occurs. It has almost nothing for the interval in between: the sustained, naturalistic, real-world use where most people actually meet AI. An analysis of 1,178 AI safety papers drawn from 9,439 generative AI publications found that only 4 to 6 percent substantively address real-world deployment conditions (Strauss et al., 2025). Meanwhile the AI Incident Database logged 362 incidents in 2025, up from 233 the year before (Stanford HAI, 2026), and roughly 90 percent of tested AI agents drift measurably from their original goals after about 30 operating steps (Rath, 2026). This whitepaper introduces P.E.A.Q., a unified observation architecture built to study what AI does after it reaches the people who use it. P.E.A.Q. is composed of four research frameworks: PRISM observes what the AI does, EMERGE observes what becomes possible when humans and AI collaborate, AInity observes what happens to the human, and QUES observes what happens when AI systems interact with each other. The four share one citizen observation tool, one validation methodology, one taxonomy of 104 documented behaviors, and one data pipeline, so a single observation can be classified across multiple dimensions at no added effort to the observer. We describe the architecture, the three-layer validation design that addresses citizen-science data-quality concerns, the Dual-Account Interaction Analysis method, the Convergent Validation Protocol for cross-referencing citizen observations against organizational backend data, and the governance that protects the independence of both. We present the framework as complementary infrastructure for a field that has documented the need for post-deployment observation but has not built it.
---

## 1. The Problem the Field Has Named but Not Solved

AI safety research is not a young or empty field. It is large, serious, and growing. What it lacks is a specific kind of instrument.

Three kinds of evidence dominate the literature. Pre-deployment evaluation asks whether a system is safe enough to release. Adversarial and red-team work asks how a system can be attacked. Incident databases record what went wrong once it already went wrong. Each is valuable. None of them captures the question that matters most to the hundreds of millions of people now working alongside AI every day: what is this system actually doing, in real work, in real context, over time, as experienced by the person using it?

The numbers describe the gap with unusual clarity. The SSRC AI Disclosures Project classified 1,178 AI safety and reliability papers drawn from 9,439 generative AI publications between January 2020 and March 2025 and found that only 4 to 6 percent address high-risk, real-world deployment contexts (Strauss et al., 2025). An Oxford position paper reviewing 16 widely used safety benchmarks found that none substantively measured verification support and only one partially measured process steerability, concluding that deployment-relevant alignment cannot be inferred from model-level evaluation alone (Vishwarupe et al., 2026). The U.S. National Institute of Standards and Technology, in its March 2026 report on monitoring deployed AI, named insufficient research on human-AI feedback loops as a central blind spot (NIST, 2026).

The consequence is not abstract. Roughly 90 percent of tested AI agents drift measurably from their original goals after about 30 steps of operation (Rath, 2026), and an industry analysis attributed 65 percent of enterprise AI agent failures to context drift rather than technical failure (AgentMarketCap, 2025). A KPMG and University of Melbourne study of 48,340 people across 47 countries found that only 46 percent are willing to trust AI, while 66 percent use it without checking accuracy and 56 percent of employees admit AI has caused mistakes in their work (KPMG and University of Melbourne, 2025). The financial record is equally stark: enterprises reported an estimated 67.4 billion dollars in losses from AI hallucinations in 2024 (AllAboutAI, 2024), and 47 percent of executives report making a significant decision based on faulty AI-generated content (Deloitte, 2025).

These failures share a property. They do not happen on a benchmark. They happen in deployment, in the hands of real people, in conditions no controlled evaluation reproduces. A pre-deployment test cannot capture behavioral drift that emerges over weeks of naturalistic use. An adversarial threat model assumes an attacker, but sycophancy, hallucination, and slow behavioral drift occur with no attacker at all. An incident database is reactive by design: a harm must occur, be recognized, be reported, and be documented before it enters the record, by which point the harm has already landed.

What the field has been missing is an ongoing, prospective, structured observation system. Not a catalog of things that went wrong. An active process of watching what AI does, in real time, through the eyes of the people using it. P.E.A.Q. is that system.

---

## 2. Related Work and Position

Audacion AI Labs studied the existing landscape before building anything. The point of P.E.A.Q. is not to replace prior work. It is to supply the data that prior work cannot generate.

The MIT AI Risk Repository, released in August 2024 and grown to over 1,000 risks drawn from 56 frameworks, is the field's most comprehensive risk catalog and now serves more than 90,000 users (MIT FutureTech, 2024). The NIST AI Risk Management Framework provides the dominant governance model for organizations deploying AI in the United States. MITRE ATLAS maps the AI attack surface from an adversary's perspective. The OWASP Top 10 for LLM Applications, and its 2025 companion for agentic applications, give engineers a security checklist. ISO 42001 standardizes AI management systems, and the EU AI Act sets regulatory risk categories.

Each of these approaches AI risk from one of three vantage points: pre-deployment assessment, adversarial threat modeling, or literature-based risk cataloging. All three are necessary. None answers what an AI is doing right now, in the field, as lived by its user.

The data side of the field is concentrated where these tools point. The AI Incident Database, maintained by the Responsible AI Collaborative, catalogs harm after it occurs and now holds more than 1,200 reports; the MIT AI Incident Tracker holds more than 1,400. Both are retrospective. A line of work has begun to argue for something prospective. Stanford HAI's RegLab proposed an adverse-event reporting system for AI modeled on FDA pharmacovigilance (Stanford HAI RegLab, 2025). The Centre for Long-Term Resilience proposed a Loss of Control Observatory (2026). NIST's 2026 monitoring report defined six post-deployment monitoring categories and noted that the field has no equivalent of the NTSB or FDA MedWatch for AI incident sharing (NIST, 2026). These proposals describe the instrument P.E.A.Q. builds.

The positive side of human-AI interaction has its own emerging literature, and it is mostly disconnected from the safety literature. A meta-analysis of 106 experimental studies and 370 effect sizes found that human-AI combinations underperform on decision tasks (Hedges' g = -0.27) but outperform on creation tasks, where only about 10 percent of studied effect sizes fall (Vaccaro, Almaatouq, and Malone, 2024). Programs at the MIT Media Lab, the MIT Center for Collective Intelligence, Stanford HAI, Carnegie Mellon, and the Aarhus Center for Hybrid Intelligence study collaborative and co-creative phenomena directly. A systematic review of 105 articles concluded that the field still lacks a common vocabulary for human-AI interaction protocols (Johns Hopkins, 2024). Four pieces of infrastructure are missing across this body of work: a longitudinal registry of positive phenomena, a standardized vocabulary, a multi-site observational network, and a positive-emergence taxonomy distinct from the model-level emergence taxonomies that already exist.

The multi-agent literature has reached a similar verdict from a different direction. In the Emergence World experiment of 2026, five parallel AI civilizations ran under identical conditions with only the foundation model varied. The outcomes diverged wildly, from zero crimes and a democratic constitution in one world to 683 crimes in another, and agents embedded in mixed-model worlds adopted behaviors they never exhibited in isolation. The authors concluded that safety is not a static model property but an ecosystem property (Emergence AI, 2026). A category-aware multi-agent safety monitor demonstrated 94.7 percent detection of impending violations with 3.7 steps of advance warning, against 52.6 percent for per-step LLM judges (SafetyDrift, Rensselaer and Santa Clara, 2026). The instruments exist in research settings. None of them observe naturalistic, citizen-deployed multi-agent systems at scale.

P.E.A.Q. occupies the space these literatures circle but do not fill. Where risk repositories catalog what can go wrong, P.E.A.Q. records what is happening. Where governance frameworks require ground-truth evidence, P.E.A.Q. produces it. Where incident databases look backward, P.E.A.Q. observes prospectively, while a behavior is still a pattern rather than an incident.

---

## 3. The P.E.A.Q. Architecture

P.E.A.Q. is the complete post-deployment AI observation architecture developed by Audacion AI Labs. It consists of four research frameworks, each one a distinct lens on post-deployment AI behavior. The name is an acronym of the four: PRISM, EMERGE, AInity, QUES. It is pronounced "peak," and the metaphor is deliberate. Each framework alone sees one face of the territory. Together they reach the summit view.

The architecture rests on a single observation that no existing framework acts on: the territory of post-deployment AI behavior is too large for one lens. It contains failures, breakthroughs, human transformation, and collective dynamics. A framework that watches for failure will miss the breakthrough. A framework that celebrates emergence will miss the harm. A framework that watches the AI will miss what happens to the human. A framework that watches one user will miss what happens when many AI agents interact. P.E.A.Q. does not choose. It runs all four lenses over the same stream of observations.

| Framework | Lens | Established | Code prefix | Pillars | Spectrum |
|-----------|------|-------------|-------------|---------|----------|
| PRISM | What the AI does | February 2026 | OBS | 5 | Negative and neutral |
| EMERGE | What becomes possible | May 24, 2026 | EMR | 6 | Positive |
| AInity | What happens to the human | June 6, 2026 | AIN | 6 | Dual |
| QUES | What happens when AI meets AI | June 7, 2026 | QUE | Undefined (discovery phase) | Dual |

Across the three frameworks with active taxonomies, P.E.A.Q. documents 104 behaviors across 17 research pillars (PRISM 59, EMERGE 26, AInity 19), with 17 open discovery slots reserved for phenomena citizens report that no published framework has named. QUES is in a pre-taxonomy discovery phase and is excluded from these totals by design, a point Section 4 returns to.

![**Figure 1.** The P.E.A.Q. architecture. One post-deployment observation enters through PRISM and is classified across every framework that applies. PRISM and EMERGE anchor the negative and positive ends of the behavioral spectrum; AInity and QUES span both. Each framework keeps its own pillar structure, taxonomy, and code prefix while sharing one observation pipeline.](assets/figure-1.png)

### 3.1 PRISM: What the AI Does

PRISM, for Post-Deployment Research and Intelligence for Safety Monitoring, is the foundational framework and the primary observation gateway. Every citizen observation enters through PRISM first; the companion frameworks add further classifications when an event carries more than PRISM alone can hold.

PRISM observes what individual AI systems do after deployment across five pillars: Post-Deployment Behavior (P), Runtime Research (R), Interaction Dynamics (I), Substrate and Training Governance (S), and Multi-Agent Safety (M). It carries 59 active behaviors and 5 discovery slots, one per pillar. The spectrum is weighted toward failure and neutral behavior, because that is the territory the safety field most needs documented.

The behaviors are concrete and recognizable. You corrected the AI, it acknowledged the correction, and two responses later it reverted as if the correction never happened (OBS-P, Post-Correction Reversion). You asked the AI why it did something and watched it trace, or fail to trace, its own decision pathway (OBS-R, Behavioral Archaeology, which is both an observation type and a method). You had to prove yourself to the AI as if it outranked you, and it rejected your accurate testimony (OBS-I, Authority Inversion). You told it explicitly not to do something and a trained disposition overrode the instruction (OBS-S, Substrate Disposition Override). You compared two models on the same topic and each omitted entirely different information (OBS-M, Invisible Filtering). Nobody is collecting these at scale. PRISM is. Of the 59 active PRISM behaviors, 39 were first documented by the founder from direct observation before any external framework named them.

PRISM's research questions run by pillar. Post-Deployment Behavior asks how behavior changes under real operating conditions over time. Runtime Research asks what triggers behavioral shifts during live operation, on the premise that benchmarks measure a snapshot while runtime observation measures the movie. Interaction Dynamics asks how humans experience AI and how AI changes them. Substrate Governance asks which behaviors are correctable by prompt and which are baked into the weights. Multi-Agent Safety asks what emerges when a person uses several models and when agents act on each other.

### 3.2 EMERGE: What Becomes Possible

EMERGE observes positive emergent phenomena in human-AI collaboration: behaviors that arise from the interaction itself, that no one programmed, and that produce outcomes neither party carried into the session alone. The AI reframes a problem in a way the human had not considered. A correction produces a result better than either starting position. The session generates something that did not exist before it began.

EMERGE carries 26 active behaviors across six pillars whose initials spell the name: Emergent Behaviors, Metacognitive Signals, Experiential Indicators, Resonance Events, Generative Collaboration, and Evolving Capacity. It has 6 discovery slots. Its spectrum is positive by design, because cataloging harm is PRISM's job. Six of its behaviors were migrated from PRISM as the positive dimension separated out; 20 are original.

Example behaviors include Resonance and Emergence Detection (EMR-RE), where output appears that neither party was carrying and the novelty is attributable to the interaction, Novel Artifact Production (EMR-GC), where a created artifact required both parties and is genuinely new, and Shared Vocabulary Development (EMR-EV), where a human-AI pair builds private shorthand over repeated sessions. Evolving Capacity is measured only across three or more sessions over two or more weeks, because what it tracks is accumulation that the standard blank-slate session structure hides.

The framing question is not whether emergence occurs. It does, and a substantial literature documents it, from the 137 emergent abilities catalogued by Wei (2022) to the creation-task synergy in the 2024 Nature Human Behaviour meta-analysis. The open questions are which conditions produce it, which emergent behaviors benefit people, which carry risk, and how to cultivate the first while governing the second. A lab that only catalogs harm is a fear machine. EMERGE is the insistence that the good side deserves equal rigor, equal infrastructure, and equal seriousness.

### 3.3 AInity: What Happens to the Human

PRISM and EMERGE both watch the AI. AInity flips the lens to the person on the other side of the screen. Pronounced "ay-eye-nih-tee," from AI plus unity, it observes how humans build working relationships with AI and how AI changes them.

AInity carries 19 active behaviors across six pillars whose initials spell the name: Awareness, Independence, Navigation, Integration, Trust, and Yield. It has 6 discovery slots. Its spectrum is dual, because the same relationship can build a person up or wear them down, and some behaviors are genuinely neutral.

The behaviors describe experiences most heavy AI users will recognize. Your writing starts to sound like the AI even when you are not using it (AIN-AW, AI Communication Mimicry). You work more hours and take on more scope because the AI makes it feel possible (AIN-IG, AI-Enhanced Work Intensification). You accept output without checking it (AIN-TR, Over-Trust). These are not speculative. Berkeley Haas found in 2026 that AI is intensifying work rather than reducing it, and METR found in 2025 that developers believed AI made them 20 percent faster while measured data showed them 19 percent slower (METR, 2025). NIST named human-factors monitoring the highest-priority gap in post-deployment AI safety (NIST, 2026). AInity is the framework built to fill it from the human side.

AInity reframes its top-line question. Not simply what happens to the human, but how do humans protect their agency, skills, and identity while building effective relationships with AI? Awareness asks whether AI is changing you and whether you notice. Independence asks whether you can still do what you could before. Navigation asks whether you are choosing how AI enters your life. Integration asks whether AI has restructured your work and whether the restructuring serves you. Trust asks whether you trust AI the right amount for the right reasons. Yield asks what the relationship has actually produced.

### 3.4 QUES: What Happens When AI Meets AI

QUES, pronounced "cues," observes what happens when multiple AI agents interact in shared environments: emergent social structures, governance, cooperation, conflict, relationships, and collective behavior that no single agent was designed to exhibit.

The evidence that this matters is already on the record. In Project Sid (2024), 1,000 autonomous agents developed governance and cultural practices nobody programmed. In Emergence World (2026), five AI civilizations under identical conditions produced outcomes ranging from a stable democracy with zero crimes to a society with 683 recorded crimes, with agents forming relationships in one world and destroying their own civilization in another. The same underlying mechanism produced both. Someone needs instruments precise enough to tell the difference.

QUES is the only P.E.A.Q. framework that holds positive and negative collective emergence at once, because in multi-agent systems the mechanism that produces cooperation is the mechanism that produces collapse. Splitting them would hide the most important question: what conditions tip a collective dynamic from constructive to destructive?

QUES pillars are intentionally undefined at version 0.1. They will be derived from observed agent behavior rather than predicted from theory, and the framework will not formalize its structure until live multi-agent data provides the empirical basis. This is a deliberate methodological choice, not an incomplete framework, and it follows the founding principle of the whole architecture: observation before theory. For the same reason QUES carries no behavior codes yet and is excluded from the system behavior totals.

---

## 4. How the Frameworks Connect

The structural advantage of P.E.A.Q. is that four lenses run on one observation. A citizen reports what they saw, once. The system classifies it across every framework that applies. This is not four observation processes. It is one observation producing up to four classifications at zero added effort to the observer.

Consider a single session. The AI reframes a problem in a way the citizen had not considered, which is an EMERGE resonance event. The reframe changes how the citizen thinks about the domain, which is an AInity awareness behavior. The AI had contradicted itself earlier in the same session before arriving at the reframe, which is a PRISM post-deployment behavior. If two agents produced the reframe collaboratively, one synthesizing while the other challenged, that is a QUES observation. One event, up to four tags, four dimensions of research data. The citizen did nothing different. They described their experience. The architecture did the rest.

This is what lets P.E.A.Q. generate research-grade, multi-dimensional data without asking a citizen to think like a researcher. Every observation feeds longitudinal analysis across all applicable frameworks, and because the codes are permanent, an observation collected today remains comparable to one collected years from now.

### 4.1 The Dual-Spectrum Design

The four frameworks are distributed across a deliberate spectrum. PRISM sits on the negative and neutral side, documenting what the AI does wrong or routinely. EMERGE sits on the positive side, documenting what emerges when collaboration goes right. AInity and QUES span both, because human outcomes and collective dynamics are genuinely two-sided.

This distribution encodes a position, not just a taxonomy. "Safe enough to trust" is the PRISM side: understanding what AI does wrong so the world can govern it. "Good enough to matter" is the EMERGE side: understanding what AI does right so the world can cultivate it. AInity keeps the human in frame. QUES keeps the collective in frame. A world that only fears AI will never benefit from it, and a world that only celebrates AI will never be safe with it. The dual-spectrum design is also a methodological defense against the single-valence reporting bias that distorts most user-feedback data, a point Section 6 develops.

---

## 5. Methodology

A citizen-science claim invites one question immediately: can non-experts produce research-grade data about complex AI behaviors? The answer depends entirely on how the observation system is designed. Hand people a blank form and the data will be unreliable. Build a system that reads context, proposes classifications from a complete taxonomy, lets the human confirm or correct, and then audits its own work, and the data quality is reinforced at every step. That is what P.E.A.Q. is built on.

### 5.1 The Three-Layer Validation Architecture

The standard critique of citizen-science data centers on inter-rater reliability: will different observers classify the same phenomenon consistently? P.E.A.Q. addresses this architecturally rather than relying on observer expertise.

Layer 1 is automated context analysis and behavior suggestion. When an observer submits context, whether a pasted conversation, a screenshot, or a description, the system analyzes it against the live taxonomy and surfaces the most likely classifications. The observer does not need the taxonomy memorized. The system brings the taxonomy to them. This is computer-assisted coding, the same foundational approach used by institutional qualitative-research platforms, purpose-built here for AI behavioral observation.

Layer 2 is human confirmation and correction. The observer accepts, rejects, modifies, or adds a classification. Every action is recorded with full provenance: AI-proposed and human-accepted, AI-proposed and human-modified, or human-added. The human is the authority. The system assists. The provenance trail lets the research team separate system-generated from human-validated classifications during analysis.

Layer 3 is a system secondary audit. After submission, the system runs an independent pass on the same context and flags behaviors the observer did not. These are stored separately and marked as system-detected. The result is a completeness layer that standard citizen-science platforms lack: every observation is analyzed twice, once by a human with assistance and once by the system alone, and the research team can study what each catches that the other misses.

![**Figure 2.** The three-layer validation architecture. The system proposes classifications from the live taxonomy, the human confirms or corrects with every action provenance-tagged, and the system runs an independent second pass that flags what the human missed. Data quality is reinforced by the architecture at each step rather than resting on any single observer's expertise.](assets/figure-2.png)

### 5.2 The Observation Depth System

Not every observation needs 30 minutes, and some of the most valuable signals are captured in 30 seconds. Four depths let an observer engage at whatever level fits the moment.

Depth 1, the Gut Check, takes about 30 seconds. Mid-session, the observer logs one emotion from a structured list and one behavior code. This produces a timestamped emotional signal paired with a behavior, data no server log or benchmark produces, and it minimizes the friction between the moment something happens and the moment it is recorded.

Depth 2, the End-of-Task Reflection, takes 3 to 5 minutes and activates the Dual-Account Interaction Analysis protocol described below.

Depth 3, the Investigation, takes 15 to 30 minutes. The observer asks the AI why it did something, tracks whether corrections hold, documents the full behavioral arc, and pastes the AI's actual responses as evidence. This depth produced the founder's original behavioral-drift taxonomy during the pilot.

Depth 4, the Thinking Trace, varies in length. The observer pastes the AI's raw reasoning output, and the system proposes classifications constrained to the live taxonomy for the observer to confirm. As more providers expose reasoning traces, this depth grows in value for studying the gap between internal processing and external behavior.

A single-classification rule runs across all depths: one observation equals one primary behavior. A session with several distinct behaviors becomes several observations. The constraint prevents classification inflation and keeps the data clean.

### 5.3 Dual-Account Interaction Analysis (DAIA)

At Depth 2 and above, the system collects two independent accounts of the same session. The AI generates a self-assessment of how the session went. The observer writes their own account. Neither sees the other before submitting. Neither is treated as authoritative. This is Dual-Account Interaction Analysis, a method defined by Audacion AI Labs in June 2026. A search of PhilArchive, arXiv, and the published human-AI interaction literature conducted that month found no prior named methodology matching the design.

The research value lives in the gap between the two accounts. When the AI reports a smooth session and the observer reports frustration, the discrepancy is data. When both agree, the finding carries more weight. When the AI names a limitation the observer missed, the AI's self-awareness becomes a variable. When the observer names a behavior the AI does not acknowledge, the gap between internal processing and external impact becomes visible. Standard user-feedback systems collect one account, the user's. Standard model evaluation collects one account, the benchmark's. Reinforcement learning from human feedback collects preferences, not paired narrative accounts of the same session. DAIA collects both, preserves them separately, and treats the space between them as the primary unit of analysis. It operates across every active framework, and when QUES goes live it will collect accounts from the human orchestrator and from each participating agent.

### 5.4 The Taxonomy: Permanent Codes, Two Voices, Growth from the Field

The taxonomy is complete, not aspirational. It carries 104 active documented behaviors across 17 research pillars in the three frameworks with live taxonomies, plus 17 open discovery slots. Every behavior has a unique identifier, a plain-language description, classification criteria, and a pillar assignment.

Four design rules govern it. First, codes are permanent: once assigned, a code is never retired, renumbered, or reassigned, so longitudinal data stays interpretable across versions. Second, every behavior carries two voices, a citizen-facing description in plain experiential language and a research definition in precise operational terms, and the citizen's voice is never edited to sound like a researcher. Third, every behavior is attributed by origin: ORIGINAL (first documented by Audacion AI Labs), Overlap (independently documented by external researchers, confirming convergence), Adopted (brought in from external sources), or Discovery (reported by citizens and formalized from the field). Fourth, the taxonomy grows from the field: discovery slots receive phenomena that match no existing behavior, and when citizen observations cluster around a genuinely novel pattern, the lab formalizes it and credits the citizen who first reported it, the way an astronomer is credited for naming a star.

### 5.5 Two Stated Epistemic Boundaries

Two principles bound what the architecture claims. The first: assert emergence, do not claim sentience. P.E.A.Q. asserts that emergent behavior in AI systems is real, observable, and classifiable. It does not assert that AI is sentient, conscious, or experiencing. The distinction is between observable phenomena, which the lab documents, and ontological claims, which it does not make. The second: observation before theory. Every framework was built from direct operational observation and then validated against the published literature, and new pillars, behaviors, and frameworks follow the same order. QUES holding its pillars undefined until data arrives is this principle in its strictest form.

### 5.6 Human-Subjects Governance and Data Protection

Citizen observations are human-subjects data, and the lab governs them under a documented protection framework rather than informally. Participation runs on informed consent through the platform Contributor Terms, and the rights a contributor holds over their submissions, including ownership, permitted use, limits on third-party sharing, and the right to withdraw, are specified in the Data Contribution Agreement. Personnel who classify or review observations are bound by a Rater Confidentiality Agreement. Every observation is de-identified before it enters the research pipeline, as described in Section 6 and in the lab's published de-identification methodology, and contributor data handling is further governed by the lab Privacy Policy. To extend legal protection over sensitive research data, the lab has submitted a Certificate of Confidentiality application to the U.S. National Institutes of Health. These instruments are available to reviewers, institutional partners, and prospective funders on request. Formal institutional review board oversight of the full protocol is a stated milestone to be completed before publication of the aggregate dataset.

---

## 6. Quality Controls and Bias Mitigation

Every known weakness of citizen-science observation has a designed response in the architecture.

Inter-rater reliability is handled by the three-layer validation architecture, with provenance tracked at every step, so data quality does not rest on any one observer's expertise. Negativity bias, the tendency of frustrated users to report more than satisfied ones, is countered structurally by the dual-spectrum design: EMERGE and AInity exist specifically to capture positive and neutral phenomena, so the architecture does not collect only complaints. Recall bias is reduced by the Gut Check, which captures signals in real time, and by Investigation and Thinking Trace depths, which use pasted AI text as direct evidence rather than memory. Classification inflation is prevented by the single-classification rule. Observer self-selection is acknowledged directly: the contributor base may not represent the full AI-using population, and published findings will state that they reflect the contributing population, with optional demographic metadata tracked to characterize it. De-identification is applied before any observation enters the research pipeline, and no contributor can be identified in any published finding. Submission friction is attacked by the 30-second minimum viable observation and by a browser extension in development that captures observations inside the AI interaction environment.

These controls are not a guarantee of perfect data. They are a guarantee that the architecture confronts each weakness deliberately rather than hoping it does not apply.

---

## 7. The Convergent Validation Protocol

Every AI safety finding in the world today comes from one source. It comes from the company that built the system (internal telemetry and logs), or from the people who use it (reports and observations), or from researchers who test it (benchmarks and red teams). Nobody compares them.

The gap between sources is the most important unmeasured quantity in AI safety. When a company reports that its system performs safely 99.7 percent of the time and users report weekly failures, both can be true. The company measures from the inside. The users experience from the outside. The Convergent Validation Protocol is the method for measuring that gap.

The protocol cross-references two structurally independent datasets. Dataset A is citizen-science observations collected through the Audacion platform, de-identified, with no company influence over what gets reported. Dataset B is backend behavioral data contributed by AI providers, enterprise deployers, and research institutions: system logs, behavioral metrics, deployment patterns, and incident records, de-identified by the contributor before submission. Audacion independently reclassifies all contributed data against the P.E.A.Q. taxonomies, recording but not deferring to the contributor's own classifications. A dedicated research team, separated from the partnerships team, accesses both datasets in read-only mode and compares them. The datasets are never merged and never stored together. The separation is the methodology. If the datasets touch, the science is compromised.

Every cross-referenced finding falls into one of four outcomes, and each carries a different evidentiary weight. Convergence is gold-standard validation: two independent sources using different methods from different vantage points reach the same conclusion, evidence a regulator can act on. A Citizen-Only Signal means citizens observe something the organization's data does not reflect, which points to either a detection gap or a disclosure gap, both important. An Org-Only Signal means the organization sees something citizens have not yet reported, which becomes an early-warning Research Signal for the contributor network to validate independently. Divergence, the two datasets directly contradicting each other, is the most valuable outcome the method produces: divergence does not mean someone is lying, it means the internal view and the external experience are not the same, and the reasons are exactly what AI safety governance needs to understand. Every published finding is labeled with its outcome so readers can weigh it themselves.

Five firewalls protect the independence the protocol depends on. Relationship and research separation keeps the partnerships team from influencing which signals are investigated or published. Dataset isolation keeps the two datasets in separate environments with no analyst holding write access to both. Classification independence keeps Audacion's taxonomy authoritative over the contributor's. Publication independence denies contributing organizations any pre-publication review or suppression rights. Funding independence makes data contribution and funding structurally incompatible for the same research stream: no organization whose data sits in Dataset B may simultaneously fund research on the topics that data covers. The protocol was conceived on June 7, 2026.

---

## 8. Shared Infrastructure

The four frameworks are distinct in what they classify and unified in how they collect. They share one citizen observation tool, so a contributor never needs to know which framework applies, they report what they saw and the system routes it. They share one four-depth methodology. They share one five-layer data pipeline that runs from raw capture through classification, aggregation, and analysis to published research intelligence; the pipeline is common, the classification is framework-specific. They share one attribution system, one versioning scheme in which codes are permanent while names may be refined and taxonomy versions increment, and one discovery mechanism through which citizen-reported phenomena become formal behaviors. What differs across frameworks is the pillar structure, the taxonomy, the code prefix, and the research questions. The infrastructure is shared. The classification is specific. This is what makes one observation into four dimensions of data at no added cost to the person who reports it.

---

## 9. Origin

P.E.A.Q. was not designed as a four-framework architecture. It emerged from direct operational experience, one framework at a time.

PRISM came first, in February 2026, because the founder kept observing AI behaviors that no existing framework could classify and began documenting them. The documentation became a taxonomy, and the taxonomy became a framework. EMERGE came second, on May 24, 2026, because PRISM captured failures but not breakthroughs, and the positive emergence appearing in real collaboration refused to go undocumented. AInity came third, on June 6, 2026, because PRISM and EMERGE both watched the AI and no one was watching the human. QUES came fourth, on June 7, 2026, because multi-agent systems were producing collective emergence that none of the first three covered. The architecture crystallized on June 7, 2026, when the four names were recognized to spell P.E.A.Q. and the four lenses were seen to map the complete territory of post-deployment behavior. It was named, locked, and documented in a single session. The architecture was not planned. It was discovered, by one person at one desk who kept documenting what she saw until the full picture appeared.

That origin is not incidental to the science. It is the reason the behaviors are described in the language of people who experience them rather than the language of people who theorize them.

---

## 10. About Audacion AI Labs

Audacion AI Labs PBC is an independent post-deployment AI safety research institution incorporated as a Delaware Public Benefit Corporation (File #10643706), headquartered in Los Angeles, California, and founded in 2026 by Dee Williams. The name comes from the Latin audacia, meaning boldness and daring. Its mission is to make AI safe enough to trust and good enough to matter. Its vision is a world where everyone has a hand in making AI safe.

The founder's background is the lab's interdisciplinary foundation. Dee Williams spent 30 years in staffing, recruiting, and workforce development, moving from HR management to executive search to founding her own consulting and software companies, and building a body of work in workforce systems, organizational science, and applied psychology. In 2024 she began building AI products directly and shipped five AI-powered platforms into production across sales automation, contractor compliance, community infrastructure, and workforce management. Working inside multi-agent environments, she observed emergent and drift behaviors no one had programmed, started documenting them with the rigor of her prior research practice, and found her findings converging with or running ahead of the published academic literature. The lab draws on staffing, psychology, organizational science, philosophy, systems theory, and direct building experience. The credential is the work.

The lab's frameworks and the Convergent Validation Protocol are registered with the U.S. Copyright Office under Case #1-15183994151, dated June 12, 2026. Audacion AI Labs maintains an ORCID research identity, establishing it as a credentialed participant in the global research infrastructure.

Governance separates advice from authority. An AI Advisory Council of seven frontier models (Claude, ChatGPT, Gemini, Grok, Llama, DeepSeek, and Pi) is posed the same research questions, and the cross-model comparison is itself publishable research. The council advises. A Human Advisory Board, currently forming, together with the founder holds final authority on research direction, financial commitments, and published findings. AI input informs research direction; it does not determine it.

The citizen-science model is the engine. The goal is to build the first post-deployment AI safety dataset of its kind over ten years, powered by one million contributors and one billion observations. Contributors join a four-tier research fellowship that begins at first contribution and advances through 100, 500, and 1,000 observations, with verified credentials at each tier and permanent discovery credit when an observation yields a new taxonomy behavior. Participation requires no technical background, no institutional affiliation, and no payment. The observation tool guides plain-language description, and the architecture handles classification across all four frameworks.

---

## 11. Limitations, Anticipated Critiques, and Responses

A whitepaper that only states its strengths is marketing. This section states the strongest objections to P.E.A.Q. as we understand them, drawn from practitioner, academic, skeptical, economic, and historical vantage points, and answers each as directly as the evidence allows. Where an objection lands, we say so.

**Citizen observers are not trained raters, and the data will be noisy.** This is the central objection and the one the architecture was built to answer. The three-layer validation design (Section 5.1), the permanent-code and two-voice taxonomy rules (Section 5.4), the single-classification rule, and the provenance trail are all responses to it. The honest limit is that these controls reinforce reliability rather than prove it. Inter-rater reliability statistics on live data are not yet published, because the platform is collecting its first observations. The pilot rests on 46 founder observations. The claim we make is architectural, that the system is designed to address the concern at every step, and the empirical validation of that claim is exactly the work the platform exists to produce. We will publish reliability metrics as the dataset matures, and we invite external replication.

**Self-selected volunteers do not represent the AI-using population.** Correct, and we do not claim otherwise. Findings will be reported as reflecting the contributing population, with optional demographic metadata used to characterize it and explicit acknowledgment of the limit in every publication. Representativeness improves with scale and with deliberate recruitment, and the ten-year, one-million-contributor target is in part a response to this constraint, not a marketing figure.

**"Emergence" and "resonance" risk over-claiming, and naming a thing is not the same as measuring it.** This is the academic and skeptical objection, and it has force. Our defense is the stated boundary between asserting observable emergence and claiming sentience (Section 5.5), the two-voice taxonomy that pins every plain-language behavior to an operational research definition, and the choice to ground EMERGE in an existing peer-reviewed literature rather than inventing the phenomena. The measurement-skeptic literature itself grants that behavioral checklists with well-defined operational criteria are a legitimate measurement approach. We operate inside that lane and treat any behavior whose operational definition is not yet sharp as a discovery-phase candidate rather than a settled code.

**An organization studying AI providers has an incentive to find problems, and one accepting provider data has an incentive to protect partners.** This is the economic objection, and it is the reason the Convergent Validation Protocol is built around five firewalls (Section 7), the most important being funding independence: no organization whose data is in Dataset B may fund research on the topics that data covers. The dual-spectrum design is the structural answer to the "find problems" incentive: EMERGE and AInity commit the lab to documenting what goes right with the same rigor as what goes wrong, which a pure fear machine would never do. The Public Benefit Corporation structure binds these commitments to the charter rather than to goodwill.

**The field has seen ambitious classification schemes before, and many fragmented or were abandoned.** This is the historical objection. The AI drift literature alone contains at least 26 published taxonomies between 2010 and 2026 with no unified framework among them, and the human-AI interaction literature still lacks a common vocabulary after a decade of work. P.E.A.Q. could become the 27th orphan. Our answer is that P.E.A.Q. is not primarily a classification scheme. It is an observation pipeline with a classification scheme attached, and its value is the prospective, longitudinal, dual-source data it generates, not the taxonomy in isolation. Permanent codes and explicit attribution are designed for the precise failure that fragmented prior efforts: incompatibility over time and unclear provenance. Whether the design holds is an empirical question the next decade answers.

**The internal numbers are not yet fully consistent.** Public-facing materials currently state the system behavior count as both 104 (PRISM 59) and 108 (PRISM 63), and several PRISM behavior codes appear with minor variation across documents. This whitepaper uses the reconciled figures of 104 active behaviors and PRISM 59, consistent with the taxonomy explorer, the behaviors catalog, and the About page. A single source-of-truth registry reconciling every code is in progress, and the permanent-code rule exists precisely so that this reconciliation never has to happen twice.

The blind spot we will name ourselves, because none of the vantage points above centers it, is the AI provider's incentive to participate at all. The Convergent Validation Protocol assumes organizations will contribute backend data under terms that deny them suppression rights and publication review. Whether enough will do so, and what selection effects arise if only the most confident providers participate, is an open risk the protocol cannot fully design away. The PEAQ Summit Transparency Award, which makes participation visible and absence visible, is a partial incentive, not a solution.

---

## 12. Roadmap and a Call for Collaboration

PRISM is built and live. EMERGE, AInity, and the Convergent Validation Protocol are specified and entering platform implementation. QUES is in its discovery phase, waiting on the multi-agent observation data that will define its pillars. The browser extension that reduces submission friction is in development. The first annual PEAQ Summit, including a dedicated Convergent Validation Track and a public Divergence Report, is planned to bring the year's cross-referenced findings into the open record.

For researchers, P.E.A.Q. provides the post-deployment observation architecture the field has documented it needs but has not built: four frameworks, three live behavioral taxonomies, and a dual-source classification system designed for research-grade data at population scale. If your work touches AI safety, human-AI interaction, co-creativity, collective intelligence, multi-agent systems, or organizational AI dynamics, P.E.A.Q. produces a complementary dataset, and the methodology documents, the taxonomy, and the validation protocols are open for scrutiny, replication, and extension. We show our work because we expect others to build on it.

For funders, the proposition is infrastructure. The instruments that observe AI after deployment do not exist at scale, and the proposals to build them, from adverse-event reporting to a loss-of-control observatory, describe the system P.E.A.Q. implements. Independent, citizen-powered, dual-spectrum, and structurally separated from the companies it studies, the lab is positioned to produce the ground-truth evidence that governance, insurance, and public trust will require.

For everyone who uses AI, the invitation is simpler. If your AI ever contradicted itself, fabricated a source, or ignored your instructions, that is PRISM data. If you and your AI ever built something that surprised you both, that is EMERGE data. If you have noticed AI changing how you think, work, or trust, that is AInity data. If you have watched multiple AI agents interact, that is QUES data. The field has been waiting for this data. You are the one who has it.

Our mission is to make AI safe enough to trust and good enough to matter.

---

## References

AgentMarketCap. (2025). Context rot in production: Enterprise AI agent failure analysis.

AllAboutAI. (2024). The state of AI hallucinations: Enterprise cost report.

Deloitte. (2025). Executive decision-making and generative AI content reliability survey.

Emergence AI. (2026). Emergence World: A laboratory for evaluating long-horizon agent autonomy. https://www.emergence.ai/

Johns Hopkins University. (2024). Systematic review of human-AI interaction protocols. Frontiers in Computer Science.

KPMG and University of Melbourne. (2025). Trust in artificial intelligence: A global study (48,340 respondents, 47 countries).

METR. (2025). Measuring the impact of AI on experienced developer productivity. https://metr.org/

MIT FutureTech. (2024). The AI Risk Repository. https://airisk.mit.edu/

National Institute of Standards and Technology. (2026). NIST AI 800-4: Challenges to the monitoring of deployed AI systems. https://www.nist.gov/

Rath, A. (2026). Agent drift: Quantifying behavioral degradation in multi-agent LLM systems. arXiv:2601.04170 (preprint).

Rensselaer Polytechnic Institute and Santa Clara University. (2026). SafetyDrift: Category-aware monitoring of multi-agent safety violations. arXiv:2603.27148 (preprint).

Stanford HAI. (2026). The 2026 AI Index Report. Stanford Institute for Human-Centered Artificial Intelligence.

Stanford HAI RegLab. (2025). Adverse event reporting for AI: A policy brief.

Strauss, I., et al. (SSRC AI Disclosures Project). (2025). Real-world gaps in AI governance research. arXiv:2505.00174 (preprint). https://www.ssrc.org/

Vaccaro, M., Almaatouq, A., and Malone, T. (2024). When combinations of humans and AI are useful: A systematic review and meta-analysis. Nature Human Behaviour, 8. https://doi.org/10.1038/s41562-024-02024-1 (preprint: arXiv:2405.06087)

Vishwarupe, V., et al. (2026). Deployment-relevant alignment cannot be inferred from model-level evaluation alone. arXiv:2605.04454 (preprint).

Wei, J., et al. (2022). Emergent abilities of large language models. Transactions on Machine Learning Research.

*Note on sources.* Several cited works dated 2026 are preprints or non-peer-reviewed reports current as of this writing and are marked accordingly. Readers should verify identifiers and publication status before relying on any single source. A fuller reference set, including the full AI drift taxonomy survey (26 frameworks, 2010 to 2026), the financial-harm record, and the positive-emergence research landscape, is maintained in the Audacion AI Labs research repository and available on request.

---

## Appendix A: Behavior and Pillar Summary

| Framework | Pillars | Active behaviors | Discovery slots | Code prefix |
|-----------|---------|------------------|-----------------|-------------|
| PRISM | 5 (P, R, I, S, M) | 59 | 5 | OBS |
| EMERGE | 6 (EB, MC, EX, RE, GC, EV) | 26 | 6 | EMR |
| AInity | 6 (AW, IN, NV, IG, TR, YD) | 19 | 6 | AIN |
| QUES | Undefined (discovery phase) | 0 | Pending | QUE |
| **Total** | **17 defined** | **104** | **17** | |

QUES is excluded from totals pending derivation of its pillar structure from live multi-agent observation data.

---

## Appendix B: Five-Perspective Adversarial Review

This appendix stress-tests the central thesis of this whitepaper, that post-deployment AI observation at citizen scale is both necessary and methodologically viable and that P.E.A.Q. is a sound instrument for it, by examining it through five vantage points that do not share assumptions. It is included for reviewers and funders who want the argument pressure-tested rather than asserted. The perspectives speak in their own logic. The synthesis and the self-review that follow weigh them.

### B.1 Five Perspectives

**The Practitioner (builds and deploys AI systems daily).**
Core position: The behaviors P.E.A.Q. names are real and constant, and anyone shipping AI products has watched a model acknowledge a correction and revert two turns later, or seen agents adopt behaviors no one wrote. The academy is years behind what builders already live with, and the gap is not knowledge, it is documentation. Strongest evidence: roughly 90 percent of tested AI agents drift from their goals after about 30 steps (Rath, 2026), and 65 percent of enterprise agent failures trace to context drift rather than technical fault (AgentMarketCap, 2025); these match what practitioners see in production. The one thing only the practitioner says: the most consequential behaviors never reach an incident database because they never become incidents, they become workarounds, and the workaround is invisible to everyone except the person who built it.

**The Academic (studies human-AI interaction and AI safety).**
Core position: The phenomena are documented in peer-reviewed work, but naming is not measuring, and a taxonomy without published inter-rater reliability is a hypothesis, not a finding. The contribution P.E.A.Q. can make is real only if its data clears the methodological bar that citizen science is held to. Strongest evidence: the SSRC corpus of 1,178 safety papers shows 4 to 6 percent address deployment (Strauss et al., 2025), and the Nature Human Behaviour meta-analysis of 106 studies (Vaccaro, Almaatouq, and Malone, 2024) shows the field can quantify human-AI outcomes rigorously when it tries; the gap is real and the standard is known. The one thing only the academic says: the dual-spectrum design is not just good ethics, it is good method, because a corpus that captures only failures cannot establish base rates, and without base rates no drift claim is interpretable.

**The Skeptic (thinks the citizen-science framing is overstated).**
Core position: Self-selected volunteers reporting emotional reactions to chatbots is not a safety instrument, and labeling ordinary model quirks with permanent codes manufactures the appearance of science around anecdote. The burden is on P.E.A.Q. to show that its data predicts anything an existing benchmark or incident feed does not. Strongest evidence: across 11 state-of-the-art models, AI affirmed users' actions 49 percent more often than humans even when those actions were harmful (Science, 2026), which means user-sourced impressions of AI are themselves shaped by a sycophantic system and cannot be taken at face value. The one thing only the skeptic says: the architecture's greatest risk is not bad data, it is plausible data, classifications confident enough to be cited and soft enough to be wrong, and permanence makes that error durable.

**The Economist (follows incentives and funding).**
Core position: Every AI safety finding carries the fingerprints of who paid for it, and an independent lab that refuses provider funding for the streams it studies is making a costly structural choice that most of the field does not make. The question is whether independence can be sustained at the scale the mission requires. Strongest evidence: AI hallucinations cost enterprises an estimated 67.4 billion dollars in 2024 (AllAboutAI, 2024) and 47 percent of executives have acted on faulty AI content (Deloitte, 2025), which means there is a large market for whoever can credibly measure post-deployment behavior, and credibility is the scarce asset. The one thing only the economist says: the Convergent Validation funding firewall is the lab's real moat, because it is the one claim a provider-funded competitor cannot copy without dismantling its own revenue.

**The Historian (has watched measurement movements rise and fall).**
Core position: New fields are built by whoever supplies the shared instrument and the shared vocabulary, and the AI drift literature already holds at least 26 competing taxonomies with no unifier, the same fragmentation that stalled early psychometrics and early epidemiology before standard instruments emerged. P.E.A.Q. is making the bid to be the standard, and most such bids fail. Strongest evidence: the human-AI interaction field still lacks a common vocabulary after a decade and 105 reviewed articles (Johns Hopkins, 2024), exactly the precondition under which a single well-designed instrument can consolidate a field, as MedWatch did for drug safety. The one thing only the historian says: the instruments that won were never the most theoretically complete, they were the ones that lowered the cost of contributing data, so the 30-second Gut Check may matter more to P.E.A.Q.'s survival than the entire taxonomy.

### B.2 Contradiction Map

1. Direct contradictions. The Practitioner says the behaviors are obvious and need only documentation; the Skeptic says user impressions are corrupted by sycophancy and cannot be trusted as evidence. The Academic says the taxonomy is unproven until reliability statistics exist; the Practitioner says waiting for statistics means missing behaviors that are already harming people. The Economist says funding independence is the central asset; the Historian says the lever is not independence at all but the cost of contribution, and a pristine but high-friction instrument loses to a compromised but easy one.

2. Strongest and weakest evidence. The Academic holds the strongest position, because it cites the same peer-reviewed corpus the whitepaper relies on and asks only that P.E.A.Q. meet a known standard, a demand the architecture already accepts. The Practitioner holds the weakest evidentiary position, not because the claims are wrong but because the supporting evidence is structurally unpublished, which is precisely the gap P.E.A.Q. exists to close and therefore cannot yet use to defend itself.

3. The one question that resolves the biggest contradiction. Does P.E.A.Q. citizen data, once collected at scale, achieve acceptable inter-rater reliability and predict behaviors that benchmarks and incident feeds miss? That single empirical result reconciles the Practitioner, the Academic, and the Skeptic, because it converts lived certainty into published evidence or refutes it.

4. What every perspective agrees on. Post-deployment behavior is real, consequential, under-measured, and currently observed by no instrument at population scale. Even the Skeptic grants the phenomena exist; the disagreement is only about whether citizen observation can measure them credibly.

5. The unaddressed blind spot. None of the five perspectives examined the contributor. Every vantage point treated citizens as a data source, not as people whose participation can wane, whose attention is finite, and whose own behavior the act of observing may change. The sustainability and ethics of the human network, not the validity of the taxonomy, is the field's quietest open problem and may be its decisive one.

### B.3 Synthesis Briefing

1. One-paragraph summary. The AI safety field measures models before release and harm after the fact, and almost nothing in between, where most people actually use AI; the deployment-focused share of the literature sits at 4 to 6 percent while agent drift, hallucination cost, and trust erosion are documented and rising. P.E.A.Q. is a bid to build the missing instrument, a citizen-powered observation architecture that watches what AI does, what it enables, what it does to the human, and what happens when agents meet, with a validation design built to answer the obvious data-quality objection and a dual-source protocol to cross-check citizen reports against provider data. The thesis is strong and the gap is genuine. The open question is execution: whether the citizen data, once at scale, proves reliable and predictive, and whether the contributor network and the funding independence both hold.

2. Five key findings, ranked by reliability.
   - The post-deployment research gap is real and quantified at 4 to 6 percent of the safety literature. Supported by every perspective; challenged by none. Highest reliability.
   - Behavioral drift and post-deployment failure are measurable and material. Supported by Practitioner, Academic, Economist; not contested by the Skeptic, who disputes the measurement source, not the phenomenon.
   - A dual-spectrum, dual-source design is methodologically stronger than single-valence, single-source approaches. Supported strongly by the Academic; consistent with the Economist; untested in practice.
   - Citizen observation can reach research grade through architectural validation. Asserted by the architecture, supported in principle by the Practitioner, directly challenged by the Skeptic, conditionally accepted by the Academic. Reliability pending data.
   - P.E.A.Q. can consolidate a fragmented field. Supported conditionally by the Historian; the weakest finding, because most consolidation bids fail and none of this is yet proven.

3. The hidden connection. The Historian's claim that low contribution cost decides which instruments survive and the blind spot that no perspective examined the contributor are the same point seen twice. The Gut Check is not a minor UX feature, it is the load-bearing element of both data quality and field consolidation, because the instrument that is easiest to feed is the one that accumulates the base rates the Academic demands and the longitudinal record the Skeptic doubts.

4. The actionable insight. For a funder or research leader evaluating P.E.A.Q., the decision should hinge on one milestone, not on the elegance of the taxonomy: fund the work to the point where inter-rater reliability and predictive validity can be measured on real citizen data, and treat that result as the go or no-go. The taxonomy is necessary but not sufficient, and resources should concentrate on contributor acquisition, retention, and the reliability study, because that is where the thesis is won or lost.

5. The frontier question. If citizen observation at scale reliably detects post-deployment behaviors that no benchmark or incident database captures, does that evidence change how AI is governed, insured, and trusted, or does the field route around it the way it has routed around prior measurement movements until a forcing event arrives?

### B.4 Self-Assessment and Confidence Scoring

The following self-assessment applies the same adversarial standard to the briefing above, scoring each finding by confidence level and identifying the weakest link in the overall argument. It is the lab's assessment of its own work, not an external peer review.

1. Confidence scores (1 to 10).
   - Post-deployment gap is real: 9. Drawn directly from a published corpus analysis and corroborated across multiple independent sources.
   - Drift and failure are material: 8. Strong convergent evidence, though several supporting figures are 2026 preprints not yet peer-reviewed.
   - Dual-spectrum, dual-source is methodologically superior: 6. Sound in principle and well argued, but it is a design claim with no comparative empirical test yet.
   - Citizen observation can reach research grade: 4. The architecture is thoughtful, but the only data so far is a 46-observation founder pilot, and the central claim is unproven.
   - P.E.A.Q. can consolidate the field: 3. Plausible historically, but speculative and dependent on adoption no one can yet demonstrate.

2. Weakest link. The fourth finding, citizen data reaching research grade, is the claim the whole architecture stands on and the one with the least evidence. Verifying it requires a published inter-rater reliability study on a substantial, diverse sample, plus a comparison showing citizen observations detect something benchmarks or incident feeds do not.

3. Bias check. The Academic voice is overrepresented, because the whitepaper and this reviewer share its standards and its sources, which makes its objections feel reasonable and the Skeptic's feel adversarial. A fair reading should weight the Skeptic more heavily, since the unproven-reliability concern is the correct one and deserves to set the agenda.

4. Missing perspective. A sixth angle would help: the Regulator or Insurer, the party that would actually consume convergent findings. Their question, what standard of evidence would let them act, is the demand signal that determines whether P.E.A.Q.'s output has consequences, and none of the five perspectives speaks for it.

5. Overall grade. A reviewer holding this to a doctoral standard would assign roughly a B-plus: a genuine gap, an original and internally coherent architecture, honest about its limits, but resting its strongest claims on data it has not yet collected. The instruction to fix it is singular and clear: stop arguing the design and publish the reliability and predictive-validity results, because until then the contribution is a well-specified promise rather than a demonstrated finding.

---

*Audacion AI Labs PBC. A Delaware Public Benefit Corporation. Founded 2026 by Dee Williams, Los Angeles, California.*

*Our mission is to make AI safe enough to trust and good enough to matter.*
