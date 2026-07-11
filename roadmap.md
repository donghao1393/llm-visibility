# Research Roadmap

## Paper 1: Position Paper (Current)
**Title**: *Visibility as the First Line of Defense*

**Status**: Preprint, June 2026

**Contribution**: Names and defines "visibility" as a first-order LLM safety concept. Argues for input quality over output auditing. Introduces the narrow-bandwidth argument distinguishing LLM input from tabular ML input. Proposes visibility scoring framework (source count, provenance ratio, constraint density, temporal freshness).

**Target venue**: AIES (AAAI/ACM Conference on AI, Ethics, and Society) or FAccT (Fairness, Accountability, and Transparency)

---

## Paper 2: Quantitative Framework (Planned)
**Title**: *Measuring Visibility: A Quantitative Framework for LLM Input Quality*

**Contribution**: Operationalizes visibility metrics. Validates the Deflection Dynamics Hypothesis (Proposition 2) through controlled experiments: that output reliability is inversely proportional to context length and directly proportional to constraint density. Experiments will vary F (constraint count) and m (token length) across fixed tasks, measuring output accuracy and hallucination rate to confirm the $V=F/m$ relationship. Develops automated visibility scoring tool.

**Prerequisites**: 
- Experimental infrastructure for controlled prompt variation
- Dataset of prompt-output pairs with provenance annotations

---

## Paper 3: Empirical Study (Planned)  
**Title**: *Visibility-Driven Guardrails: An Empirical Study of Input-First vs. Output-First Safety*

**Contribution**: Head-to-head comparison of visibility-based guardrails vs. traditional audit-based guardrails in a real-world agent deployment. Measures: false positive rate, reviewer fatigue, task completion rate, safety incident rate.

**Prerequisites**:
- Paper 2's quantitative framework
- Access to a production or semi-production agent environment

---

## Research Questions to Explore

1. Can visibility be measured automatically at prompt time (pre-generation)?
2. What is the empirical relationship between visibility score and downstream accuracy/calibration?
3. Does visibility-first safety reduce reviewer fatigue compared to audit-first safety?
4. How does the narrow-bandwidth argument hold across different LLM architectures and context window sizes?
5. Can digital twins be instrumented to automatically compute provenance coverage for industrial LLM applications?
