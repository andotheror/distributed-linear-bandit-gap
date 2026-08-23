# Pooled Exploration Closes the Distributed Linear-Bandit Gap

## Abstract

Distributed adversarial linear bandits have two sources of difficulty. A network needs time to mix information, while bandit feedback needs enough collective exploration to identify a $d$-dimensional loss. The best known finite-action guarantee multiplies both costs by $d$. Its lower bound only multiplies the bandit cost by $d$, leaving a factor $\sqrt d$ gap in the communication term. We close this gap. The key is that exploration should stabilize the {pooled} block estimate, not every local estimate separately. An exponential-potential argument with conditional Bernstein control allows a spanner exploration rate of order $\eta d/N$ across $N$ agents. The previous pointwise analysis requires order $\eta Bd$, where $B$ is the communication block length. A separate leverage lemma shows that the tiny uniform floor already present in the algorithm keeps every communicated spanner coordinate polynomially bounded, so reducing exploration does not weaken gossip. For $K$ actions spanning dimension $r\le d$, spectral gap $\rho$, and horizon $T$, our algorithm communicates $O(r)$ scalars per agent and round and has per-agent regret 

$$
 \widetilde O\\!\left( \sqrt{\bigl(\rho^{-1/2}+r/N\bigr)T\log K} \right). 
$$

 This matches the known lower bound up to logarithmic factors and resolves the finite-action linear-bandit gap. The proof also gives a general mini-batch EXP2 theorem showing that independent agents pool both variance and the exploration needed for exponential stability.

## Main results

**Theorem.** Consider $m$ meta-rounds, each containing $b$ independent samples at each of $N$ agents. Let entropy FTRL update $q_j$ with the pooled estimates $Z_j$. Suppose the conditions of the relevant lemma hold at every meta-round. Then for every action $k$, 

$$
 \mathbb{E}\sum_{j=1}^m\langle q_j-e_k,Z_j\rangle \le\frac{\log K}{\eta} +3\eta m\left(b^2+C_0br/N\right). 
$$

**Corollary.** Let $w\in\Delta_N$ and replace (eq. in paper) by $Z_k=\sum_iw_i\sum_{t=1}^bX_{i,t,k}$. If 

$$
 \beta\ge32\eta s\\|w\\|_\infty, 
$$

 then the conclusion of the referenced theorem holds with its variance term $C_0br/N$ replaced by $C_0br\\|w\\|_2^2$.

**Theorem.** Assume $T\ge3$, $K\ge2$, and use a block length satisfying (7). The algorithm of the relevant section, with parameters (eq. in paper), communicates at most $3r$ real numbers per agent and round and satisfies 

$$
\begin{aligned}
 \mathrm{Reg}_T \le C\left[ \sqrt{\log K\\,(TB+rT/N)}\right.\\\\ \left. +(B+r/N)\log K+1 \right] 
\end{aligned}
$$

 for a numerical constant $C$.

**Corollary.** Under the conditions of the referenced theorem, 

$$
 \mathrm{Reg}_T =\widetilde O\\!\left( \sqrt{(\rho^{-1/2}+r/N)T\log K} \right), 
$$

 up to lower-order terms, with $O(r)$ communication per agent and round. Together with the lower bound of prior work, this is minimax optimal up to logarithmic factors.

## Keywords

distributed linear bandits, adversarial bandits, exploration, communication cost, regret, spanner exploration

## Files

- `main_old_2026-07-30.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-07-30.pdf.ots`.
- `main.pdf`, the current version.
- `supplement_old_2026-07-30.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_old_2026-07-30.pdf.ots`.
- `supplement.pdf`, the current version.
- source: `aistats2027.sty`, `main.tex`, `references.bib`, `supplement.tex`.
- also: `main.bbl`, `supplement.bbl`.
