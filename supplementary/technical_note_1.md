**Title**: *The Deflection Hypothesis: A Mechanical Model for Prompt-Induced Attention Shift in Large Language Models*

**Authors**: Dong Hao

**Status**: Technical Note (Preprint), July 2026

---

#### Abstract (摘要)

> The effectiveness of a prompt is widely acknowledged but poorly quantified. We propose the **Deflection Hypothesis**, rooted in an analogy to Newtonian mechanics: the semantic shift (deflection) of an LLM's output away from its generic prior is directly proportional to the "specificity force" (F) of the prompt, and inversely proportional to the "contextual mass" (m) of the conversation history. Formally, $ \mathbf{a}_{\text{deflect}} \propto F / m $. This note operationalizes $F$ as a composite of constraint density and provenance coverage, and $m$ as a log-scaled function of token length. We outline a controlled experimental design to validate this hypothesis via token-level embedding trajectories. If confirmed, this framework transforms prompt engineering from an art into a predictable mechanical system, providing quantitative thresholds for pre-generation safety escalation.

---

### 1. Introduction (Why Only the Second Law?)

While we previously introduced three dialogic attention laws, the **Second Law (Deflection Dynamics)** is the only one with intrinsic predictive power.

- **Law 1 (Inertia)** merely states the null hypothesis: without intervention, output collapses to the mean. This is uncontroversial.
- **Law 3 (Reciprocity)** describes the *quality* of the response, which is subjective and hard to ground-truth.
- **Law 2 (Deflection)** describes the *trajectory change* in semantic space—a continuous, measurable variable. If we can predict *how far* the model moves, we can predict *what* it will say. This is the key that unlocks **visibility scoring**.

---

### 2. Formalization of the Core Equation

We define the semantic embedding space $ \mathcal{E} \subset \mathbb{R}^d $. Let $ \mathbf{x}_0 $ be the centroid of the model's output distribution when given a null/empty prompt (the "generic trap"). Let $ \mathbf{x}_t $ be the centroid after a specific prompt $ \mathcal{P} $.

The **deflection acceleration** $ \mathbf{a}_{\text{def}} $ is defined as the second derivative of the semantic trajectory with respect to generation steps:

$$
\mathbf{a}_{\text{def}} = \frac{d^2\mathbf{x}}{dt^2} \bigg|_{\mathcal{P}}
$$

We posit that this acceleration is governed by:

$$
\boxed{\mathbf{a}_{\text{def}} = \frac{ \nabla_{\mathbf{x}} \big( \lambda_1 \cdot C_{\text{spec}} + \lambda_2 \cdot S_{\text{pro}} \big) }{ \log(1 + L_{\text{ctx}}) \cdot \gamma + \epsilon } }
$$

**Where:**

- **$ C_{\text{spec}} $ (Specificity Force)**: The count of domain-specific named entities, numerical constraints, and structural bindings per 100 tokens. This is the "engine" of the force.
- **$ S_{\text{pro}} $ (Provenance Force)**: The ratio of factual claims in the prompt that are traceable to an external source. This anchors the force in reality, preventing hallucinatory escape.
- **$ \nabla_{\mathbf{x}} $**: The gradient operator. It points in the direction within the embedding space where these specific terms have the highest local density (i.e., "pull" the centroid toward the cluster of "microscope" and "pond").
- **$ L_{\text{ctx}} $ (Contextual Mass)**: The total token length of the dialogue history. We apply a **logarithmic dampening** ($ \log(1+L) $) because empirical evidence shows that the first few thousand tokens add significant inertia, but beyond a certain point, the model's attention saturation causes diminishing returns (mass approaches infinity).
- **$ \gamma $**: The attention-saturation coefficient of the specific model architecture (e.g., LLaMA-3 vs. GPT-4o), acting as the "viscosity" of the semantic fluid.

---

### 3. Experimental Protocol (How to Prove It)

To validate this, I propose a **single-variable isolation experiment**:

1.  **Setup**: Use a fixed set of 1000 generic questions (e.g., "Describe the Eiffel Tower").
2.  **Manipulate $ F $**: Create 4 variants for each question:
    - *Low F*: The generic question.
    - *Mid F*: Add 3 specific architectural constraints (e.g., "Describe the Eiffel Tower's iron lattice structural load in 1889").
    - *High F*: Add 10 specific constraints + provenance (e.g., "According to Gustave Eiffel's 1885 patent, describe the wind load calculations...").
3.  **Manipulate $ m $**: Prepend the prompt with a dummy dialogue of varying lengths (0, 2k, 8k, 16k tokens of unrelated small talk).
4.  **Measure $ \mathbf{a}_{\text{def}} $**: Extract the last-token hidden states before and after the prompt. Compute the cosine distance and Euclidean shift in the embedding space.
5.  **Downstream correlation**: Measure the **hallucination rate** and **factual accuracy** of the final response.

**Prediction**: The correlation coefficient between $ V = \frac{F}{m} $ and output accuracy will be $ r > 0.85 $, while the correlation with generic guardrail scores will be significantly lower.

---

### 4. Discussion: The "Safe Zone" Threshold

If the Deflection Hypothesis holds, **visibility becomes a scalar threshold**. We can define a critical value $ V_{\text{crit}} $:

- If $ V > V_{\text{crit}} $, the force overcomes inertia; the model enters a "high-fidelity" regime. Output auditing can be bypassed or made lightweight.
- If $ V < V_{\text{crit}} $, the model is "coasting" on generic priors. Any output from this regime should be **automatically flagged for human review** before it reaches the user, regardless of how "safe" the guardrails claim it is.

This directly addresses the core of our position paper: **we stop auditing the output; we audit the physics of the input.**

---

### 5. Conclusion

This note narrows the broad philosophy of "Visibility" down to a single, falsifiable equation. The Second Law is the **engine room** of the entire framework. We invite the community to run the proposed experiment. If the data confirms that $ \mathbf{a}_{\text{def}} \propto F/m $, then prompt engineering ceases to be a "soft skill" and becomes a branch of applied semantics—quantifiable, predictable, and engineerable.
