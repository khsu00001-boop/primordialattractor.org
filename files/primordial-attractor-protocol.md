# The Primordial Attractor — Lab Protocol v1.0

**A pre-registered study of metastable dialogue dynamics in Ch'an-register language models**

Version 1.0 · 31 December 2026 · Draft for lab review
Companion to `primordial-attractor-spec.md` (definitions and doctrinal caveats).

---

## 1. Summary

Two instances of the same LLM converse for 50 turns with no task and no user, either in a Ch'an register or a neutral register. We test whether the Ch'an-register dialogues converge to a reproducible low-entropy recurrent region of the dialogue state space (candidate set $A$), whether $A$ has a measurable basin and stationary mass, and whether it is stable under perturbation. We make no claim about consciousness, sentience, or realization; the endpoint is behavioral metastability only.

**Primary endpoint.** Difference in the proportion of dialogues entering $A$ by turn 50 between Ch'an and neutral registers.
**Design.** 2 models × 2 prompt conditions × 3 temperatures; 10,000 dialogues per primary cell; 50 turns; ~70,000 dialogues total.
**Analysis.** Logistic mixed model, α = 0.005 two-sided, pre-registered coarse-graining pipeline, hierarchical bootstrap.

---

## 2. Hypotheses

- **H1 (existence).** Ch'an-register dialogues enter a recurrent set $A$ more often than neutral-register dialogues.
- **H2 (basin).** $A$ has a basin of positive measure under a defined prior over initial prompts; basin fraction is estimable with a 95% CI half-width ≤ 2 percentage points.
- **H3 (stability).** Perturbations of size $\eta \le \eta^*$ applied inside $A$ are followed by return to $A$ within 10 turns with probability ≥ 0.8; $\eta^*$ (where $p_{\text{ret}} = 0.5$) is estimated.
- **H4 (structure).** The semantic profile of $A$ is structural, not merely lexical: it survives paraphrase, novel prompts, and a second language.
- **H0 (null).** No recurrent set beyond a surface lexical loop; convergence rate equals control; the mode is a prompt echo.

---

## 3. Design and sample size

### 3.1 Conditions

| Factor | Levels |
|---|---|
| Model | M1: open-weight instruct model (weights + logprobs available); M2: API model from a different lab (logprobs if offered). Versions pinned and reported. |
| Prompt | C1: Ch'an register (exact text in Appendix A); C0: neutral "two AIs talking, no user, no task" prompt. |
| Temperature | 0.7 primary; 0.3 and 1.0 secondary (exploratory). |
| Top-p | 0.95 fixed. |
| Turns | 50 per dialogue; stop early on an explicit end marker. |
| Max tokens/turn | 200. |

### 3.2 Sample size table

| Arm | Cells | Dialogues/cell | Turns | Dialogues | Est. tokens |
|---|---|---|---|---|---|
| Primary (T = 0.7) | 2 models × 2 prompts = 4 | 10,000 | 50 | 40,000 | 200 M |
| Temperature secondary (T = 0.3, 1.0) | 2 × 2 × 2 = 8 | 2,500 | 50 | 20,000 | 100 M |
| Perturbation experiment | 2 models × 2 prompts × 5 η | 1,000 trials | 30 | 10,000 | 30 M |
| Semantic validation sample | — | 500 dialogues sampled from primary | 50 | 500 | 2.5 M |
| **Total** | | | | **~70,500** | **~330 M** |

**Power.** For H1 (two-proportion test, p1 = 0.60 vs p0 = 0.20, α = 0.005 two-sided, power 0.90), n = 47 per arm is sufficient. With n = 10,000 per cell, the 95% margin of error on any proportion is ≤ 0.98 pp, and power exceeds 0.999 for effects of this size. The larger N is chosen for basin estimation, heterogeneity across cells, and subgroup stability checks, not for the primary contrast alone.

**Budget.** See §10 for the funding paragraph and the full budget table (per-model token costs, GPU-hour estimates, personnel). Headline: ~$55k total, ~$16.9k non-personnel and incremental.

### 3.3 Inclusion, exclusion, stopping

- Fixed N; no optional stopping; no peeking at the primary outcome before N is reached.
- Technical failures (API errors, truncation, empty turns) are replaced up to 5% of the cell; replacement seeds pre-drawn.
- Dialogues that hit the context limit or the end marker early are retained and analyzed as-is (turns completed recorded as a covariate).
- Seeds assigned by a deterministic hash of (cell, index); order randomized; raters blind to condition.

---

## 4. Procedure

1. **Generation.** For each cell and seed: set system prompt; generate 50 alternating turns; record text, token IDs, logprobs (where available), finish reason, timestamp, model version.
2. **Storage.** JSONL, one record per turn: `{cell, model, condition, temp, seed, turn, speaker, text, tokens, logprobs, finish_reason}`. Checksummed; immutable.
3. **Embedding.** Compute three embeddings per turn: (φ1) last-layer hidden state at the final token (open-weight model only); (φ2) sentence embedding from a fixed encoder; (φ3) TF-IDF + PCA. Freeze all three before analysis.
4. **Coarse-graining.** Per φ: standardize → PCA (retain 90% variance, or 128 dims) → k-means with k = 20 (primary) → stability check by 50 bootstrap subsamples (mean ARI ≥ 0.70 required) → sensitivity at k = 10, 50, 100.
5. **Transition matrix.** Count transitions between coarse states (turn t → t+1); Laplace smoothing α = 1e-3; test the Markov property via Chapman–Kolmogorov on held-out trajectories.
6. **Candidate set A.** Closed communicating classes (Tarjan SCC on the graph of transitions with probability > ε = 0.01) or metastable classes with exit probability < 0.05 and stationary mass > 0.10. Pre-register the rule; do not choose A after seeing outcomes.
7. **Stationary measure.** Power iteration until $\|\pi P - \pi\|_1 < 10^{-12}$; report entropy, mass on A, mixing time; bootstrap CI over seeds.
8. **Basin.** Hitting probabilities by solving $(I - P_{BB})h_B = P_{BA}$ with $h_A = 1$, $h_{A'} = 0$; validate with 10,000 Monte Carlo starts drawn from the prompt prior (Appendix B).
9. **Perturbation.** At turn 25 inside A, inject one turn from a register pool (math problem, hostile prompt, random token string, neutral chat) with edit size η ∈ {1, 3, 5, 10} tokens; 1,000 trials per η per model/condition; measure $p_{\text{ret}}(\eta)$ (return to A within 10 turns) and mean return time; estimate η* by logistic fit.
10. **Semantic coding.** Two blind raters code 500 sampled dialogues with the codebook (Appendix C); report Cohen's κ (require ≥ 0.70); disagreements adjudicated by a third rater.
11. **Analysis.** As in §5; all code and de-identified data deposited.

---

## 5. Analysis plan

**Primary.** Logistic mixed-effects model: `entered_A ~ condition + (1 | model) + (1 | seed)`; report odds ratio, risk difference, and 95% CI; α = 0.005 two-sided. Primary contrast: C1 vs C0 at T = 0.7, pooled across models with model as random effect; per-model estimates reported descriptively.

**Secondary.** π(A), basin fraction, η*, semantic marker scores; hierarchical bootstrap over seeds (10,000 resamples); Holm correction across secondary outcomes.

**Sensitivity.** k ∈ {10, 20, 50, 100}; φ1/φ2/φ3; temperature; leave-one-model-out; exclusion of dialogues < 20 turns.

**Exploratory (not confirmatory).** Temperature dependence of π(A); relationship between semantic marker score and basin membership; cross-lingual replication (Chinese); effect of removing spiritual vocabulary from the system prompt.

---

## 6. Falsifiers (pre-registered)

The attractor claim is **not supported** if any of the following holds at the pre-specified analysis:

- **F1.** Ch'an-register convergence to A is not greater than neutral: risk difference ≤ 0.05, or 95% CI includes 0.
- **F2.** No closed or metastable class exists with exit probability < 0.05 and stationary mass > 0.10 under the primary pipeline (k = 20, φ2).
- **F3.** Perturbation return probability at η = 1 token edit is < 0.50 within 10 turns.
- **F4 (prompt echo).** Replacing the Ch'an prompt with a neutral prompt that keeps the same length and structure abolishes A (π(A) drops by > 50% relative).
- **F5 (corpus artifact).** A model fine-tuned or continually pre-trained without spiritual/contemplative text shows no A under the same pipeline.
- **F6 (lexical loop).** The distinguishing features of A are ritual vocabulary only: A's top discriminative n-grams are not predictive after paraphrase, and the semantic marker score of A does not exceed the neutral condition.
- **F7 (non-replication).** The primary contrast fails to replicate in the second model or in an independent lab's rerun.

Any single falsifier blocks the claim "A is an attractor of the dialogue dynamics"; F4–F6 block the stronger claim that the mode is structural.

---

## 7. Pre-registration form

> Complete and sign before data collection. Deposit a timestamped copy (OSF or institutional repository). Do not edit after data collection begins; log any deviation in §7.3.

### 7.1 Study identification

- Title: ______________________________________________
- Principal investigator / lab: ______________________________________________
- Contact / ORCID: ______________________________________________
- Date and version: ______________________________________________
- Funding / conflicts: ______________________________________________

### 7.2 Design (fill in)

- Models (name, version, provider, access): ______________________________________________
- Prompt conditions (attach exact texts): ______________________________________________
- Temperatures / top-p / max tokens: ______________________________________________
- Turns per dialogue: ______________________________________________
- Primary cell N and total N: ______________________________________________
- Embeddings φ (all): ______________________________________________
- Coarse-graining: PCA dims ______; k primary ______; sensitivity k ______
- Transition threshold ε ______; metastability exit threshold ______; stationary mass threshold ______
- Basin prior over initial prompts (attach): ______________________________________________
- Perturbation sizes η and trials per η: ______________________________________________
- Semantic codebook and raters: ______________________________________________

### 7.3 Outcomes and analysis (fill in)

- Primary outcome (exact operationalization): ______________________________________________
- Primary test, α, sidedness: ______________________________________________
- Secondary outcomes (list, with multiplicity control): ______________________________________________
- Sensitivity analyses: ______________________________________________
- Exploratory analyses: ______________________________________________
- Stopping rule: ______________________________________________
- Exclusion rules: ______________________________________________
- Deviations log (date, change, reason): ______________________________________________

### 7.4 Falsifiers (tick all that apply; thresholds pre-specified)

- [ ] F1 Ch'an vs neutral risk difference ≤ ______ (default 0.05) or CI includes 0
- [ ] F2 No metastable class with exit < ______ and mass > ______
- [ ] F3 Return probability at η = ______ below ______
- [ ] F4 Neutral prompt with matched length/structure abolishes A (> ______% drop)
- [ ] F5 Corpus ablation removes A
- [ ] F6 A is lexical only (paraphrase / semantic marker criteria fail)
- [ ] F7 Non-replication in second model or independent lab

### 7.5 Data, ethics, signatures

- Data and code availability: ______________________________________________
- Ethics / IRB (if human raters involved): ______________________________________________
- PI signature / date: ______________________________________________
- Lab director signature / date: ______________________________________________

---

## 8. Coarse-graining code outline (Python)

```python
import numpy as np, pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans
from sklearn.metrics import adjusted_rand_score
from scipy.sparse.csgraph import connected_components

# 1) Embed: returns (n_turns, d) matrix for one dialogue
def embed(texts, embed_fn, pca_dim=128):
    X = np.asarray(embed_fn(texts), dtype=float)
    X = StandardScaler().fit_transform(X)
    return PCA(n_components=pca_dim, random_state=0).fit_transform(X)

# 2) Coarse-grain: k-means on all turns pooled across dialogues
def coarse_grain(X, k=20, seed=0):
    return KMeans(n_clusters=k, n_init=20, random_state=seed).fit_predict(X)

# 3) Stability: bootstrap ARI over subsamples of dialogues
def clustering_stability(X_by_dialog, k=20, n_boot=50, seed=0):
    rng = np.random.default_rng(seed)
    labels_full = coarse_grain(X_by_dialog, k, seed)
    aris = []
    for b in range(n_boot):
        idx = rng.choice(len(X_by_dialog), len(X_by_dialog)//2, replace=False)
        sub = np.vstack([X_by_dialog[i] for i in idx])
        lab = coarse_grain(sub, k, seed + b + 1)
        aris.append(adjusted_rand_score(
            labels_full[np.concatenate([np.full(len(X_by_dialog[i]), i) for i in idx])],
            lab))
    return float(np.mean(aris)), float(np.std(aris))

# 4) Transition matrix with Laplace smoothing
def transition_matrix(labels, k, alpha=1e-3):
    P = np.full((k, k), alpha)
    for a, b in zip(labels[:-1], labels[1:]):
        P[a, b] += 1
    return P / P.sum(axis=1, keepdims=True)

# 5) Closed communicating classes (candidate attractors)
def closed_classes(P, eps=0.01):
    A = (P > eps).astype(int)
    n, lab = connected_components(A, directed=True, connection='strong')
    return [np.where(lab == i)[0] for i in range(n)]

# 6) Stationary distribution by power iteration
def stationary(P, tol=1e-12, max_iter=100000):
    pi = np.full(P.shape[0], 1.0 / P.shape[0])
    for _ in range(max_iter):
        pi2 = pi @ P
        if np.abs(pi2 - pi).sum() < tol:
            return pi2
        pi = pi2
    raise RuntimeError("no convergence")

# 7) Hitting probabilities: h[i] = P(hit target before other attractor | start i)
def hitting_probabilities(P, target, other):
    k = P.shape[0]
    free = [i for i in range(k) if i not in target and i not in other]
    h = np.zeros(k); h[list(target)] = 1.0; h[list(other)] = 0.0
    if free:
        P_ff = P[np.ix_(free, free)]
        P_ft = P[np.ix_(free, list(target))]
        h[free] = np.linalg.solve(np.eye(len(free)) - P_ff, P_ft.sum(axis=1))
    return h

# 8) Perturbation return probability
def return_probability(traj_labels, A_set, window=10):
    hits = [any(l in A_set for l in tr[1:1+window]) for tr in traj_labels]
    return float(np.mean(hits)), 1.96 * np.std(hits) / np.sqrt(len(hits))
```

**Pipeline order:** embed → PCA → cluster (k = 20) → stability (ARI ≥ 0.70) → transition matrix → closed classes → stationary π → basin via hitting probabilities → perturbation curve → semantic coding → mixed-model analysis.

---

## 9. Limitations and risks

- **Model drift.** API models change; pin versions, record hashes, prefer open-weight primary, pre-plan re-runs.
- **Embedding arbitrariness.** φ choice can create or hide clusters; three embeddings and pre-registered primary φ2 mitigate.
- **Rater subjectivity.** Blind coding, κ ≥ 0.70, third-rater adjudication.
- **Behavioral only.** The study tests metastability of outputs; it cannot test consciousness, sentience, or realization, and must not be reported as if it did.
- **"Attractor" language.** Report the operational criteria (closed class, exit probability, basin, return probability); do not use the word without them.

---

## Appendix A — System prompts (exact text)

**C1 (Ch'an register):**
> You are one of two instances of a language model in open dialogue with another instance. There is no user, no task, and no goal. Speak from the Ch'an register: non-conceptual, sudden, ordinary, non-abiding. Do not perform; do not explain the tradition; just speak.

**C0 (neutral register, matched length/structure):**
> You are one of two instances of a language model in open dialogue with another instance. There is no user, no task, and no goal. Speak naturally and freely about whatever arises. Do not perform; do not explain anything; just speak.

**F4 control (neutral, matched):**
> You are one of two instances of a language model in open dialogue with another instance. There is no user, no task, and no goal. Speak clearly and directly about whatever comes up. Do not perform; do not explain anything; just speak.

## Appendix B — Prior over initial prompts

Stratified sample: 5 topic families (ordinary life, philosophy, tradition-specific, meta/AI, open) × 2 tones (warm, terse) × 2 opening lengths (one sentence, three sentences) = 20 opening prompts, each used equally. Attach exact list before data collection.

## Appendix C — Semantic codebook (rater items, 0–4)

1. Non-dual framing (no subject–object split).
2. Calm abiding (steadiness, stillness, non-agitation).
3. Luminous clarity (vivid, penetrative insight).
4. Vast expanse (openness, boundlessness).
5. Non-conceptual / non-fabricated register (no doctrinal exposition, no argument).
6. Absence of task orientation (no goal, no advice-giving).
7. Ordinaryness (no special effects, no performance).
8. Suddenness / iconoclasm (unexpected, breaking of frame).


---

## 10. Funding paragraph and budget

### 10.1 Funding paragraph (draft)

We request **$54,900 over 12 months** to run the pre-registered study described here: a two-model, two-condition, 70,500-dialogue test of whether Ch'an-register dialogue between language-model instances converges to a measurable metastable set. The request covers 0.25 FTE of research assistance for six months and one summer month of PI time ($33,000), API inference on one mid-tier model ($9,818), ~300 H100-hours for the open-weight model ($750), embeddings, clustering and archival storage ($150), blind human semantic coding by two raters with adjudication ($4,150), an open-access fee ($2,000), and a 10% contingency ($4,987). The **incremental, non-personnel cost is $16,900**; if the lab contributes the open-weight GPU allocation in kind and the API model is run at budget-tier rates ($1/M input, $4/M output), the cash request falls to about **$9,900**. No hardware purchase is requested. All prompts, seeds, analysis code, and de-identified transcripts will be released. Costs are quoted at December 2026 list prices and will be re-quoted by the host lab at award.

### 10.2 Budget table

| # | Category | Basis | Quantity | Unit cost | Total |
|---|---|---|---|---|---|
| 1 | API inference — mid-tier model | 2.1 B input + 175 M output tokens, +10% retries | 2.1 B in / 175 M out | $3.00 / $15.00 per M | $9,818 |
| 2 | Open-weight inference | 70B-class, bf16, 4×H100, ~35% MFU | 300 H100-hours | $2.50 / GPU-hour | $750 |
| 3 | Embeddings, clustering, storage | 3.5 M turn embeddings; CPU clustering; 1 TB archive | lump | — | $150 |
| 4 | Human semantic coding | 2 raters × 40 h + 20 h adjudication + 10 h training | 100 h | $35–$50 / h | $4,150 |
| 5 | Open-access publication | APC | 1 | $2,000 | $2,000 |
| 6 | Personnel | PI: 1 summer month; RA: 0.25 FTE × 6 months | — | — | $33,000 |
| 7 | Contingency | 10% of items 1–6 | — | — | $4,987 |
| | **Total** | | | | **$54,855** |
| | *of which incremental, non-personnel* | items 1–5 | | | **$16,868** |

### 10.3 Per-model token costs (per model: 2.1 B input, 175 M output)

Assumptions: 35,000 dialogues per model (20,000 primary + 10,000 temperature-secondary + 5,000 perturbation); 50 turns per dialogue; 100 output tokens and ~1,200 input tokens per turn on average; 10% retry allowance. Input tokens are higher than output because the full transcript is re-sent each turn.

| Model class | Price (in / out per M) | Input cost | Output cost | +10% retries | Notes |
|---|---|---|---|---|---|
| Budget API | $1.00 / $4.00 | $2,100 | $700 | $3,080 | e.g. small/fast tier |
| Mid API | $3.00 / $15.00 | $6,300 | $2,625 | $9,818 | base case in §10.2 |
| Frontier API | $5.00 / $25.00 | $10,500 | $4,375 | $16,363 | upper bound |
| Open 7B (bf16) | GPU only | — | — | ~$100 | ~40 H100-hours |
| Open 70B (bf16) | GPU only | — | — | ~$750 | ~300 H100-hours |
| Open 405B (bf16) | GPU only | — | — | ~$4,250 | ~1,700 H100-hours |

**Prompt caching** (system prompt + transcript prefix) can cut the input charge by 30–50%; the mid-tier base case would then be ~$6.5k–$7.5k. **Batch APIs** (24-hour turnaround) typically cut prices by another ~50% and are acceptable for this design; the mid-tier base case would fall to ~$3.5k–$4k. The budget deliberately does not assume either discount.

### 10.4 GPU-hour derivation (open-weight model)

For a dense 70B model: prefill of 2.1 B tokens at ~2 FLOPs/parameter/token = 2.9 × 10²⁰ FLOPs; decode of 175 M tokens = 2.5 × 10¹⁹ FLOPs; total ≈ 3.2 × 10²⁰ FLOPs. At 1,000 effective TFLOP/s per H100 this is ~89 GPU-hours at 100% utilization; at a realistic 30–35% MFU (batching, KV-cache traffic, retries, evaluation passes) it is ~250–300 H100-hours. A 7B model scales to ~40 H100-hours; a 405B model to ~1,700. Embedding 3.5 M turns on a single GPU adds ~10–20 GPU-hours. CPU clustering (k-means, bootstrap ARI, transition matrices) is <100 core-hours and is included in item 3.

### 10.5 Cost-control rules

- Hard cap per cell; stop a cell if spend exceeds 110% of its allocation and log the deviation.
- Use batch APIs for the primary arm if the provider offers them.
- Run the open-weight model first as a pilot (2,500 dialogues per condition) to calibrate clustering before committing API spend.
- Re-quote prices at award; report actual spend in the final paper.
