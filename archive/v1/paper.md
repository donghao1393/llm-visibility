# Visibility as the First Line of Defense: Reframing LLM Agent Safety Through Input Quality

**Author**: Dong Hao <donghao1393@gmail.com>

**Status**: Preprint — First authored June 28, 2026

---

## Abstract

Current agent safety frameworks prioritize output auditing: layered guardrails, LLM-as-judge evaluators, and human-in-the-loop escalation. We argue this approach suffers from infinite recursion — auditing black boxes with more black boxes — and from false-positive fatigue, where overzealous guardrails train reviewers to rubber-stamp alerts. We propose an alternative: **visibility** — the measurable degree to which an LLM can "see" the problem domain through structured, provenance-tracked input — as the primary safety mechanism. We demonstrate that (1) LLMs have fundamentally narrow-bandwidth input channels compared to tabular machine learning models, making input quality disproportionately consequential; (2) visibility is inherently measurable and creates natural accountability — "whoever needs the LLM's output is responsible for ensuring it can see"; and (3) visibility-based safety can be operationalized through digital twins, provenance tracking, and deterministic post-generation verification. We argue that guardrails should be downgraded from primary defense to secondary safety net, triggered only when visibility is insufficient.

---

## 1. Introduction: The Audit-Industrial Complex

The dominant paradigm in LLM agent safety treats the model as an untrustworthy black box that must be surrounded by layers of external auditing. Farimani's MAESTRO framework [1] proposes seven layers of security — from foundation model hardening to compliance — with each layer adding evaluation nodes, risk scorers, and escalation paths. HELM [2] argues for evaluating models across 42 scenarios and 7 metrics. LangSmith, Helicone, and TraceLoop provide observability infrastructure for monitoring agent behavior in production.

This approach is not wrong; it is incomplete in its default assumption. The implicit premise is: *the input will be whatever the user provides, and safety must be enforced entirely on the output side*. We argue this premise should be inverted. **Input quality is the first line of defense. Output auditing is the last resort.**

We introduce the concept of **visibility** — the measurable degree to which an LLM's input provides a clear, structured, provenance-tracked view of the problem domain — and argue that safety investment should prioritize increasing visibility over adding audit layers.

---

## 2. The Narrow-Bandwidth Argument

### 2.1 LLMs vs. Tabular ML: Why GIGO Bites Harder Here

The "Garbage In, Garbage Out" (GIGO) principle is contested. Lee-St. John et al. [3] demonstrate that in tabular machine learning, high-dimensional, collinear, error-prone data can outperform clean, low-dimensional data — predictive robustness arises not from data cleanliness but from the synergy between data architecture and model capacity. This appears to challenge the GIGO premise.

However, LLMs have a fundamentally different input architecture. A tabular model receives hundreds or thousands of features simultaneously; correlated errors across features can cancel out through statistical smoothing. An LLM receives a single text prompt. There is no high-dimensional portfolio to absorb noise. **One irrelevant sentence — "it's a beautiful day" — dropped accuracy on a mathematical reasoning benchmark from 17.7% to 13% [4].**

The LLM's input channel is narrow-bandwidth, low-dimensional, and non-redundant. GIGO holds for LLMs with greater severity than for any other class of machine learning model.

### 2.2 The LLM as Interlocutor, Not Machine

If an LLM is treated as a conversation partner — an entity capable of rational dialogue when given sufficient context — then the question shifts from "how do we audit its outputs?" to "how do we ensure it can see enough to answer correctly?"

This reframes safety as a **communication problem** rather than a control problem. The user who needs quality output has the duty to provide quality input. A GRE examiner does not audit the test-taker's reasoning chain; they design questions whose answers are unambiguous when the question is well-posed. The same principle applies to LLM interaction.

---

## 3. Visibility: Definition and Measurement

### 3.1 Operational Definition

**Visibility** (能见度) is the degree to which an LLM's input provides:

1. **Structural completeness**: The problem is described in sufficient detail with explicit constraints.
2. **Provenance coverage**: Each fact or data point in the input can be traced to a known source.
3. **Temporal relevance**: Inputs reflect the most recent known state of the domain.
4. **Domain specificity**: The input uses terminology and context appropriate to the task.

Visibility is relative to the task, not absolute. A blind person's visibility of their surroundings is complete *for the tasks they can perform within their known space*. What matters is not whether the LLM "sees everything" but whether it sees **enough for the current decision**.

### 3.2 Quantifying Visibility

We propose a structured visibility scoring framework:

- **Source count**: Number of independent, verifiable data sources in the prompt.
- **Provenance ratio**: Proportion of factual claims in the prompt that are traceable to a source.
- **Constraint density**: Number of explicit, binding constraints per 100 tokens.
- **Temporal freshness**: Time delta between data generation and prompt construction.

These can be automated. A pre-generation guardrail can compute a visibility score and route low-visibility inputs for human clarification before the LLM ever sees them — a more elegant application of guardrails than post-hoc auditing.

---

## 4. The Audit Recursion Problem

The seven-layer MAESTRO framework introduces evaluation nodes at each layer. In production (as confirmed by Peter Pak in the Emeritus live session [1]), these evaluators are themselves LLMs. An LLM audits another LLM's output; a third LLM audits the auditor. **This is an infinite recursion.**

John Lee, in the Module 6 discussion [1], identified a related pathology: "A monitoring system that pages you at 2am for a non-issue three nights in a row trains you to silence the alert. By the fourth night, when the server is actually down, you sleep through it." **Overzealous guardrails produce the failure they were designed to prevent.**

Our solution: deterministic post-generation verification. Instead of deploying an LLM-as-judge to evaluate output safety, compare source fields against original API responses using code. This post-generation guardrail was implemented in our Tatty capstone system [5] and is architecturally equivalent to the TDD Governance framework [6], which "separates model proposal from deterministic engine authority."

---

## 5. Engineering Implementation: The Tatty Case Study

Tatty is a multi-agent personal assistant for weekend date planning, developed as the capstone project for the Carnegie Mellon University Emeritus Agentic AI program. Its architecture integrates six module-level layers:

| Module | Layer | Visibility Contribution |
|--------|-------|------------------------|
| 2 | ReAct loop with tool calling | API results provide provenance-tracked data |
| 3 | RAG preference retrieval (ChromaDB) | Historical preferences form structured context |
| 4 | Tree-of-Thought Beam Search | Multi-candidate exploration with deterministic Critic |
| 5 | Four-agent Shared State (LangGraph) | Each agent sees only its domain-specific input |
| 6 | 3-layer guardrail (Pre/During/Post) | Post-generation: deterministic source-field verification |

The critical design decision is in Module 6: the Post-generation guardrail is **pure Python code** — venue names in the recommendation text must match Google Places API originals. No LLM is involved in verification. This eliminates the audit recursion problem and the false-positive fatigue that accompanies it.

The system relies on structured, provenance-tracked context (`TattyState`) to ensure guardrails operate on clean, verifiable data rather than vague free-text requests. When visibility is sufficient, guardrails are lightweight. When visibility is insufficient, the system escalates to human review — guardrails as safety net, not primary defense.

---

## 6. Accountability: Visibility Creates Natural Responsibility

The visibility framework creates a natural accountability structure. The entity that needs the LLM's output — the user, the downstream system, the decision-maker — is responsible for ensuring the LLM can see enough to fulfill the request.

This avoids the moral hazard inherent in audit-based safety: auditors are not domain experts, escorter models are not accountable to the end user, and guardrail designers cannot anticipate all failure modes. When visibility is the primary safety mechanism, **the person closest to the task owns the safety of its execution.**

---

## 7. Counterarguments and Boundaries

### 7.1 "From Garbage to Gold" — When GIGO Fails

Lee-St. John et al. [3] correctly demonstrate that in tabular ML, high-dimensional error-prone data can be more predictive than clean, low-dimensional data. However, their argument depends on (1) high-dimensional feature redundancy and (2) statistical smoothing across correlated predictors. LLMs have neither property. An LLM's input is a single text sequence: a single garbage sentence is neither cancelled out by other features nor smoothed by redundancy.

### 7.2 "Who Audits the Visibility Scorer?"

A visibility scoring system could itself be gamed — users who learn to game the score can produce high-visibility but misleading prompts. This is a valid concern. We address it through *provenance verification*: a visibility score must be backed by verifiable source links, not just surface-level structural completeness.

### 7.3 When Visibility Is Insufficient

Some domains have inherently limited visibility — emergencies with incomplete information, novel situations with no training data, or tasks requiring creative exploration. In these cases, output auditing remains necessary. Visibility is not a replacement for guardrails; it is a **prioritization framework** that reduces the frequency and severity of cases requiring audit.

---

## 8. Conclusion

The dominant approach to LLM agent safety — auditing black-box outputs with more black boxes — is architecturally unstable. We propose an inversion: **visibility first, auditing second**. 

This framework is not a rejection of safety engineering. It is a prerequisite: before building seven layers of audit infrastructure, ensure the input is worth auditing. GRE examinations have proctors — but they also have questions designed by domain experts, reviewed by peers, and tested for clarity. The LLM safety community has focused overwhelmingly on the proctor's role and underinvested in the examiner's. 

We call for a rebalancing.

---

## References

[1] Farimani, A.B. "Module 6: Evaluation, Guardrails, Logging & Observability." CMU Emeritus Agentic AI Program, Live Session, June 2026.

[2] Liang, P., et al. "Holistic Evaluation of Language Models." Transactions on Machine Learning Research, 2023.

[3] Lee-St. John, T.J., Lawson, J.L., Piechowski-Jozwiak, B. "From Garbage to Gold: A Data-Architectural Theory of Predictive Robustness." arXiv:2603.12288, 2026.

[4] Kojima, T., et al. "Large Language Models are Zero-Shot Reasoners." NeurIPS, 2022.

[5] Hao, D. "Tatty: A Multi-Agent Personal Assistant for Weekend Date Planning." CMU Emeritus Capstone, 2026. https://github.com/donghao1393/tatty

[6] Hasanli, T., et al. "TDD Governance for Multi-Agent Code Generation via Prompt Engineering." arXiv:2604.26615, 2026.

[7] Kadavath, S., et al. "Language Models (Mostly) Know What They Know." arXiv:2207.05221, 2022.

[8] Bai, Y., et al. "Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback." arXiv:2204.05862, 2022.
