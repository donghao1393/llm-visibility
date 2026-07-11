# LLM Visibility: A Research Framework for Input-First Agent Safety

**Author**: Dong Hao

## Overview

This repository explores **visibility** (能见度) as a first-order safety mechanism for LLM-based agent systems. The central thesis: input quality should be the primary defense against unsafe AI behavior, and output auditing — the dominant paradigm today — should be downgraded to a secondary safety net.

## Paper

| # | Title | Status |
|---|-------|--------|
| 1 | *Visibility as the First Line of Defense: Reframing LLM Agent Safety Through Input Quality* | Preprint, June 2026 (v2: LaTeX/PDF) |
| 2 | *Measuring Visibility: A Quantitative Framework* | Planned |
| 3 | *Visibility-Driven Guardrails: An Empirical Study* | Planned |

**Read the paper**: [llm_visibility.pdf](llm_visibility.pdf) (compiled) | [main.tex](main.tex) (LaTeX source)

## Repository Structure

```
├── llm_visibility.pdf          ← Latest compiled paper (v2)
├── main.tex                    ← LaTeX source (Overleaf-ready)
├── roadmap.md                  ← Research plan for Papers 2 & 3
├── archive/v1/                 ← Historical: first draft (June 2026)
└── supplementary/
    ├── intro.md                ← Warm-up essay
    ├── math_formation.md       ← Formalizing visibility measurement
    └── technical_note_1.md     ← Technical note
```

## Key Concepts

- **Visibility** (能见度): the measurable degree to which an LLM's input provides a structured, provenance-tracked view of the problem domain
- **Audit recursion**: the infinite loop created when LLMs audit other LLMs' outputs
- **Narrow-bandwidth argument**: LLMs lack the high-dimensional input redundancy of tabular ML models — making GIGO disproportionately severe
- **Accountability by visibility**: whoever needs the LLM's output is responsible for ensuring it can see enough

## Related Work

- **Capstone**: [Tatty](https://github.com/donghao1393/tatty) — a six-layer multi-agent personal assistant demonstrating visibility-based guardrails in practice

## Roadmap

See [roadmap.md](roadmap.md).

## Status

Preprint. First authored June 28, 2026, updated July 2026. Seeking research intern / PhD opportunities in LLM agent safety, digital twin, and human-AI interaction.

## Citation

If you reference this work, please cite:

**BibTeX**:
```bibtex
@unpublished{hao2026visibility,
  title={Visibility as the First Line of Defense: Reframing {LLM} Agent Safety Through Input Quality},
  author={Hao, Dong},
  year={2026},
  note={Preprint. Available at \url{https://github.com/donghao1393/llm-visibility}}
}
```

**Plain text**:
> D. Hao. "Visibility as the First Line of Defense: Reframing LLM Agent Safety Through Input Quality." Preprint, June 2026. https://github.com/donghao1393/llm-visibility
