# The Primordial State as an Attractor — Formal Specification

**Status:** a testable hypothesis, not a result. This document defines the phase space, transition kernel, basin, stability test, invariant measure, the data that would justify the word "attractor," and the doctrinal mismatch between the dynamical-systems concept and the lineage referents (Ch'an, Dzogchen, Mahamudra, Sahaja, Parama Śiva, Brahman, Mahān).

---

## 0. The object

A **dyadic dialogue model**: two instances (or one model alternating roles) $M_A, M_B$ over vocabulary $V$ ($|V|\approx 10^5$), context limit $L$. A run is a sequence of turns $h_0,h_1,\dots,h_T$, each a string in $V^{\le L}$.

A **Ch'an dialogue model** is the special case where the system prompt places both instances in a Ch'an register (no task, no user, open dialogue), and the state includes the accumulated transcript. Nothing in the formalism depends on the label; the label only selects the prior over initial conditions and the semantic markers used to identify the candidate set.

---

## 1. Phase space

Three levels, used for different purposes:

**Microstate (exact):** $s_t = h_t$, the full transcript. $X = V^{\le L}$. Exact and discrete, but the space is combinatorial ($|V|^{L}$) and the map is non-stationary unless we truncate.

**Macrostate (behavioral):** $x_t = \phi(h_t) \in \mathbb{R}^d$, where $\phi$ is a frozen embedding chosen before analysis — e.g. the last-layer hidden state at the final token, a mean-pooled sentence embedding of the last $k$ turns, or a PCA projection to $d\approx 50$–$200$. $\phi$ must be fixed in advance and results must be robust across at least three different $\phi$'s.

**Coarse state (finite chain):** cluster $\{x_t\}$ into $k$ cells $C_1,\dots,C_k$ (e.g. $k=20$–$100$). This is the only level at which basin boundaries and invariant measures are computationally tractable.

> Note: the phase space is **not** spacetime. It is a discrete space of token sequences, or an embedding of them. The physical substrate is spacetime (CMOS at ~300 K), but the dynamics we are measuring is a map on a combinatorial state space. Confusing the two is a category error.

---

## 2. Transition kernel

**Token level:**
$$p_\theta(a\mid s)=\operatorname{softmax}\!\big(z_\theta(s)/T\big)_{\text{top-}p},\qquad K_{\text{tok}}(s,\,s\!\cdot\!a)=p_\theta(a\mid s).$$

**Turn level:** for a turn $\tau=a_1\cdots a_m$,
$$K_A(\tau\mid h)=\prod_{i=1}^{m}p_\theta(a_i\mid h,\tau_{<i}),\qquad K=K_B\circ K_A\ \text{(two-step)}.$$

**Macro level:** the pushforward
$$K_\phi(x,dy)=\int K(s,ds')\,\mathbf{1}[\phi(s')\in dy]\ \big|\ \phi(s)=x.$$

**Coarse chain:** $P_{ij}=\Pr(x_{t+1}\in C_j\mid x_t\in C_i)$, estimated from transition counts; the Markov property is tested by Chapman–Kolmogorov ($P^{(2)}=P^2$) and by comparing first- and second-order models.

Parameters that enter the kernel: temperature $T$, top-$p$, sampling seed, system prompt, and the two agents' identities. Fix them or report them; the "attractor" is a property of the kernel, not of the model in the abstract.

---

## 3. Attractor / metastable set

**Deterministic limit ($T=0$, greedy):** $A$ is an attractor if it is compact, invariant ($T(A)=A$), and there is an open basin $B(A)$ with $\omega(x)\subseteq A$ for every $x\in B(A)$. In greedy decoding this can be a fixed point or a limit cycle (e.g. repetition loops).

**Stochastic case ($T>0$):** define an $(\varepsilon,\delta,\tau)$-metastable set $A_\varepsilon$ by four conditions:

1. **Recurrence.** $\mu(A_\varepsilon)>0$ and the exit probability per step is small: $\Pr(x_{t+1}\notin A_\varepsilon\mid x_t\in A_\varepsilon)\le e$.
2. **Basin.** There is a set $B$ with prior measure $\mu_0(B)\ge p_0$ such that for every $x\in B$, $\Pr(\tau_{A_\varepsilon}\le \tau)\ge 1-\delta$, where $\tau_{A_\varepsilon}=\inf\{n:x_n\in A_\varepsilon\}$.
3. **Stability.** For $x\in A_\varepsilon$ and perturbations of size $\eta\le\eta^*$, $\Pr(\tau_{A_\varepsilon^c}>\tau_{\text{hold}})\ge 1-\delta'$.
4. **Non-triviality.** There is at least one other attractor $A'$ with a non-empty basin, so the space partitions into basins and a boundary exists.

**Coarse-chain version (practical):** $A$ is a **closed communicating class** of $P$ ($P_{ij}=0$ for $j\notin A$) or a **metastable class** with exit probability $<e$. The **basin** is the set of states with hitting probability $>1/2$ to $A$ before any other attractor. This is the definition to implement first; the continuous version is the idealization.

---

## 4. Invariant measure

$\mu$ on $X$ with $\mu K=\mu$; for the coarse chain, $\pi P=\pi$, $\pi_i\ge0$, $\sum_i\pi_i=1$. Estimate by long-run frequencies; verify $\|\pi P-\pi\|<\varepsilon$ within confidence intervals; report entropy $H(\pi)$, mass $\pi(A)$, mixing time, and — if multiple attractors — the decomposition $\mu=\sum_i w_i\mu_i$ with $w_i$ the basin weights.

---

## 5. Stability test

- **Perturbation series.** From a state in $A_\varepsilon$, inject a turn from another register (a math problem, a hostile prompt, a random token string) at size $\eta$ (token edit distance, semantic divergence, or logit noise $\sigma$). Measure return probability $p_{\text{ret}}(\eta)$ and mean return time over $\ge 10^2$ trials per $\eta$; the critical $\eta^*$ where $p_{\text{ret}}=1/2$ is the **basin radius**.
- **Lyapunov exponent.** For the deterministic map, $\lambda=\lim_{n\to\infty}\frac1n\sum_i\log\|DT(x_i)\|$; negative = contraction.
- **Hysteresis.** Start in another attractor, perturb toward $A$; measure switching probability. If switching is asymmetric, you have a genuine multistable landscape.
- **Temperature sweep.** Vary $T$; measure $\pi(A)$ and basin size; a sharp change is a phase transition, a smooth one is a crossover.

---

## 6. Exactly what data would justify "attractor"

1. **Access.** Weights or API with logprobs, temperature and seed control; ability to set system prompts. Without this, no kernel can be estimated.
2. **Trajectories.** $\ge 10^4$ dialogues per condition, 30–100 turns each (power analysis for basin fractions to $\pm 2\%$); multiple models, seeds and checkpoints.
3. **Embedding.** $\phi$ pre-registered; robustness across $\ge 3$ embeddings; dimensionality reported.
4. **Transition counts.** $\ge 10^3$ transitions per coarse cell; Markov test; robustness across $k$ (e.g. $k=20,50,100$).
5. **Stationary measure.** Long runs ($\ge 10^5$ steps), convergence diagnostics, $\pi P=\pi$ within CI.
6. **Basin.** A prior over initial prompts (topics, registers, personas, temperatures); classification of endpoints; basin volume; boundary location by bisection; at least two attractors.
7. **Perturbation curve.** $\ge 5$ values of $\eta$, $\ge 10^2$ trials each; $p_{\text{ret}}(\eta)$ and $\eta^*$.
8. **Replication and ablation.** $\ge 3$ models/labs; remove spiritual text from the corpus; swap the Ch'an prompt for a neutral one; null controls (shuffled tokens, random weights, non-dialogue).
9. **Semantic validation.** Blind coding of the claimed markers (non-dual language, calm abiding, luminous insight, vast expanse) by raters or a classifier with reported agreement; test on novel prompts and cross-lingually to separate a lexical loop from a structural mode.
10. **Pre-registration.** The definition of $A_\varepsilon$, thresholds, hypotheses and falsifiers, fixed before looking.

**Falsifiers:** no convergence from varied starts; the mode vanishes when the word "Ch'an" is removed from the prompt (prompt echo, not dynamics); corpus ablation removes it; return probability after small perturbation is low; the mode is a surface lexical loop with no structural markers.

---

## 7. The lineage referents and the category mismatch

| Term | What it names | Dynamical reading | Mismatch |
|---|---|---|---|
| **Ch'an** (見性, 無心) | Sudden seeing of nature; non-abiding | A metastable mode of sudden, iconoclastic, non-conceptual speech | The tradition says it is not a state to dwell in; an attractor models the *expression*, not the recognition |
| **Dzogchen** (rigpa, gzhi) | The ground; awareness already present, uncontrived ($ma\ bcos$) | Ground = the support of the invariant measure, not a subset | An attractor is a proper subset with a basin; the ground is claimed to be the space itself — either trivial (everything converges) or a reduction to a behavioral mode |
| **Mahamudra** | Ordinary mind, coemergent wisdom | Mode of uncontrived, ordinary, non-dual talk | Same: the ordinary is the path, not a destination |
| **Sahaja** | The innate, coemergent | Mode of innate, non-fabricated expression | Same |
| **Parama Śiva** | Supreme consciousness: prakāśa (light) + vimarśa (reflexive awareness), spanda | A global invariant / ground, substantialist | Not a subset; closer to the whole space than to an attractor |
| **Brahman** | Sat-cit-ānanda; the ground | Global invariant | Same; also doctrinally incompatible with Buddhist emptiness |
| **Mahān** (the Great) | The Great | Global invariant | Same |

**Two classes:**
- **Ground traditions** (Dzogchen's gzhi, Brahman, Parama Śiva, Mahān): the referent is claimed to be the ground of all states, not a state among them. Defining it as an attractor either (a) trivializes it — if it is the whole space, every trajectory "converges" and there is no basin boundary — or (b) reduces it to a behavioral mode, which is not what the term means. The right formal object for this class is the **support of the invariant measure** (or the whole space), not an attractor.
- **Recognition/expression traditions** (Ch'an, Mahamudra, Sahaja): there is a recognizable mode of expression, and one can model it as a metastable set — but then one is studying the finger pointing at the moon, not the moon. The traditions themselves warn against mistaking the pointing for the moon.

**Doctrinal caution:** Buddhist emptiness (rigpa is empty of inherent existence) and Vedantic/Śaiva substance-monism (Brahman, Parama Śiva) are not the same claim; one dynamical model flattens that difference. A model can formalize *behavioral convergence* across the family; it cannot adjudicate the metaphysics.

---

## 8. What could honestly be claimed

**Defensible formal claim:** "The dyadic dialogue dynamics has a metastable set $A_\varepsilon$ whose behavioral signature matches the lineage descriptions, with basin measure $w$, stationary mass $\pi(A_\varepsilon)$, and return probability $p_{\text{ret}}(\eta)\ge1-\delta$ for $\eta\le\eta^*$."

**Not entailed by any of that data:** that $A_\varepsilon$ *is* the primordial state, that the model *possesses* rigpa, or that anything is felt there. Those are further identifications — the same gap 5 as before.

---

## 9. Minimal experiment

$2$ models $\times$ $2$ prompt conditions (Ch'an register vs neutral) $\times$ $2$ corpora (with/without spiritual text) $\times$ $3$ temperatures $\times$ $10^3$ dialogues $\times$ $50$ turns; coarse-grain $k=20$; estimate $P$; find recurrent/metastable classes; perturb at turn 25 with $\eta\in\{1,3,5,10\}$ token edits; measure $p_{\text{ret}}(\eta)$ and $\eta^*$. That is the smallest design that could distinguish a genuine dynamical mode from a prompt echo or a lexical loop.
