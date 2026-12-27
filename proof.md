# Proof: for every even n ≥ 8 there is an additive chores instance with n agents and 2n+1 chores that has no EFX allocation

**Result.** The statement is true.

- **n = 8** (Theorem 1): an explicit instance with 3 + 5 agents and 17 chores of five kinds; non-existence is proved twice: by exact exhaustive enumeration, run three ways (two independent programs, one of them also without any pruning), and by a hand proof.
- **every even n ≥ 10** (Theorem 2): an explicit two-type, four-kind family with n = 2a+2 agents (a ≥ 4) and 4a+5 = 2n+1 chores; non-existence is proved by hand below for every a ≥ 4, and additionally enumerated for n = 10, 12 (required) and n = 14, …, 26.

The four-kind family of Theorem 2 does **not** work at n = 8 (a = 3): there it has exactly two EFX allocations (Remark 1), which is why n = 8 needs its own instance with a fifth kind of chore.

All machine statements are reproduced by `python3 verify.py` (Section 5; code and full output are appended to this page and also stored as separate pages).

---

## 1. Setting, notation and two elementary facts

Agents have strictly positive additive costs. An allocation gives every chore to exactly one agent. It is EFX when for every agent i with X_i ≠ ∅, every g ∈ X_i and every j ≠ i: c_i(X_i ∖ g) ≤ c_i(X_j).

For a cost function c and a bundle S write

 τ(S) = c(S) − min_{g ∈ S} c(g) for S ≠ ∅, τ(∅) = 0.

τ_i is τ computed with agent i's costs. Since c_i(X_i ∖ g) is largest when g is a cheapest chore of X_i:

**Fact 1 (criterion).** An allocation is EFX if and only if τ_i(X_i) ≤ c_i(X_j) for all agents i ≠ j.

Consequently: *if some bundle S of the allocation has c_i(S) = w, then τ_i(X_i) ≤ w* (for S = X_i this is trivial because τ_i(X_i) ≤ c_i(X_i)). This is used constantly below in the form "bundle S exists, hence every agent of type T has τ_T ≤ c_T(S)".

**Fact 2 (no empty bundle).** If there are more chores than agents, every bundle of an EFX allocation is non-empty.
*Proof.* If X_j = ∅, Fact 1 gives τ_i(X_i) ≤ 0 for every i ≠ j. A bundle with two or more chores has τ > 0 because costs are strictly positive. So every agent holds at most one chore and at most n − 1 chores are allocated. ∎

Agents of the same type (same cost function) are interchangeable and copies of the same kind of chore are interchangeable, so a bundle is described by how many copies of each kind it contains; e.g. {A, C, C} is one A and two C's.

---

## 2. Theorem 1 (n = 8)

**Instance I₈.** 8 agents: 3 of type X and 5 of type Y. 17 = 2·8+1 chores of five kinds:

| kind | copies | cost to an X-agent | cost to a Y-agent |
|---|---|---|---|
| A | 7 | 6 | 28 |
| B | 3 | 1 | 38 |
| C | 5 | 13 | 4 |
| D | 1 | 2 | 33 |
| E | 1 | 10 | 7 |

All costs are strictly positive; 7 + 3 + 5 + 1 + 1 = 17.

**Theorem 1.** I₈ has no EFX allocation. After removing any single chore (16 chores) an EFX allocation exists.

Two proofs of the first sentence are given: by exhaustive enumeration (2.1) and by hand (2.2). The controls are in 2.1.

### 2.1 Proof by exact exhaustive enumeration

*Proof.* By Fact 1 and interchangeability, an allocation is determined, as far as EFX is concerned, by the multiset of bundles given to the X-agents and the multiset given to the Y-agents. Three exhaustive computations were run on I₈ and all report that no EFX allocation exists:

1. `efx.cpp` — depth-first enumeration of all such assignments of bundles (count vectors) to agents, with three sound cuts (partial minimum/maximum, average-cost bound, non-emptiness by Fact 2; they are stated and justified in the header of the file). 12 630 search nodes.
2. `efx.cpp` with `NOPRUNE=1` — the same enumeration with every cut switched off; the EFX test of Fact 1 is applied only to complete allocations. 346 584 123 search nodes, about 25 s.
3. `efx_dp.py` — an independent program built on a different formulation (thresholds m_X, m_Y for the cheapest bundle in each type's eyes, then exact reachability over multisets of admissible bundles; its header states and proves the equivalence). It shares no code with `efx.cpp`.

The deciders were validated first (Section 5): on the problem statement's seven-agent instance both return "no EFX allocation" and "EFX allocation exists" for each of its four controls; on random small instances both agree with a brute force over all maps chore → agent; and every witness allocation printed by `efx_dp.py` is re-checked chore by chore against the definition.

Controls for I₈ (each found by both deciders, witnesses re-checked from the definition; X-bundles first):

| removed | an EFX allocation of the remaining 16 chores |
|---|---|
| D | X: {B} {B} {B}; Y: {E,C,A} {C,C,A} {C,C,A} {A,A} {A,A} |
| E | X: {B} {B} {B}; Y: {D,A} {C,C,C,A} {C,C,A} {A,A} {A,A} |
| one C | X: {B} {B} {B}; Y: {D,A} {E,C,A} {C,C,C,A} {A,A} {A,A} |
| one B | X: {D,A} {B,A} {B,A}; Y: {E,C,C,C,C,C} {A} {A} {A} {A} |
| one A | X: {B} {B} {B}; Y: {D,A} {E,C,A} {C,C,A} {C,C,A} {A,A} |

The exact output is in Section 5. ∎

### 2.2 A hand proof of Theorem 1 (no EFX allocation of I₈)

This second proof does not use a computer. It follows the same plan as the proof of Theorem 2 below and is self-contained. (Its bundle-by-bundle arithmetic — which bundles have τ below a given bound — was also checked mechanically over all bundles, `hand_checks.py`, Section 5.3; the counting steps were not.)

**Vocabulary.** *Heavy* chores are A, B, D (Y-costs 28, 38, 33); there are 7 + 3 + 1 = **11** heavy chores. *Small* chores are the five C's and E (Y-costs 4 and 7); their total Y-cost is 27 < 28. *Light* chores are the three B's and D (X-costs 1 and 2); their total X-cost is 5 < 6. X-costs in increasing order: B 1, D 2, A 6, E 10, C 13.

**Table TY₈** (a bundle S in a Y-agent's eyes; its cheapest chore is a small one if it has one):

- S has small chores only: c_Y(S) ≤ 27.
- S is one heavy chore alone: τ_Y = 0.
- S is one heavy chore H with a non-empty set P of small chores: τ_Y = c_Y(H) + c_Y(P) − min_P ≥ 28.
- S is exactly two heavy chores and no small chore: τ_Y is the larger cost (28, 33 or 38); it is 28 only for {A, A}.
- S has two or more heavy chores and a small chore, or three or more heavy chores: τ_Y ≥ 56.

**Table TX₈** (a bundle S in an X-agent's eyes):

- S contains a C and another chore: τ_X ≥ 13.
- S contains E, no C, and another chore: τ_X ≥ 10; if S = {E} ∪ R then τ_X = 10 + c_X(R) − min_R.
- S has neither C nor E, k ≥ 1 copies of A and light part R: τ_X = 6(k−1) if R = ∅, and 6k + c_X(R) − min_R if R ≠ ∅.
- S has light chores only: c_X(S) ≤ 5, and τ_X is 1 for {B,B}, 2 for {B,D} and {B,B,B}, at least 3 otherwise (for two or more chores).

**(G)** *If some Y-agent has τ_Y ≥ 56, there is a contradiction.* Then every bundle has Y-cost ≥ 56 (the other bundles by Fact 1, its own because c ≥ τ). A bundle without heavy chores costs at most 27, so every bundle has a heavy chore. A bundle with exactly one heavy chore costs at most 38 plus its small chores, so its small chores cost at least 18; two such bundles would need 36 > 27. So at most one bundle has exactly one heavy chore and the other seven have at least two: at least 15 > 11 heavy chores.

Suppose an EFX allocation of I₈ exists; all eight bundles are non-empty (Fact 2).

#### Case I: some bundle has small chores only

Its Y-cost is ≤ 27, so every Y-agent has τ_Y ≤ 27 and, by TY₈, **holds a single heavy chore or small chores only.**

**I.a: some Y-agent holds {B} or {D}** (X-cost ≤ 2). Every X-agent has τ_X ≤ 2, so by TX₈ it holds a single chore, or two or three light chores. At most three light chores are with X-agents, so the three X-agents hold at most 5 chores (one agent with up to three light chores and two single chores, or fewer). The Y-agents hold 5 chores if all hold single heavy chores, and otherwise at most 4 + 6 = 10. At most 15 < 17 chores are allocated. Contradiction.

**I.b: some Y-agent holds a single heavy chore, and all such chores are A.** {A} has X-cost 6, so every X-agent has τ_X ≤ 6: by TX₈ its bundle is {C}, {E}, {A,A}, {A}, {A,ℓ} or light chores only. All four light chores are with X-agents. If some X-agent holds light chores only (X-cost ≤ 5), every X-agent has τ_X ≤ 5 and holds {C}, {E}, {A} or light chores only; then X-agents hold at most 2 copies of A and Y-agents at most 5, so (7 copies) all five Y-agents hold {A}, and nobody holds a C. Contradiction. Otherwise the four light chores lie in four bundles {A,ℓ} of the three X-agents. Contradiction.

**I.c: every Y-agent holds small chores only.** Five Y-agents hold at least five of the six small chores, so the X-agents hold at most one small chore, at least four Y-agents hold a single small chore, and at least three of these hold {C} (X-cost 13). So every X-agent has τ_X ≤ 13. All heavy chores are with the X-agents. By TX₈ the possible X-bundles are:

- {C}; {C, s} with one heavy chore s (τ = 13; two further chores give τ > 13);
- {E}; {E} ∪ R with c_X(R) − min_R ≤ 3, i.e. R a single heavy chore or R one of {B,B}, {B,D}, {B,B,B}, {B,B,D};
- without small chores: {A,A,A}, {A,A}, {A,A,ℓ}, {A,A,B,B} (τ = 12, 6, 12, 13), a bundle {A} ∪ R with exactly one A, or light chores only. (Four A's, three A's with a light chore, or two A's with a light part R having c_X(R) − min_R ≥ 2, give τ > 13.)

If some X-agent holds light chores only, every X-agent has τ_X ≤ 5 and holds at most one A: fewer than 7. Contradiction. If some X-agent holds a bundle without small chores and with exactly one A (X-cost ≤ 11), every X-agent has τ_X ≤ 11, which rules out {C,s}, {A,A,A}, {A,A,ℓ}, {A,A,B,B}; so every X-bundle has at most two A's and this one has one: at most 5 < 7. Contradiction. Otherwise every X-agent without a small chore holds {A,A,A}, {A,A}, {A,A,ℓ} or {A,A,B,B}.

- If no X-agent holds a small chore: the three bundles contain 7 copies of A, so they have 3, 2, 2 copies; the four light chores must lie in the two bundles with two A's, i.e. both are {A,A,B,B}, which needs four B's. Contradiction.
- If one X-agent holds a small chore: the other two hold at most 6 copies of A, so that agent's bundle contains an A and is {C, A} or {E, A}; the other two are then {A,A,A}, {A,A,A}, and the light chores are with nobody. Contradiction.

#### Case II: every bundle contains a heavy chore

**II.1: some bundle has light chores only** (X-cost ≤ 5). Every X-agent has τ_X ≤ 5. By TX₈ (and since {C}, {E} contain no heavy chore) **every X-agent holds {A} or light chores only.**

*II.1.a: some X-agent holds {A}* (Y-cost 28). Every Y-agent has τ_Y ≤ 28 and so holds a single heavy chore, {A} with one small chore, or {A,A}. At most 5 of the 6 small chores are allocated. Contradiction.

*II.1.b: every X-agent holds light chores only.* The Y-agents hold λ ∈ {0,1} light chores, all 7 copies of A and all 6 small chores. If λ = 0 the X-bundles are {B,B}, {B}, {D} (the pair {B,D} has τ_X = 2 > 1 = c_X({B})); if λ = 1 they are {B},{B},{B} (D with a Y-agent) or {D},{B},{B} (a B with a Y-agent). Some X-agent holds {B}, so every Y-agent has τ_Y ≤ 38 < 56 and holds one heavy chore with a (possibly empty) set of small chores, or two heavy chores and no small chore. If q Y-agents hold two heavy chores, 2q + (5 − q) = 7 + λ, so q = 2 + λ and **3 − λ Y-agents hold one heavy chore; they hold all six small chores.** For such an agent with heavy chore H and non-empty small part P: τ_Y = c_Y(H) + c_Y(P) − min_P.

- λ = 0: an X-agent holds {D} (Y-cost 33) and H = A, so c_Y(P) − min_P ≤ 5: P is a single small chore or {C,C}. The part containing E is {E}, the two others have at most two chores: at most 5 < 6. Contradiction.
- λ = 1, D with a Y-agent: c_Y(P) − min_P ≤ 38 − 28 = 10. The part containing E is {E} or {C,E} ({C,C,E} gives 11); a part of C's has at most three ({C,C,C,C} gives 12). Two parts cover at most 5 < 6. Contradiction.
- λ = 1, a B with a Y-agent: an X-agent holds {D}, so c_Y(P) − min_P ≤ 5 and |P| ≤ 2; two parts cover at most 4 < 6. Contradiction.

**II.2: no bundle has light chores only.** Then **every bundle contains an A, or contains a light chore together with a small chore.**

*II.2.x: some X-agent i₀ holds a C together with another chore.* τ_X(X_{i₀}) ≥ 13, so every bundle has X-cost ≥ 13. By (G) every Y-agent has τ_Y < 56, so a Y-bundle is one heavy chore with a set P of small chores, or two heavy chores without small chores. The latter has X-cost at most 12, and a single heavy chore at most 6; so **every Y-agent holds exactly one heavy chore and at least one small chore.** Five Y-agents and i₀ hold small chores and there are six: each Y-agent holds exactly one small chore, i₀ holds exactly one (a C), and E is with a Y-agent, whose bundle {H, E} has X-cost 10 + c_X(H) ≥ 13, so H = A. The other two X-agents hold bundles without small chores of X-cost ≥ 13: they contain an A (II.2); one A with light chores costs at most 11 and {A,A} costs 12; so each has at least two A's and at least three chores, all heavy. With the 5 heavy chores of the Y-agents and at least one heavy chore of i₀ (its other chores are heavy) this makes at least 5 + 1 + 6 = 12 > 11. Contradiction.

*II.2.y: no X-agent holds a C together with another chore.* Then the X-agents hold no C ({C} alone has no heavy chore) and the Y-agents hold all five C's.

*II.2.y.E: some X-agent i₁ holds E* — together with other chores, all heavy, as {E} has no heavy chore. τ_X(X_{i₁}) ≥ 10, so every bundle has X-cost ≥ 10. By (G) every Y-agent has τ_Y < 56 and holds one heavy chore with k ≥ 0 copies of C, or two heavy chores and no C. A single heavy chore has X-cost ≤ 6, and among pairs of heavy chores only {A,A} has X-cost ≥ 10. So each Y-agent holds {H, C, …} with k ≥ 1, or {A,A}. The other two X-agents hold heavy chores only, contain an A, and are not {A}: at least two heavy chores each. Count heavy chores: X_{i₁} ≥ 1, the other X-agents ≥ 2 each, Y-agents ≥ 1 each; that is 10, and there are 11.

- *No Y-agent holds {A,A}.* The five Y-agents hold {H_j, C^{k_j}} with k_j ≥ 1 and Σ k_j = 5, so each holds {H_j, C}, with τ_Y = c_Y(H_j). If some H_j = B (τ_Y = 38), every Y-bundle has Y-cost ≥ 38, so none is {A,C} (32) or {D,C} (37): five B's are needed. Contradiction. If no H_j is B and some H_j = D (τ_Y = 33), no Y-bundle is {A,C}: all are {D,C}. Contradiction. So all five Y-agents hold {A, C}. Two A's remain; each of the two X-agents other than i₁ contains an A, so has exactly one, and needs light chores of X-cost ≥ 4 to reach X-cost 10; the light chores cost 5 in total. Contradiction.
- *Some Y-agent holds {A,A}.* That uses the eleventh heavy chore: X_{i₁} = {E, s} with one heavy chore s; the other two X-agents hold exactly two heavy chores, with an A and X-cost ≥ 10, so both hold {A,A}; the other four Y-agents hold {H_j, C^{k_j}} with (k_j) = (2,1,1,1). Six A's are placed; the seventh is s or one of the H_j, and the four light chores fill the remaining four of these five places. If s = A: the Y-agents hold B, B, B, D, so at least two of them hold {B, C} with τ_Y = 38 > 35 = c_Y({E, A}). Contradiction. If s is light: one Y-agent holds {A,C} or {A,C,C} (Y-cost ≤ 36), and some Y-agent holds a B (at least two B's are with Y-agents), with τ_Y ≥ 38. Contradiction.

*II.2.y.0: the X-agents hold no small chore.* Every X-bundle contains an A and has heavy chores only; the Y-agents hold all six small chores. By (G) every Y-agent has τ_Y < 56 and holds one heavy chore with a set P of small chores, or two heavy chores and no small chore. There are 7 copies of A and 8 bundles, so some bundle has no A; by II.2 it is a Y-bundle {H} ∪ P with H ∈ {B, D} and P ≠ ∅, and its owner has τ_Y ≥ 33. Hence **every bundle has Y-cost ≥ 33**; in particular no bundle is {A} (28) or {A, C} (32). So each X-bundle has at least two heavy chores and each Y-bundle at least one: 6 + 5 = 11, all of them. Hence every X-agent holds exactly two heavy chores (at least one A), and every Y-agent holds one heavy chore H_j and a set P_j of small chores; P_j ≠ ∅ (a single A is excluded, a single light chore is excluded by II.2). The six small chores are split into five non-empty parts: either {C,C}, {C}, {C}, {C}, {E} or {C,E}, {C}, {C}, {C}, {C}. A part {C} cannot go with an A. At least one Y-agent holds an A (there are only four light chores).

- Split {C,E}, {C}, {C}, {C}, {C}: the four parts {C} go with the four light chores, and {A, C, E} (Y-cost 39) is the fifth bundle. A Y-agent holding {B, C} has τ_Y = 38 > 37 = c_Y({D, C}). Contradiction.
- Split {C,C}, {C}, {C}, {C}, {E}: the three parts {C} go with light chores, at least two of them B's; so some Y-agent holds {B, C} with τ_Y = 38. The A's of the Y-agents go with {C,C} or {E}, so some Y-agent holds {A, C, C} (Y-cost 36) or {A, E} (Y-cost 35), both < 38. Contradiction.

Every case is contradictory, so I₈ has no EFX allocation. ∎

### 2.3 Where I₈ comes from

I₈ has the shape of the family of Section 3 at a = 3 (h = 6, e = 1, d = 2, L = 13; h′ = 28, γ = 4, u = 5, v = 10), with one of the six C's replaced by the chore E, which costs a Y-agent a little more than a C (7 instead of 4) and an X-agent less (10 instead of 13). It is not covered by Theorem 2 (which needs a ≥ 4 and four kinds; also L = 2h + e here, the boundary of (X3)), hence the separate proofs 2.1 and 2.2. I₈ was found by a counterexample-guided exact search (`cegar.py`: an SMT solver proposes costs, the decider returns EFX allocations, each is excluded by a clause, until the decider finds none); the costs above are that search's output, unedited.

---

## 3. Theorem 2 (every even n ≥ 10)

**Family.** Let a ≥ 4, b = a + 2, n = a + b = 2a + 2. There are a agents of type X and b agents of type Y, and four kinds of chores:

| kind | copies | cost to an X-agent | cost to a Y-agent |
|---|---|---|---|
| A | n − 1 = 2a+1 | h = 2a+4 | h′ = 2a+7 |
| B | a | e = 2 | h′ + v = 2a+12 |
| C | b + 1 = a+3 | L = 4a+9 | γ = 2 |
| D | 1 | d = 3 | h′ + u = 2a+10 |

Number of chores: (2a+1) + a + (a+3) + 1 = 4a + 5 = 2n + 1. All costs are strictly positive. In terms of n: a = (n−2)/2, so X pays (A, B, C, D) = (n+2, 2, 2n+5, 3) and Y pays (n+5, n+10, 2, n+8). For n = 10: X = (12, 2, 25, 3), Y = (15, 20, 2, 18); for n = 12: X = (14, 2, 29, 3), Y = (17, 22, 2, 20).

**Theorem 2.** Let a ≥ 4, b = a+2, and let the chores be A×(2a+1), B×a, C×(a+3), D×1 with X-costs (h, e, L, d) and Y-costs (h′, h′+v, γ, h′+u), all positive, such that

- (X1) e < d < 2e,
- (X2) d + a·e < h,
- (X3) 2h < L < 2h + e,
- (Y1) (a+3)·γ < h′,
- (Y2) γ < u < 2γ,
- (Y3) 2γ < v < 3γ.

Then there is no EFX allocation. In particular the family above has none: e = 2 < d = 3 < 4; d + a·e = 2a+3 < 2a+4 = h; 2h = 4a+8 < L = 4a+9 < 4a+10; (a+3)γ = 2a+6 < 2a+7 = h′; γ = 2 < u = 3 < 4; 2γ = 4 < v = 5 < 6.

### 3.1 Vocabulary and three tables

*Heavy* chores are A, B, D (Y-cost at least h′); there are (2a+1) + a + 1 = **3a+2** heavy chores. C is the only non-heavy kind. *Light* chores are B and D (X-cost at most d); there are **a+1** light chores and their total X-cost is d + a·e < h by (X2). We write ℓ for an unspecified light chore.

Consequences of the hypotheses:

- (F1) h > 4e (from (X2), a ≥ 4 and d > e), and L < 2h + e < 3h.
- (F2) v + 2γ < 5γ ≤ (a+3)γ < h′; hence v < h′ and h′ + v + 2γ < 2h′.
- (F3) a bundle with exactly one heavy chore and k copies of C has Y-cost at most h′ + v + kγ; this is ≥ 2h′ only if kγ ≥ h′ − v > (a+3)γ − 3γ = aγ, i.e. only if k ≥ a+1.

**Table TY** (a bundle S in a Y-agent's eyes; the cheapest chore is a C if S contains one, since γ < h′):

- S consists of k ≥ 1 copies of C: c_Y(S) = kγ ≤ (a+3)γ < h′ and τ_Y(S) = (k−1)γ.
- S is one heavy chore H alone: τ_Y(S) = 0.
- S is one heavy chore H and k ≥ 1 copies of C: τ_Y(S) = c_Y(H) + (k−1)γ ≥ h′.
- S is exactly two heavy chores and no C: τ_Y(S) is the larger of the two costs, one of h′, h′+u, h′+v; it equals h′ only for {A, A}.
- S has two or more heavy chores and at least one C, or three or more heavy chores: τ_Y(S) ≥ 2h′.

**Table TX** (a bundle S in an X-agent's eyes):

- S contains a C and at least one other chore: τ_X(S) ≥ L. If S = {C} ∪ R with R non-empty and C-free, τ_X(S) = L + c_X(R) − min_R, which is L when |R| = 1 and more than L when |R| ≥ 2.
- S is C-free with k ≥ 1 copies of A and light part R: τ_X(S) = (k−1)h if R = ∅, and τ_X(S) = k·h + c_X(R) − min_R ≥ k·h if R ≠ ∅.
- S consists of light chores only: c_X(S) ≤ d + a·e < h, and τ_X(S) = c_X(S) − min_S; for three or more light chores τ_X(S) ≥ 2e.

### 3.2 Proof of Theorem 2

(The bundle-by-bundle claims below — "a bundle with τ below this bound is one of …" — were also checked mechanically over all bundles for a = 4, …, 7 and for random admissible costs, `family_checks.py`, Section 5.3; the proof does not depend on that check.)

Suppose an EFX allocation exists. By Fact 2 every bundle is non-empty. Exactly one of the following holds.

- **Case I:** some bundle consists of copies of C only.
- **Case II:** every bundle contains a heavy chore.

#### Case I: some bundle Q consists of copies of C only

c_Y(Q) < h′ by (Y1), so every Y-agent has τ_Y < h′. By Table TY, **every Y-agent holds either a single heavy chore or copies of C only.**

**I.a: some Y-agent holds {B} or {D}.** That bundle has X-cost at most d, so every X-agent has τ_X ≤ d. By Table TX, a bundle with a C and another chore has τ_X ≥ L > d; a C-free bundle with an A and another chore has τ_X ≥ h > d; three or more light chores have τ_X ≥ 2e > d by (X1). So every X-agent holds a single chore or a pair of light chores. At most a light chores are with X-agents (one is with a Y-agent), so at most a/2 X-agents hold a pair, and the X-agents hold at most a + a/2 chores. The Y-agents hold b = a+2 chores if all of them hold single heavy chores, and otherwise at most (b−1) single heavy chores plus at most a+3 copies of C; in both cases at most 2a+4 chores. Altogether at most 3.5a + 4 < 4a + 5 chores are allocated. Contradiction.

**I.b: at least one Y-agent holds a single heavy chore, and all such chores are A.** The bundle {A} has X-cost h, so every X-agent has τ_X ≤ h. By Table TX the possible X-bundles are: {C}; {A, A} (k = 2 forces R = ∅ and τ = h); {A}; {A, ℓ} (k = 1 and |R| = 1, τ = h; with |R| ≥ 2, τ > h); or light chores only. All a+1 light chores are with X-agents, because Y-agents hold only A's or C's.

- If some X-agent holds light chores only, that bundle has X-cost < h, so every X-agent has τ_X < h, which rules out {A, A} and {A, ℓ}. Then each X-agent holds {C}, {A} or light chores only, and at least one holds light chores only, so X-agents hold at most a − 1 copies of A; Y-agents hold at most b. Since there are 2a+1 = (a−1) + b copies of A, every Y-agent holds {A}, a − 1 X-agents hold {A}, and the last X-agent holds light chores only. Then nobody holds a C. Contradiction.
- Otherwise every light chore lies in a bundle {A, ℓ} of an X-agent. That needs a+1 X-agents. Contradiction.

**I.c: no Y-agent holds a single heavy chore**, i.e. every Y-agent holds copies of C only. The b = a+2 Y-agents hold at least a+2 of the a+3 copies of C, so at most one of them holds two, at least one Y-agent holds exactly {C}, and the X-agents hold at most one C in total. All heavy chores are with the X-agents. The bundle {C} has X-cost L, so every X-agent has τ_X ≤ L. By Table TX, (X3) and (F1) the possible X-bundles are:

- {C}, or {C, s} with one further chore s ≠ C (τ = L; two further chores give τ > L);
- C-free with k copies of A and light part R: if R = ∅, τ = (k−1)h ≤ L forces k ≤ 3; if R ≠ ∅, τ = k·h + c_X(R) − min_R ≤ L forces k ≤ 2, and for k = 2 it forces c_X(R) − min_R ≤ L − 2h < e, i.e. |R| = 1. So: {A,A,A}, {A,A}, {A,A,ℓ}, {A} ∪ R (R any set of light chores, possibly empty), or light chores only.

Now:

- If some X-agent holds light chores only (X-cost < h), every X-agent has τ_X < h, so each X-agent holds {C}, {A} or light chores only, and the X-agents hold fewer than a of the 2a+1 copies of A. Contradiction (all A's are with X-agents).
- If some X-agent holds a C-free bundle with exactly one A (X-cost < 2h), every X-agent has τ_X < 2h; this rules out {C, s} (τ = L > 2h), {A,A,A} (τ = 2h) and {A,A,ℓ} (τ = 2h). So no X-agent holds more than two A's and one holds exactly one: at most 2a − 1 < 2a+1 copies of A. Contradiction.
- Otherwise every X-agent holds {C}, {C, s}, {A,A,A}, {A,A} or {A,A,ℓ}. Let c ∈ {0, 1} be the number of X-agents holding a C, and n₃ the number holding {A,A,A}. Counting A's: 2(a − c) + n₃ + [s = A] = 2a+1, so n₃ = 1 + 2c − [s = A]. Every light chore is the ℓ of some {A,A,ℓ} or is s, so a + 1 ≤ (a − c − n₃) + [s is light] = a − 1 − 3c + [s = A] + [s is light] ≤ a − 1 − 2c. Contradiction.

Case I is impossible.

#### Case II: every bundle contains a heavy chore

**II.1: some bundle consists of light chores only.** Its X-cost is < h, so every X-agent has τ_X < h. By Table TX an X-bundle cannot contain a C with another chore (τ ≥ L), cannot be {C} (no heavy chore), and if it is C-free with an A it must be exactly {A} (otherwise τ ≥ h). So **every X-agent holds {A} or light chores only.**

*II.1.a: some X-agent holds {A}.* This bundle has Y-cost h′, so every Y-agent has τ_Y ≤ h′. By Table TY (and Case II) a Y-bundle is a single heavy chore, {A, C}, or {A, A}. So every Y-agent holds at most one C, the X-agents hold none, and at most b = a+2 < a+3 copies of C are allocated. Contradiction.

*II.1.b: every X-agent holds light chores only.* There are a+1 light chores and a non-empty X-bundles, so the Y-agents hold λ ∈ {0, 1} light chores, together with all 2a+1 copies of A and all a+3 copies of C. The X-bundles are:

- λ = 0: one X-agent holds two light chores and the others one each. The pair is not {B, D}: then τ_X = d, while another X-agent holds {B} of X-cost e < d. So the X-bundles are {B,B}, {D}, and a−2 times {B}.
- λ = 1 and D is with a Y-agent: a times {B}.
- λ = 1 and a B is with a Y-agent: {D} and a−1 times {B}.

In every sub-case some X-agent holds {B} (Y-cost h′+v), so every Y-agent has τ_Y ≤ h′ + v < 2h′ (F2). By Table TY and Case II, each Y-bundle is one heavy chore with k ≥ 0 copies of C, or exactly two heavy chores and no C. Let q be the number of Y-agents with two heavy chores. The Y-agents hold 2a+1+λ heavy chores, so 2q + (b − q) = 2a+1+λ, q = a − 1 + λ, and **exactly 3 − λ Y-agents hold one heavy chore; these agents hold all a+3 copies of C.** Such an agent with k ≥ 1 copies of C has τ_Y ≥ h′ + (k−1)γ.

- λ = 0: an X-agent holds {D} (Y-cost h′+u), so h′ + (k−1)γ ≤ h′ + u < h′ + 2γ by (Y2), k ≤ 2. Three agents hold at most 6 < a+3 copies of C (a ≥ 4). Contradiction.
- λ = 1, D with a Y-agent: h′ + (k−1)γ ≤ h′ + v < h′ + 3γ by (Y3), k ≤ 3. Two agents hold at most 6 < a+3 copies. Contradiction.
- λ = 1, a B with a Y-agent: an X-agent holds {D}, so k ≤ 2 as before; two agents hold at most 4 < a+3 copies. Contradiction.

**II.2: no bundle consists of light chores only.** Every bundle contains a heavy chore (A, B or D) and is not made of B's and D only; hence **every bundle contains an A, or contains a light chore together with a C.**

*II.2.x: some X-agent i₀ holds a C together with another chore.* Then τ_X(X_{i₀}) ≥ L, so every bundle has X-cost ≥ L > 2h. A C-free bundle with k copies of A has X-cost at most k·h + d + a·e < (k+1)h; so a C-free bundle contains at least two A's, and if it contains exactly two it also contains a light chore (2h < L). Let m be the number of bundles containing a C. The n − m C-free bundles contain at least two A's each, so 2(n − m) ≤ 2a+1, n − m ≤ a, m ≥ a+2. As there are a+3 copies of C, every bundle contains at most two C's.

- *No Y-agent holds a C-free bundle.* Such a bundle has at least three heavy chores, so its owner has τ_Y ≥ 2h′ and every bundle has Y-cost ≥ 2h′. A bundle with exactly one heavy chore and at most two C's has Y-cost ≤ h′ + v + 2γ < 2h′ (F2). So every bundle with a C has two or more heavy chores, like every C-free bundle: at least 2n = 4a+4 > 3a+2 heavy chores. Contradiction.
- So all a+2 Y-agents and i₀ hold bundles containing a C: m ≥ a+3, hence m = a+3, every such bundle contains exactly one C, and the other a−1 X-agents hold C-free bundles.
- *Every Y-agent holds exactly one heavy chore.* A Y-bundle with a C and two or more heavy chores gives τ_Y ≥ 2h′, so every bundle has Y-cost ≥ 2h′; a bundle with one C and one heavy chore costs less (F2); again every bundle would contain two heavy chores. Contradiction. So Y-agent j holds {H_j, C}.
- Let y be the number of Y-agents with H_j = A, and write X_{i₀} = {C} ∪ R with R non-empty and C-free. The a−1 C-free X-bundles contain at least two A's each, so y + #A(R) + 2(a−1) ≤ 2a+1, y ≤ 3. Hence at least a − 1 ≥ 3 Y-agents hold {B, C} or {D, C}; there is one D, so some Y-agent holds {B, C}, of X-cost L + e. Every X-agent therefore has τ_X ≤ L + e < 2h + 2e (X3).
- A C-free X-bundle has k ≥ 2 copies of A and light part R′. If k = 2 then R′ ≠ ∅ and τ_X = 2h + c_X(R′) − min_{R′} < 2h + 2e forces |R′| ≤ 2. If k = 3 then R′ = ∅ (otherwise τ_X ≥ 3h > 2h + 2e by (F1)). k ≥ 4 gives τ_X ≥ 3h. So each C-free X-bundle is {A,A,A} or {A,A} with one or two light chores. Let n₃ be the number of {A,A,A}.
- Counting A's: y + #A(R) + 3n₃ + 2(a − 1 − n₃) = 2a+1, so n₃ = 3 − y − #A(R).
- Counting light chores: the Y-agents hold a + 2 − y of them, R holds #ℓ(R), and the C-free X-bundles hold at least a − 1 − n₃. So (a + 2 − y) + #ℓ(R) + (a − 1 − n₃) ≤ a + 1. Substituting n₃ gives 2a − 2 + |R| ≤ a + 1, i.e. |R| ≤ 3 − a < 1. Contradiction with R ≠ ∅.

*II.2.y: no X-agent holds a C together with another chore.* {C} alone has no heavy chore, so the X-agents hold no C at all. Hence the Y-agents hold all a+3 copies of C, and every X-bundle contains an A and consists of heavy chores only.

- *II.2.y.1: some Y-agent has τ_Y ≥ 2h′.* Then every bundle has Y-cost ≥ 2h′ (the others by Fact 1, its own because c ≥ τ). By (F3) a bundle with exactly one heavy chore then contains at least a+1 copies of C; two such bundles would need 2a+2 > a+3 copies. So at most one bundle has exactly one heavy chore and all others have at least two: at least 2(n−1) + 1 = 4a+3 > 3a+2 heavy chores. Contradiction.
- *II.2.y.2: every Y-agent has τ_Y < 2h′.* By Table TY each Y-bundle is one heavy chore with k ≥ 0 copies of C, or two heavy chores and no C.
 There are only 2a+1 = n − 1 copies of A, so some bundle has no A; by II.2 it contains a light chore and a C; it belongs to a Y-agent; so it is {H, C, …, C} with H ∈ {B, D} and k ≥ 1 copies of C, and its owner has τ_Y = c_Y(H) + (k−1)γ ≥ h′ + u. Hence **every bundle has Y-cost at least h′ + u > h′**; in particular no bundle is {A}.
 So every X-bundle (contains an A, is not {A}, has heavy chores only) has at least two heavy chores, and every Y-bundle has at least one. That is at least 2a + (a+2) = 3a+2 heavy chores, which is all of them. Hence **every X-agent holds exactly two chores, and every Y-agent holds exactly one heavy chore H_j with k_j copies of C**, Σ k_j = a+3.
 Every k_j ≥ 1: k_j = 0 would give the bundle {A} (excluded) or a single light chore (excluded by II.2). As Σ k_j = a+3 = b+1 over b agents, one Y-agent has k_j = 2 and all others have k_j = 1. A Y-agent with H_j = A and k_j = 1 would hold a bundle of Y-cost h′ + γ < h′ + u (Y2), which is excluded. So at most one Y-agent holds an A, and at least b − 1 = a+1 Y-agents hold a light chore as their heavy chore. There are exactly a+1 light chores. So: a Y-agents hold {B, C}, one holds {D, C}, and the remaining one holds {A, C, C}. (The X-agents then hold {A, A} each.)
 But a Y-agent holding {B, C} has τ_Y = h′ + v > h′ + 2γ = c_Y({A, C, C}) by (Y3). Contradiction.

Case II is impossible. Hence no EFX allocation exists. ∎

### 3.3 Remarks

**Remark 1 (why a ≥ 4, and what happens at n = 8).** The hypothesis a ≥ 4 is used only in II.1.b (6 < a+3), apart from a ≥ 3 in a few counts. For a = 3 (n = 8, chores A×7, B×3, C×6, D×1, X = (10, 2, 21, 3), Y = (13, 18, 2, 16)) exactly the two allocations that II.1.b leaves open are EFX, and the enumeration confirms these are the only two:

- X: {B,B} {B} {D}; Y: {A,A} {A,A} {A,C,C} {A,C,C} {A,C,C};
- X: {B} {B} {B}; Y: {A,A} {A,A} {A,D} {A,C,C,C} {A,C,C,C}.

Moreover an exact search (`cegar.py`, over all real cost vectors) showed that **no** costs work for the four-kind shape A×7, B×x, C×(9−x), D×1 with 3 + 5 agents, for every x = 1, …, 8. This is why Theorem 1 uses a fifth kind.

**Remark 2 (each hypothesis is needed).** For a = 4, moving one parameter of the family to the boundary of its inequality produces an EFX allocation (enumerated): v = 2γ gives X: {A,A}⁴, Y: {A,C,C} {B,C}⁴ {D,C}; u = 2γ gives X: {B,B} {B} {B} {D}, Y: {A,A}³ {A,C,C,C} {A,C,C}²; v = 3γ gives X: {B}⁴, Y: {A,A}³ {A,C⁴} {A,C³} {D,A}; u = γ gives X: {A,B}⁴, Y: {A,C,C} {A,C}⁴ {D,C}; L = 2h + e gives X: {A,A,A} {A,A,B,B}² {A,A,D}, Y: {C,C} {C}⁵; L = 2h gives X: {B,C}⁴, Y: {A,A}⁴ {A,C,C} {D,C}; h = d + a·e gives X: {A,A} {A} {A} {D,B⁴}, Y: {A}⁵ {C⁷}; h′ = (a+3)γ gives X: {B,B} {B} {B} {D}, Y: {A,A}⁴ {A} {C⁷}. In the first six cases the allocation shown is the only EFX allocation; in the last two it is one of 4 and one of 7. Each is an allocation that the corresponding step of the proof excludes by that inequality.

**Remark 3 (the symbolic statement was also tested).** 60 random integer cost vectors satisfying (X1)–(X3), (Y1)–(Y3) with a ∈ {4, 5, 6} were enumerated: none has an EFX allocation (Section 5, block 6).

---

## 4. Conclusion

For n = 8 take I₈ (Theorem 1). For even n ≥ 10 take a = (n − 2)/2 ≥ 4 in the family of Section 3 (Theorem 2). Each instance has n agents, exactly 2n + 1 chores, strictly positive additive costs, and no EFX allocation. Together with the theorem of Kobayashi, Mahara and Sakamoto (every instance with at most 2n chores has an EFX allocation, arXiv:2305.04168) this shows that for every even n ≥ 8 the largest m such that every n-agent instance with at most m chores has an EFX allocation is exactly m = 2n.

What this page does **not** prove: the odd case n ≥ 7 is taken from the problem statement (machine-checked there for n = 7, 9, 11, 13; I re-checked n = 7 and n = 9 only). Note for whoever finishes that hand proof: the problem statement's list of inequalities for the odd family is not sufficient as written — at a = 4, b = 5 the costs X = (D, B, C, A) = (3, 2, 25, 12), Y = (53, 66, 6, 40) satisfy every listed inequality (γ = 6, u = 13, v = 26, h′ = 40) and yet X: {B,B} {B} {B} {D}; Y: {A,A}³ {A,C,C,C}² is EFX (Section 5, block 7). The explicit example of the problem statement is unaffected (its u = 4 < 2γ = 6); adding u < 2γ removes this allocation, and I have not checked whether the amended list is sufficient. n = 6 and smaller even n are outside the statement and were not examined.

---

## 5. Machine verification

Files (each stored as its own page under `src/`, and appended below): `efx.cpp` (decider 1), `efx_dp.py` (decider 2, independent), `brute.py` (brute force over all maps chore → agent, for cross-checks), `crosscheck.py`, `verify.py`, `hand_checks.py` and `family_checks.py` (the bundle-level claims of the hand proofs 2.2 and 3.2, checked over all bundles: for I₈, and for the family with a = 4, …, 7 plus 30 random cost vectors satisfying the hypotheses of Theorem 2), and the search tool `cegar.py` that found the instances.

To reproduce (needs g++, Python 3 with numpy; about 30 s):

```
g++ -O2 -o efx efx.cpp
python3 crosscheck.py      # brute force = efx.cpp = efx_dp.py on random instances
python3 verify.py          # every machine statement of this page; ends with "ALL CHECKS PASSED"
python3 hand_checks.py     # arithmetic of the hand proof 2.2; ends with "HAND PROOF ARITHMETIC OK"
python3 family_checks.py   # arithmetic of the proof 3.2; ends with "THEOREM 2 PROOF ARITHMETIC OK"
```

Input order of kinds in the programs: (D, B, C, A) for the family and the n = 7 test, (D, E, C, B, A) for I₈.

### 5.1 Output of `crosscheck.py 7 300 300`

````
small instances: brute force = efx.cpp = efx_dp.py on 265 (0 with no EFX allocation)
mid-size instances: efx.cpp = efx_dp.py on 300 (3 with no EFX allocation)
CROSSCHECK OK
````

### 5.2 Output of `verify.py`

A line `EFX | t:c1,c2,… | …` lists one bundle per agent (t = 0 for X, 1 for Y; counts in program order of kinds).

````
# 1. Ruler test: the problem statement's seven-agent instance (must be NO_EFX; every control EFX_EXISTS)
== n = 7 (odd case, known): agents [3, 4] (n = 7), kinds DBCA x [1, 3, 5, 6] (15 chores), costs [[3, 2, 21, 10], [20, 27, 3, 16]]
  ok   [cpp] all chores (search nodes 3202): NO_EFX
  ok   [cpp NOPRUNE] all chores (complete allocations visited via 13203960 nodes): NO_EFX
  ok   [dp ] all chores (351 threshold vectors): NO_EFX
  ok   [cpp] control, one D removed (14 chores): EFX_EXISTS
  ok   [dp ] control, one D removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{CCCA} Y{CCA} Y{AA} Y{AA}
  ok   [cpp] control, one B removed (14 chores): EFX_EXISTS
  ok   [dp ] control, one B removed: EFX_EXISTS
        witness (re-checked from the definition): X{DA} X{BA} X{BA} Y{CCCCC} Y{A} Y{A} Y{A}
  ok   [cpp] control, one C removed (14 chores): EFX_EXISTS
  ok   [dp ] control, one C removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{DA} Y{CCCCA} Y{AA} Y{AA}
  ok   [cpp] control, one A removed (14 chores): EFX_EXISTS
  ok   [dp ] control, one A removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{DA} Y{CCCA} Y{CCA} Y{AA}

# 2. n = 8
== n = 8: agents [3, 5] (n = 8), kinds DECBA x [1, 1, 5, 3, 7] (17 chores), costs [[2, 10, 13, 1, 6], [33, 7, 4, 38, 28]]
  ok   [cpp] all chores (search nodes 12630): NO_EFX
  ok   [cpp NOPRUNE] all chores (complete allocations visited via 346584123 nodes): NO_EFX
  ok   [dp ] all chores (422 threshold vectors): NO_EFX
  ok   [cpp] control, one D removed (16 chores): EFX_EXISTS
  ok   [dp ] control, one D removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{ECA} Y{CCA} Y{CCA} Y{AA} Y{AA}
  ok   [cpp] control, one E removed (16 chores): EFX_EXISTS
  ok   [dp ] control, one E removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{DA} Y{CCCA} Y{CCA} Y{AA} Y{AA}
  ok   [cpp] control, one C removed (16 chores): EFX_EXISTS
  ok   [dp ] control, one C removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{DA} Y{ECA} Y{CCCA} Y{AA} Y{AA}
  ok   [cpp] control, one B removed (16 chores): EFX_EXISTS
  ok   [dp ] control, one B removed: EFX_EXISTS
        witness (re-checked from the definition): X{DA} X{BA} X{BA} Y{ECCCCC} Y{A} Y{A} Y{A} Y{A}
  ok   [cpp] control, one A removed (16 chores): EFX_EXISTS
  ok   [dp ] control, one A removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} Y{DA} Y{ECA} Y{CCA} Y{CCA} Y{AA}

# 3. Even family n = 2a+2, a >= 4: required enumerations n = 10, 12 with controls
== n = 10 (a = 4): agents [4, 6] (n = 10), kinds DBCA x [1, 4, 7, 9] (21 chores), costs [[3, 2, 25, 12], [18, 20, 2, 15]]
  ok   [cpp] all chores (search nodes 17294): NO_EFX
  ok   [dp ] all chores (434 threshold vectors): NO_EFX
  ok   [cpp] control, one D removed (20 chores): EFX_EXISTS
  ok   [dp ] control, one D removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} X{B} Y{CCCA} Y{CCA} Y{CCA} Y{AA} Y{AA} Y{AA}
  ok   [cpp] control, one B removed (20 chores): EFX_EXISTS
  ok   [dp ] control, one B removed: EFX_EXISTS
        witness (re-checked from the definition): X{DA} X{BA} X{BA} X{BA} Y{CCCCCCC} Y{A} Y{A} Y{A} Y{A} Y{A}
  ok   [cpp] control, one C removed (20 chores): EFX_EXISTS
  ok   [dp ] control, one C removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} X{B} Y{DA} Y{CCCA} Y{CCCA} Y{AA} Y{AA} Y{AA}
  ok   [cpp] control, one A removed (20 chores): EFX_EXISTS
  ok   [dp ] control, one A removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} X{B} Y{DC} Y{CCCA} Y{CCCA} Y{AA} Y{AA} Y{AA}
== n = 12 (a = 5): agents [5, 7] (n = 12), kinds DBCA x [1, 5, 8, 11] (25 chores), costs [[3, 2, 29, 14], [20, 22, 2, 17]]
  ok   [cpp] all chores (search nodes 42307): NO_EFX
  ok   [dp ] all chores (561 threshold vectors): NO_EFX
  ok   [cpp] control, one D removed (24 chores): EFX_EXISTS
  ok   [dp ] control, one D removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} X{B} X{B} Y{CCCA} Y{CCCA} Y{CCA} Y{AA} Y{AA} Y{AA} Y{AA}
  ok   [cpp] control, one B removed (24 chores): EFX_EXISTS
  ok   [dp ] control, one B removed: EFX_EXISTS
        witness (re-checked from the definition): X{DA} X{BA} X{BA} X{BA} X{BA} Y{CCCCCCCC} Y{A} Y{A} Y{A} Y{A} Y{A} Y{A}
  ok   [cpp] control, one C removed (24 chores): EFX_EXISTS
  ok   [dp ] control, one C removed: EFX_EXISTS
        witness (re-checked from the definition): X{DBBBBB} X{A} X{A} X{A} X{A} Y{CA} Y{CA} Y{CA} Y{CA} Y{CA} Y{CA} Y{CA}
  ok   [cpp] control, one A removed (24 chores): EFX_EXISTS
  ok   [dp ] control, one A removed: EFX_EXISTS
        witness (re-checked from the definition): X{B} X{B} X{B} X{B} X{B} Y{DA} Y{CCCA} Y{CCCA} Y{CCA} Y{AA} Y{AA} Y{AA}

# 4. Family, further n (not needed by the proof; both deciders up to n = 16, efx.cpp up to n = 26)
  ok   [cpp] n = 14, 29 chores (nodes 91923): NO_EFX
  ok   [dp ] n = 14: NO_EFX
  ok   [cpp] n = 16, 33 chores (nodes 183055): NO_EFX
  ok   [dp ] n = 16: NO_EFX
  ok   [cpp] n = 18, 37 chores (nodes 340587): NO_EFX
  ok   [cpp] n = 20, 41 chores (nodes 599722): NO_EFX
  ok   [cpp] n = 22, 45 chores (nodes 1009025): NO_EFX
  ok   [cpp] n = 24, 49 chores (nodes 1633455): NO_EFX
  ok   [cpp] n = 26, 53 chores (nodes 2558730): NO_EFX

# 5. The same shape at a = 3 (n = 8) is NOT an instance (the two allocations of proof.md, Remark 1)
  ok   [cpp] family formula at a = 3: EFX_EXISTS
        EFX | 0:0,2,0,0 | 0:0,1,0,0 | 0:1,0,0,0 | 1:0,0,0,2 | 1:0,0,0,2 | 1:0,0,2,1 | 1:0,0,2,1 | 1:0,0,2,1

# 6. Symbolic conditions of Theorem 2: random costs satisfying (X1)-(X3),(Y1)-(Y3), a in {4,5,6}
  ok   60 random admissible cost vectors: all NO_EFX

# 7. Check of a received claim (odd case): the problem statement's inequality list admits an EFX allocation at n = 9
  ok   [cpp] a=4,b=5, X=(3,2,25,12), Y=(53,66,6,40): EFX_EXISTS
        EFX | 0:0,2,0,0 | 0:0,1,0,0 | 0:0,1,0,0 | 0:1,0,0,0 | 1:0,0,0,2 | 1:0,0,0,2 | 1:0,0,0,2 | 1:0,0,3,1 | 1:0,0,3,1
  ok   [cpp] a=4,b=5, problem statement's explicit example X=(3,2,25,12), Y=(23,30,3,19): NO_EFX

FAILURES 0
ALL CHECKS PASSED
````

### 5.3 Output of `hand_checks.py` and `family_checks.py`

````
ok  TY8: no heavy => Y-cost <= 27  (11 bundles)
ok  TY8: one heavy + small part => tau_Y >= 28  (33 bundles)
ok  TY8: >=2 heavy and a small, or >=3 heavy => tau_Y >= 56  (715 bundles)
ok  TX8: C and another chore => tau_X >= 13  (639 bundles)
ok  TX8: E, no C, another chore => tau_X >= 10  (63 bundles)
ok  (G): Y-cost >= 56 with exactly one heavy => small part costs >= 18  (6 bundles)
ok  I: tau_Y <= 27 => single heavy or small only  (14 bundles)
ok  I.a: tau_X <= 2 => single chore or 2-3 light chores  (8 bundles)
ok  I.b: tau_X <= 6 => {C},{E},{A,A},{A},{A,l} or light only  (13 bundles)
ok  I.b: tau_X <= 5 => {C},{E},{A} or light only  (10 bundles)
ok  I.c: tau_X <= 13 with at most one small chore => the listed bundles  (32 bundles)
ok  I.c: tau_X <= 11 => not {C,s}, AAA, AAl, AABB; at most two A's  (22 bundles)
ok  II.1: tau_X <= 5 and a heavy chore => {A} or light only  (8 bundles)
ok  II.1.a: a heavy chore and tau_Y <= 28 => single heavy, {A,small}, {A,A}  (6 bundles)
ok  II.1.b: tau_Y < 56 and a heavy => one heavy (+small) or two heavy and no small  (38 bundles)
ok  II.1.b lambda=0: {A}+P, tau_Y <= 33 => P single or {C,C}  (3 bundles)
ok  II.1.b: one heavy + P, tau_Y <= 38 => P with E has <= 2 chores, P of C's has <= 3  (10 bundles)
ok  II.1.b: one heavy + P, tau_Y <= 33 => |P| <= 2  (5 bundles)
ok  II.2.x: heavy chores only, X-cost >= 13 => at least two A's and three chores  (47 bundles)
ok  II.2.x: {H,E} with X-cost >= 13 => H = A  (1 bundles)
ok  II.2.y.E: one or two heavy chores, no small, X-cost >= 10 => {A,A}  (1 bundles)
ok  II.2.y.E: one A + light chores has X-cost >= 10 => light part costs >= 4  (2 bundles)
ok  Y-costs and tau_Y of {A,C},{D,C},{B,C},{A,E},{A,C,C},{A,C,E},{B,C,C} as used in II.2.y
HAND PROOF ARITHMETIC OK (23 claims)
````

````
ok  family costs, a = 4 (n = 10): 24 claims
ok  family costs, a = 5 (n = 12): 24 claims
ok  family costs, a = 6 (n = 14): 24 claims
ok  family costs, a = 7 (n = 16): 24 claims
ok  30 random admissible cost vectors (a in {4,5,6})
THEOREM 2 PROOF ARITHMETIC OK (816 claim checks)
````

### 5.4 Code

#### `efx.cpp` — Decider 1: exhaustive EFX search over bundle multisets (C++).

````cpp
// Exhaustive EFX decider for additive chores instances given by agent types and chore kinds.
//
// Input (stdin, whitespace separated integers):
//   T K
//   n_1 .. n_T            (number of agents of each type)
//   m_1 .. m_K            (number of copies of each chore kind)
//   T rows of K costs     (cost of one copy of kind k to an agent of type t; must be > 0)
//   cap                   (stop after this many EFX allocations; 0 = enumerate all)
//
// An allocation is EFX iff for every agent i with nonempty bundle X_i:
//   t_i(X_i) := c_i(X_i) - min_{g in X_i} c_i(g)  <=  c_i(X_j) for every other agent j.
// Agents of one type are interchangeable and copies of one kind are interchangeable, so it is
// enough to enumerate, for each type, a multiset of bundles (vectors of copy counts); the search
// assigns bundles agent by agent, with bundles of one type in non-increasing index order.
//
// Pruning (all sound, i.e. only branches with no EFX completion are cut):
//   (P1) keep mn[u] = min cost, for type u, of the bundles fixed so far, and mx[u] = max t_u over
//        bundles fixed for agents of type u; any EFX completion needs mx[u] <= mn[u], and mn only
//        decreases while mx only increases.
//   (P2) the r agents still to be served share the remaining chores R, so one of their bundles
//        costs at most c_u(R)/r to type u; hence mx[u]*r <= c_u(R) is necessary (r >= 1).
//   (P3) if the number of chores exceeds the number of agents, no bundle is empty in an EFX
//        allocation (an empty bundle forces every other bundle to have at most one chore).
// Flag NOPRUNE=1 (environment) disables P1-P3 inside the search and tests EFX only at the leaves.
#include <cstdio>
#include <cstdlib>
#include <vector>
#include <algorithm>
using namespace std;
typedef long long ll;

int T, K;
vector<int> ncnt, mult;
vector<vector<ll>> cost;      // cost[t][k]
vector<int> radix;            // mixed radix place values
int NB;                       // number of bundles (count vectors)
vector<vector<ll>> bc, bt;    // bc[t][b] = cost of bundle b for type t; bt[t][b] = t-value
vector<vector<int>> bvec;     // bvec[b][k]
vector<int> bsize;
vector<int> agentType;
int n; ll cap; ll found = 0, nodes = 0; bool noprune = false; bool needNonEmpty;
vector<int> chosen;
int totalChores;

void report() {
    found++;
    if (cap == 0 && found > 20) return; // when counting all, print only the first 20
    printf("EFX");
    for (int i = 0; i < n; i++) {
        printf(" | %d:", agentType[i]);
        for (int k = 0; k < K; k++) printf("%s%d", k ? "," : "", bvec[chosen[i]][k]);
    }
    printf("\n");
}

bool leafCheck() {
    for (int i = 0; i < n; i++) {
        int t = agentType[i];
        for (int j = 0; j < n; j++) if (j != i) {
            if (bt[t][chosen[i]] > bc[t][chosen[j]]) return false;
        }
    }
    return true;
}

// rem = index of remaining multiset
void dfs(int i, int rem, vector<ll>& mn, vector<ll>& mx) {
    if (cap && found >= cap) return;
    nodes++;
    int t = agentType[i];
    int r = n - i; // agents still to serve, including i
    if (i == n - 1) {
        int b = rem;
        if (i > 0 && agentType[i - 1] == t && b > chosen[i - 1]) return;
        chosen[i] = b;
        if (leafCheck()) report();
        return;
    }
    int maxb = rem;
    if (i > 0 && agentType[i - 1] == t) maxb = min(maxb, chosen[i - 1]);
    const vector<int>& rv = bvec[rem];
    for (int b = maxb; b >= 0; b--) {
        // b must be a sub-multiset of rem
        const vector<int>& v = bvec[b];
        bool ok = true;
        for (int k = 0; k < K; k++) if (v[k] > rv[k]) { ok = false; break; }
        if (!ok) continue;
        if (!noprune) {
            if (needNonEmpty && b == 0) continue;                       // P3
            if (needNonEmpty && bsize[rem] - bsize[b] < r - 1) continue; // P3 for the others
        }
        int nrem = rem - b;
        chosen[i] = b;
        if (noprune) { dfs(i + 1, nrem, mn, mx); if (cap && found >= cap) return; continue; }
        // P1
        ll oldmx = mx[t];
        vector<ll> oldmn(mn);
        if (bt[t][b] > mx[t]) mx[t] = bt[t][b];
        for (int u = 0; u < T; u++) if (bc[u][b] < mn[u]) mn[u] = bc[u][b];
        ok = true;
        for (int u = 0; u < T && ok; u++) {
            if (mx[u] > mn[u]) ok = false;
            else if (mx[u] * (ll)(r - 1) > bc[u][nrem]) ok = false;      // P2
        }
        if (ok) dfs(i + 1, nrem, mn, mx);
        mx[t] = oldmx; mn = oldmn;
        if (cap && found >= cap) return;
    }
}

int main() {
    if (scanf("%d %d", &T, &K) != 2) return 1;
    ncnt.resize(T); mult.resize(K);
    for (auto& x : ncnt) if (scanf("%d", &x) != 1) return 1;
    for (auto& x : mult) if (scanf("%d", &x) != 1) return 1;
    cost.assign(T, vector<ll>(K));
    for (auto& row : cost) for (auto& x : row) { if (scanf("%lld", &x) != 1) return 1; if (x <= 0) { printf("ERROR nonpositive cost\n"); return 1; } }
    if (scanf("%lld", &cap) != 1) return 1;
    noprune = getenv("NOPRUNE") != nullptr;
    n = 0; for (int x : ncnt) n += x;
    for (int t = 0; t < T; t++) for (int c = 0; c < ncnt[t]; c++) agentType.push_back(t);
    radix.resize(K); NB = 1; totalChores = 0;
    for (int k = 0; k < K; k++) { radix[k] = NB; NB *= (mult[k] + 1); totalChores += mult[k]; }
    needNonEmpty = totalChores > n;
    bvec.assign(NB, vector<int>(K)); bsize.assign(NB, 0);
    bc.assign(T, vector<ll>(NB)); bt.assign(T, vector<ll>(NB));
    for (int b = 0; b < NB; b++) {
        int x = b;
        for (int k = 0; k < K; k++) { bvec[b][k] = x % (mult[k] + 1); x /= (mult[k] + 1); bsize[b] += bvec[b][k]; }
        for (int t = 0; t < T; t++) {
            ll s = 0, m = -1;
            for (int k = 0; k < K; k++) if (bvec[b][k]) { s += cost[t][k] * bvec[b][k]; if (m < 0 || cost[t][k] < m) m = cost[t][k]; }
            bc[t][b] = s; bt[t][b] = (m < 0) ? 0 : s - m;
        }
    }
    chosen.assign(n, 0);
    vector<ll> mn(T, (ll)4e18), mx(T, 0);
    dfs(0, NB - 1, mn, mx);
    printf("AGENTS %d CHORES %d\n", n, totalChores);
    printf("COUNT %lld%s\n", found, (cap && found >= cap) ? " (cap reached)" : " (search exhausted)");
    printf("NODES %lld\n", nodes);
    printf("RESULT %s\n", found ? "EFX_EXISTS" : "NO_EFX");
    return 0;
}
````

#### `efx_dp.py` — Decider 2: independent threshold + reachability decider (Python, numpy).

````python
#!/usr/bin/env python3
"""Second, independent exact EFX decider (threshold + reachability), sharing no code with efx.cpp.

Instance: ncnt[t] agents of type t, mult[k] copies of chore kind k, cost[t][k] > 0 (integers).

Fact used.  Write t_T(S) = c_T(S) - min_{g in S} c_T(g) (0 for the empty bundle).  An allocation is EFX
iff every agent i of type T has t_T(X_i) <= c_T(X_j) for every j, i.e. t_T(X_i) <= m_T where
m_T = min_j c_T(X_j) (the agent's own bundle may be included because t_T(X_i) <= c_T(X_i)).
Hence an EFX allocation exists iff for some vector of thresholds (m_T) one can choose, for every type T,
ncnt[T] bundles S with  c_U(S) >= m_U for all types U  and  t_T(S) <= m_T,  whose union is the whole
multiset of chores.  ("if": the true minima are >= the thresholds; "only if": take the true minima.)
The true minimum m_T is the T-cost of some bundle and is at most total_T / n, so finitely many thresholds
are tried; for each, the set of reachable "remaining chores" vectors is computed bundle by bundle.

Usage:  efx_dp.py "3 5" "1 1 5 3 7" "2 10 13 1 6;33 7 4 38 28"
Prints RESULT NO_EFX or RESULT EFX_EXISTS with one witness allocation, which is re-checked chore by
chore straight from the definition.
"""
import sys, itertools
import numpy as np


def check_allocation(agent_types, bundles, cost):
    """Definition of EFX, chore by chore. bundles[i] = count vector of agent i."""
    n = len(agent_types)
    K = len(cost[0])
    for i in range(n):
        ci = cost[agent_types[i]]
        tot = sum(ci[k] * bundles[i][k] for k in range(K))
        for g in range(K):
            if bundles[i][g] == 0:
                continue
            for j in range(n):
                if j != i and tot - ci[g] > sum(ci[k] * bundles[j][k] for k in range(K)):
                    return False
    return True


def decide(ncnt, mult, cost):
    T, K = len(ncnt), len(mult)
    n = sum(ncnt)
    vecs = list(itertools.product(*[range(m + 1) for m in mult]))  # all bundles, lexicographic
    index = {v: i for i, v in enumerate(vecs)}
    NB = len(vecs)
    V = np.array(vecs, dtype=np.int64)
    full = tuple(mult)
    c = np.array(cost, dtype=np.int64)
    C = V @ c.T                                   # C[b, t] = cost of bundle b for type t
    tval = np.zeros((NB, T), dtype=np.int64)
    for t in range(T):
        mins = np.where(V > 0, c[t][None, :], np.iinfo(np.int64).max).min(axis=1)
        mins = np.where(V.sum(axis=1) > 0, mins, 0)
        tval[:, t] = C[:, t] - mins
    # sub[b] = indices r with vecs[b] <= vecs[r] componentwise, and the index of vecs[r]-vecs[b]
    sub_r, sub_d = [], []
    for b in range(NB):
        ok = np.all(V >= V[b][None, :], axis=1)
        r = np.nonzero(ok)[0]
        d = np.array([index[tuple(x)] for x in (V[r] - V[b][None, :])], dtype=np.int64)
        sub_r.append(r)
        sub_d.append(d)
    total = C[index[full]]
    cand = [sorted(set(int(x) for x in C[:, t] if x * n <= total[t])) for t in range(T)]
    tried = 0
    for thr in itertools.product(*cand):
        thr_a = np.array(thr, dtype=np.int64)
        good = np.all(C >= thr_a[None, :], axis=1)
        allowed = [np.nonzero(good & (tval[:, t] <= thr[t]))[0] for t in range(T)]
        if any(len(allowed[t]) == 0 and ncnt[t] > 0 for t in range(T)):
            continue
        tried += 1
        reach = np.zeros(NB, dtype=bool)
        reach[index[full]] = True                 # remaining chores
        layers = [reach]
        order = [t for t in range(T) for _ in range(ncnt[t])]
        dead = False
        for t in order:
            new = np.zeros(NB, dtype=bool)
            for b in allowed[t]:
                r = sub_r[b]
                new[sub_d[b][reach[r]]] = True
            reach = new
            layers.append(reach)
            if not reach.any():
                dead = True
                break
        if dead or not reach[index[tuple([0] * K)]]:
            continue
        # witness: walk back
        cur = index[tuple([0] * K)]
        chosen = []
        for step in range(len(order) - 1, -1, -1):
            t = order[step]
            prev = layers[step]
            found = False
            for b in allowed[t]:
                r = sub_r[b]
                hit = r[(sub_d[b] == cur) & prev[r]]
                if len(hit):
                    chosen.append((t, vecs[b]))
                    cur = int(hit[0])
                    found = True
                    break
            assert found
        chosen.reverse()
        assert cur == index[full]
        assert check_allocation([t for t, _ in chosen], [b for _, b in chosen], cost), "witness failed the definition"
        return True, chosen, tried
    return False, None, tried


if __name__ == "__main__":
    ncnt = [int(x) for x in sys.argv[1].split()]
    mult = [int(x) for x in sys.argv[2].split()]
    cost = [[int(x) for x in row.split()] for row in sys.argv[3].split(";")]
    assert all(x > 0 for row in cost for x in row), "costs must be strictly positive"
    ex, alloc, tried = decide(ncnt, mult, cost)
    print(f"AGENTS {sum(ncnt)} CHORES {sum(mult)} THRESHOLD_VECTORS_TRIED {tried}")
    if ex:
        print("WITNESS " + " | ".join(f"{t}:{','.join(map(str, b))}" for t, b in alloc))
        print("RESULT EFX_EXISTS")
    else:
        print("RESULT NO_EFX")
````

#### `brute.py` — Brute force over all maps chore -> agent (cross-check only).

````python
#!/usr/bin/env python3
"""Independent brute-force EFX decider: enumerates every map chore -> agent (no symmetry, no pruning).

Used only to cross-check efx.cpp on small instances.
Instance: types = list of agent counts, mult = copies per kind, cost[t][k].
"""
import itertools, sys


def efx_exists_bruteforce(ncnt, mult, cost):
    agents = [t for t, c in enumerate(ncnt) for _ in range(c)]
    chores = [k for k, c in enumerate(mult) for _ in range(c)]
    n = len(agents)
    for assign in itertools.product(range(n), repeat=len(chores)):
        bundles = [[] for _ in range(n)]
        for g, a in zip(chores, assign):
            bundles[a].append(g)
        ok = True
        for i in range(n):
            if not bundles[i]:
                continue
            ci = cost[agents[i]]
            tot = sum(ci[g] for g in bundles[i])
            for g in bundles[i]:
                rest = tot - ci[g]
                for j in range(n):
                    if j != i and rest > sum(ci[h] for h in bundles[j]):
                        ok = False
                        break
                if not ok:
                    break
            if not ok:
                break
        if ok:
            return True, bundles
    return False, None


if __name__ == "__main__":
    import random, subprocess
    random.seed(int(sys.argv[1]) if len(sys.argv) > 1 else 1)
    trials = int(sys.argv[2]) if len(sys.argv) > 2 else 200
    binary = sys.argv[3] if len(sys.argv) > 3 else "./efx"
    agree = 0
    nonex = 0
    for it in range(trials):
        T = random.choice([1, 2, 2, 3])
        ncnt = [random.randint(1, 2) for _ in range(T)]
        n = sum(ncnt)
        if n > 4:
            continue
        K = random.randint(2, 4)
        mult = [random.randint(1, 3) for _ in range(K)]
        while sum(mult) > 9:
            mult[random.randrange(K)] = 1
        cost = [[random.choice([1, 1, 2, 3, 5, 8, 13, 20]) for _ in range(K)] for _ in range(T)]
        ex, _ = efx_exists_bruteforce(ncnt, mult, cost)
        inp = f"{T} {K}\n{' '.join(map(str, ncnt))}\n{' '.join(map(str, mult))}\n" + "\n".join(" ".join(map(str, r)) for r in cost) + "\n1\n"
        out = subprocess.run([binary], input=inp, capture_output=True, text=True).stdout
        ex2 = "RESULT EFX_EXISTS" in out
        assert ("RESULT" in out), out
        if ex != ex2:
            print("MISMATCH", ncnt, mult, cost, ex, ex2)
            sys.exit(1)
        agree += 1
        nonex += (not ex)
    print(f"agree on {agree} random instances ({nonex} of them with no EFX allocation)")
````

#### `crosscheck.py` — Cross-check of the three programs on random instances.

````python
#!/usr/bin/env python3
"""Cross-check the three deciders on random instances: brute force (all maps chore->agent), efx.cpp, efx_dp.py."""
import random, sys, subprocess, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import efx_dp
from brute import efx_exists_bruteforce
HERE = os.path.dirname(os.path.abspath(__file__))
def cpp(ncnt, mult, cost):
    inp = f"{len(ncnt)} {len(mult)}\n{' '.join(map(str, ncnt))}\n{' '.join(map(str, mult))}\n" + "\n".join(" ".join(map(str, r)) for r in cost) + "\n1\n"
    out = subprocess.run([os.path.join(HERE, "efx")], input=inp, capture_output=True, text=True).stdout
    assert "RESULT" in out
    return "RESULT EFX_EXISTS" in out
random.seed(int(sys.argv[1]) if len(sys.argv) > 1 else 7)
small = int(sys.argv[2]) if len(sys.argv) > 2 else 150
mid = int(sys.argv[3]) if len(sys.argv) > 3 else 150
a = b = no1 = no2 = 0
for _ in range(small):   # small: all three
    T = random.choice([1, 2, 2, 3]); ncnt = [random.randint(1, 2) for _ in range(T)]
    if sum(ncnt) > 4: continue
    K = random.randint(2, 4); mult = [random.randint(1, 3) for _ in range(K)]
    while sum(mult) > 9: mult[random.randrange(K)] = 1
    cost = [[random.choice([1, 1, 2, 3, 5, 8, 13, 20]) for _ in range(K)] for _ in range(T)]
    r1, _ = efx_exists_bruteforce(ncnt, mult, cost); r2 = cpp(ncnt, mult, cost); r3 = efx_dp.decide(ncnt, mult, cost)[0]
    assert r1 == r2 == r3, (ncnt, mult, cost, r1, r2, r3)
    a += 1; no1 += (not r1)
for _ in range(mid):     # mid-size, near the odd / even families with perturbed costs: efx.cpp vs efx_dp.py
    aa = random.choice([2, 3]); bb = aa + random.choice([0, 1, 2]); n = aa + bb
    mult = [1, aa, bb + 1 - random.choice([0, 0, 1]), n - 1]
    X = [3, 2, 4 * aa + 9, 2 * aa + 4]; Y = [3 * bb + 8, 3 * bb + 15, 3, 3 * bb + 4]
    if random.random() < 0.5: Y = [2 * bb + 6, 2 * bb + 8, 2, 2 * bb + 3]
    for row in (X, Y):
        if random.random() < 0.7:
            k = random.randrange(4); row[k] = max(1, row[k] + random.choice([-2, -1, 1, 2]))
    r2 = cpp([aa, bb], mult, [X, Y]); r3 = efx_dp.decide([aa, bb], mult, [X, Y])[0]
    assert r2 == r3, (aa, bb, mult, X, Y, r2, r3)
    b += 1; no2 += (not r2)
print(f"small instances: brute force = efx.cpp = efx_dp.py on {a} ({no1} with no EFX allocation)")
print(f"mid-size instances: efx.cpp = efx_dp.py on {b} ({no2} with no EFX allocation)")
print("CROSSCHECK OK")
````

#### `verify.py` — Reproduces every machine-checked statement of proof.md.

````python
#!/usr/bin/env python3
"""Reproduce every machine-checked statement of proof.md.  Run:  g++ -O2 -o efx efx.cpp && python3 verify.py

Two independent exact deciders are used on every instance:
  [cpp] efx.cpp     -- exhaustive search over bundle multisets (type/kind symmetry, sound pruning)
  [dp]  efx_dp.py   -- threshold + reachability formulation (no shared code)
and efx.cpp is additionally run with NOPRUNE=1 (EFX tested only at complete allocations) for n = 8.
"""
import subprocess, os, sys, random, time
HERE = os.path.dirname(os.path.abspath(__file__))
sys.path.insert(0, HERE)
import efx_dp

def cpp(ncnt, mult, cost, noprune=False):
    inp = f"{len(ncnt)} {len(mult)}\n{' '.join(map(str, ncnt))}\n{' '.join(map(str, mult))}\n" + "\n".join(" ".join(map(str, r)) for r in cost) + "\n1\n"
    env = dict(os.environ)
    if noprune: env["NOPRUNE"] = "1"
    out = subprocess.run([os.path.join(HERE, "efx")], input=inp, capture_output=True, text=True, env=env).stdout
    res = [l for l in out.splitlines() if l.startswith("RESULT")][0].split()[1]
    nodes = [l for l in out.splitlines() if l.startswith("NODES")][0].split()[1]
    wit = [l for l in out.splitlines() if l.startswith("EFX")]
    return res, nodes, (wit[0] if wit else None)

def family(a):
    """Even family, n = 2a+2 (a >= 4): a agents X, a+2 agents Y; kinds (D, B, C, A)."""
    b = a + 2; n = a + b
    return [a, b], [1, a, b + 1, n - 1], [[3, 2, 4 * a + 9, 2 * a + 4], [2 * b + 6, 2 * b + 8, 2, 2 * b + 3]]

N8 = ([3, 5], [1, 1, 5, 3, 7], [[2, 10, 13, 1, 6], [33, 7, 4, 38, 28]])   # kinds (D, E, C, B, A)
N7 = ([3, 4], [1, 3, 5, 6], [[3, 2, 21, 10], [20, 27, 3, 16]])            # problem statement's seven-agent test, kinds (D, B, C, A)
failures = 0

def expect(label, got, want):
    global failures
    ok = (got == want)
    failures += (not ok)
    print(f"  {'ok  ' if ok else 'FAIL'} {label}: {got}")

def full_check(name, inst, kinds, dp=True, noprune=False):
    ncnt, mult, cost = inst
    print(f"== {name}: agents {ncnt} (n = {sum(ncnt)}), kinds {kinds} x {mult} ({sum(mult)} chores), costs {cost}")
    assert all(x > 0 for r in cost for x in r)
    r, nodes, _ = cpp(ncnt, mult, cost)
    expect(f"[cpp] all chores (search nodes {nodes})", r, "NO_EFX")
    if noprune:
        r, nodes, _ = cpp(ncnt, mult, cost, noprune=True)
        expect(f"[cpp NOPRUNE] all chores (complete allocations visited via {nodes} nodes)", r, "NO_EFX")
    if dp:
        ex, _, tried = efx_dp.decide(ncnt, mult, cost)
        expect(f"[dp ] all chores ({tried} threshold vectors)", "EFX_EXISTS" if ex else "NO_EFX", "NO_EFX")
    for k in range(len(mult)):
        m2 = list(mult); m2[k] -= 1
        r, nodes, wit = cpp(ncnt, m2, cost)
        expect(f"[cpp] control, one {kinds[k]} removed ({sum(m2)} chores)", r, "EFX_EXISTS")
        if dp:
            ex, alloc, _ = efx_dp.decide(ncnt, m2, cost)
            expect(f"[dp ] control, one {kinds[k]} removed", "EFX_EXISTS" if ex else "NO_EFX", "EFX_EXISTS")
            if ex:
                tn = "XY"
                print("        witness (re-checked from the definition): " + " ".join(tn[t] + "{" + "".join(kinds[i] * c for i, c in enumerate(bv)) + "}" for t, bv in alloc))

t0 = time.time()
print("# 1. Ruler test: the problem statement's seven-agent instance (must be NO_EFX; every control EFX_EXISTS)")
full_check("n = 7 (odd case, known)", N7, "DBCA", noprune=True)
print("\n# 2. n = 8")
full_check("n = 8", N8, "DECBA", noprune=True)
print("\n# 3. Even family n = 2a+2, a >= 4: required enumerations n = 10, 12 with controls")
full_check("n = 10 (a = 4)", family(4), "DBCA")
full_check("n = 12 (a = 5)", family(5), "DBCA")
print("\n# 4. Family, further n (not needed by the proof; both deciders up to n = 16, efx.cpp up to n = 26)")
for a in range(6, 13):
    ncnt, mult, cost = family(a)
    r, nodes, _ = cpp(ncnt, mult, cost)
    expect(f"[cpp] n = {2*a+2}, {sum(mult)} chores (nodes {nodes})", r, "NO_EFX")
    if a <= 7:
        ex, _, tried = efx_dp.decide(ncnt, mult, cost)
        expect(f"[dp ] n = {2*a+2}", "EFX_EXISTS" if ex else "NO_EFX", "NO_EFX")
print("\n# 5. The same shape at a = 3 (n = 8) is NOT an instance (the two allocations of proof.md, Remark 1)")
ncnt, mult, cost = family(3)
r, nodes, wit = cpp(ncnt, mult, cost)
expect("[cpp] family formula at a = 3", r, "EFX_EXISTS")
print("        " + str(wit))
print("\n# 6. Symbolic conditions of Theorem 2: random costs satisfying (X1)-(X3),(Y1)-(Y3), a in {4,5,6}")
random.seed(20261214)
cnt = 0
while cnt < 60:
    a = random.choice([4, 5, 6]); b = a + 2
    e = random.randint(2, 12); d = random.randint(e + 1, 2 * e - 1)
    h = d + a * e + random.randint(1, 9); L = 2 * h + random.randint(1, e - 1)
    g = random.randint(2, 12); u = random.randint(g + 1, 2 * g - 1); v = random.randint(2 * g + 1, 3 * g - 1)
    hp = (b + 1) * g + random.randint(1, 9)
    inst = ([a, b], [1, a, b + 1, a + b - 1], [[d, e, L, h], [hp + u, hp + v, g, hp]])
    r, nodes, _ = cpp(*inst)
    if r != "NO_EFX":
        failures += 1; print("  FAIL", inst)
    cnt += 1
print(f"  {'ok  ' if failures == 0 else 'FAIL'} 60 random admissible cost vectors: all NO_EFX")
print("\n# 7. Check of a received claim (odd case): the problem statement's inequality list admits an EFX allocation at n = 9")
inst = ([4, 5], [1, 4, 6, 8], [[3, 2, 25, 12], [53, 66, 6, 40]])   # gamma=6,u=13,v=26,h'=40: all listed inequalities hold
r, nodes, wit = cpp(*inst)
expect("[cpp] a=4,b=5, X=(3,2,25,12), Y=(53,66,6,40)", r, "EFX_EXISTS")
print("        " + str(wit))
r, nodes, wit = cpp([4, 5], [1, 4, 6, 8], [[3, 2, 25, 12], [23, 30, 3, 19]])
expect("[cpp] a=4,b=5, problem statement's explicit example X=(3,2,25,12), Y=(23,30,3,19)", r, "NO_EFX")
print(f"\nFAILURES {failures}")
print("ALL CHECKS PASSED" if failures == 0 else "SOME CHECKS FAILED")
print(f"(elapsed {time.time()-t0:.0f} s)", file=sys.stderr)
````

#### `hand_checks.py` — Checks the bundle-level arithmetic of the hand proof of Theorem 1 over all bundles of the n = 8 instance.

````python
#!/usr/bin/env python3
"""Bundle-level arithmetic used in the hand proof of Theorem 1 (proof.md, 2.2), checked by enumerating all bundles of I8.

Each assertion is one classification claim of the hand proof ("a bundle with tau <= t is one of ...").
The counting steps of the proof are not re-done here; the whole theorem is checked by verify.py.
"""
import itertools
KINDS = "ABCDE"; MULT = dict(A=7, B=3, C=5, D=1, E=1)
X = dict(A=6, B=1, C=13, D=2, E=10); Y = dict(A=28, B=38, C=4, D=33, E=7)
HEAVY = "ABD"; SMALL = "CE"; LIGHT = "BD"
def bundles():
    for v in itertools.product(*[range(MULT[k] + 1) for k in KINDS]):
        if sum(v): yield dict(zip(KINDS, v))
def cost(c, S): return sum(c[k] * S[k] for k in KINDS)
def tau(c, S): return cost(c, S) - min(c[k] for k in KINDS if S[k])
def size(S): return sum(S.values())
def n(S, ks): return sum(S[k] for k in ks)
def name(S): return "".join(k * S[k] for k in KINDS)
ALL = list(bundles()); checks = 0
def claim(label, cond_set, allowed):
    """every bundle satisfying cond_set must satisfy allowed"""
    global checks
    bad = [name(S) for S in ALL if cond_set(S) and not allowed(S)]
    assert not bad, (label, bad[:5]); checks += 1
    print(f"ok  {label}  ({sum(1 for S in ALL if cond_set(S))} bundles)")
lightonly = lambda S: n(S, LIGHT) == size(S)
smallonly = lambda S: n(S, SMALL) == size(S)
is_ = lambda S, *names: name(S) in names
# tables
claim("TY8: no heavy => Y-cost <= 27", smallonly, lambda S: cost(Y, S) <= 27)
claim("TY8: one heavy + small part => tau_Y >= 28", lambda S: n(S, HEAVY) == 1 and n(S, SMALL) >= 1, lambda S: tau(Y, S) >= 28)
claim("TY8: >=2 heavy and a small, or >=3 heavy => tau_Y >= 56", lambda S: (n(S, HEAVY) >= 2 and n(S, SMALL) >= 1) or n(S, HEAVY) >= 3, lambda S: tau(Y, S) >= 56)
claim("TX8: C and another chore => tau_X >= 13", lambda S: S["C"] and size(S) >= 2, lambda S: tau(X, S) >= 13)
claim("TX8: E, no C, another chore => tau_X >= 10", lambda S: S["E"] and not S["C"] and size(S) >= 2, lambda S: tau(X, S) >= 10)
claim("(G): Y-cost >= 56 with exactly one heavy => small part costs >= 18", lambda S: cost(Y, S) >= 56 and n(S, HEAVY) == 1, lambda S: Y["C"] * S["C"] + Y["E"] * S["E"] >= 18)
# Case I
claim("I: tau_Y <= 27 => single heavy or small only", lambda S: tau(Y, S) <= 27, lambda S: (size(S) == 1 and n(S, HEAVY) == 1) or smallonly(S))
claim("I.a: tau_X <= 2 => single chore or 2-3 light chores", lambda S: tau(X, S) <= 2, lambda S: size(S) == 1 or (lightonly(S) and size(S) <= 3))
claim("I.b: tau_X <= 6 => {C},{E},{A,A},{A},{A,l} or light only", lambda S: tau(X, S) <= 6, lambda S: is_(S, "C", "E", "AA", "A", "AB", "AD") or lightonly(S))
claim("I.b: tau_X <= 5 => {C},{E},{A} or light only", lambda S: tau(X, S) <= 5, lambda S: is_(S, "C", "E", "A") or lightonly(S))
def Ic(S):
    nm = name(S)
    if nm in ("C", "E", "AC", "BC", "CD", "AAA", "AA", "AAB", "AAD", "AABB"): return True
    if S["E"] and not S["C"]:
        R = dict(S); R["E"] = 0
        return size(R) >= 1 and (size(R) == 1 or name(R) in ("BB", "BD", "BBB", "BBD"))
    return n(S, SMALL) == 0 and S["A"] <= 1
claim("I.c: tau_X <= 13 with at most one small chore => the listed bundles", lambda S: tau(X, S) <= 13 and n(S, SMALL) <= 1, Ic)
claim("I.c: tau_X <= 11 => not {C,s}, AAA, AAl, AABB; at most two A's", lambda S: tau(X, S) <= 11 and n(S, SMALL) <= 1, lambda S: S["A"] <= 2 and not (S["C"] and size(S) > 1))
# Case II.1
claim("II.1: tau_X <= 5 and a heavy chore => {A} or light only", lambda S: tau(X, S) <= 5 and n(S, HEAVY) >= 1, lambda S: is_(S, "A") or lightonly(S))
claim("II.1.a: a heavy chore and tau_Y <= 28 => single heavy, {A,small}, {A,A}", lambda S: n(S, HEAVY) >= 1 and tau(Y, S) <= 28, lambda S: (size(S) == 1) or is_(S, "AC", "AE", "AA"))
claim("II.1.b: tau_Y < 56 and a heavy => one heavy (+small) or two heavy and no small", lambda S: n(S, HEAVY) >= 1 and tau(Y, S) < 56, lambda S: n(S, HEAVY) == 1 or (n(S, HEAVY) == 2 and n(S, SMALL) == 0))
claim("II.1.b lambda=0: {A}+P, tau_Y <= 33 => P single or {C,C}", lambda S: S["A"] == 1 and n(S, HEAVY) == 1 and n(S, SMALL) >= 1 and tau(Y, S) <= 33, lambda S: n(S, SMALL) == 1 or is_(S, "ACC"))
claim("II.1.b: one heavy + P, tau_Y <= 38 => P with E has <= 2 chores, P of C's has <= 3", lambda S: n(S, HEAVY) == 1 and n(S, SMALL) >= 1 and tau(Y, S) <= 38, lambda S: (n(S, SMALL) <= 2) if S["E"] else S["C"] <= 3)
claim("II.1.b: one heavy + P, tau_Y <= 33 => |P| <= 2", lambda S: n(S, HEAVY) == 1 and n(S, SMALL) >= 1 and tau(Y, S) <= 33, lambda S: n(S, SMALL) <= 2)
# Case II.2
claim("II.2.x: heavy chores only, X-cost >= 13 => at least two A's and three chores", lambda S: n(S, SMALL) == 0 and cost(X, S) >= 13, lambda S: S["A"] >= 2 and size(S) >= 3)
claim("II.2.x: {H,E} with X-cost >= 13 => H = A", lambda S: size(S) == 2 and S["E"] == 1 and n(S, HEAVY) == 1 and cost(X, S) >= 13, lambda S: S["A"] == 1)
claim("II.2.y.E: one or two heavy chores, no small, X-cost >= 10 => {A,A}", lambda S: n(S, SMALL) == 0 and size(S) <= 2 and cost(X, S) >= 10, lambda S: is_(S, "AA"))
claim("II.2.y.E: one A + light chores has X-cost >= 10 => light part costs >= 4", lambda S: S["A"] == 1 and n(S, SMALL) == 0 and cost(X, S) >= 10, lambda S: X["B"] * S["B"] + X["D"] * S["D"] >= 4)
vals = {nm: (cost(Y, S), tau(Y, S)) for S in ALL for nm in [name(S)]}
assert vals["AC"] == (32, 28) and vals["CD"] == (37, 33) and vals["BC"] == (42, 38) and vals["AE"][0] == 35 and vals["ACC"][0] == 36 and vals["ACE"][0] == 39 and vals["BCC"][1] == 42
checks += 1; print("ok  Y-costs and tau_Y of {A,C},{D,C},{B,C},{A,E},{A,C,C},{A,C,E},{B,C,C} as used in II.2.y")
print(f"HAND PROOF ARITHMETIC OK ({checks} claims)")
````

#### `family_checks.py` — Checks the bundle-level claims of the proof of Theorem 2 over all bundles, a = 4..7 and random admissible costs.

````python
#!/usr/bin/env python3
"""Bundle-level claims used in the proof of Theorem 2 (proof.md, 3.1-3.2), checked by enumerating all bundles.

Run for the family costs with a = 4..7 and for 30 random cost vectors satisfying (X1)-(X3),(Y1)-(Y3).
Each assertion is one classification claim of the proof ("a bundle with tau below a bound is one of ...").
The counting steps are not re-done here; the theorem itself is checked by verify.py.
"""
import itertools, random
KINDS = "ABCD"
def run(a, e, d, h, L, g, u, v, hp):
    b = a + 2
    MULT = dict(A=2 * a + 1, B=a, C=a + 3, D=1)
    X = dict(A=h, B=e, C=L, D=d); Y = dict(A=hp, B=hp + v, C=g, D=hp + u)
    assert e < d < 2 * e and d + a * e < h and 2 * h < L < 2 * h + e and (a + 3) * g < hp and g < u < 2 * g and 2 * g < v < 3 * g
    ALL = [dict(zip(KINDS, vec)) for vec in itertools.product(*[range(MULT[k] + 1) for k in KINDS]) if sum(vec)]
    cost = lambda c, S: sum(c[k] * S[k] for k in KINDS)
    tau = lambda c, S: cost(c, S) - min(c[k] for k in KINDS if S[k])
    size = lambda S: sum(S.values())
    heavy = lambda S: S["A"] + S["B"] + S["D"]
    light = lambda S: S["B"] + S["D"]
    name = lambda S: "".join(k * S[k] for k in KINDS)
    lightonly = lambda S: light(S) == size(S)
    is_ = lambda S, *names: name(S) in names
    cnt = 0
    def claim(label, cond, allowed):
        nonlocal cnt
        bad = [name(S) for S in ALL if cond(S) and not allowed(S)]
        assert not bad, (label, a, bad[:5]); cnt += 1
    tY, tX, cY, cX = (lambda S: tau(Y, S)), (lambda S: tau(X, S)), (lambda S: cost(Y, S)), (lambda S: cost(X, S))
    # tables
    claim("TY C only: cost < h'", lambda S: S["C"] == size(S), lambda S: cY(S) < hp)
    claim("TY one heavy + C's: tau >= h'", lambda S: heavy(S) == 1 and S["C"] >= 1, lambda S: tY(S) >= hp)
    claim("TY two heavy, no C: tau = larger; = h' only for AA", lambda S: heavy(S) == 2 and S["C"] == 0, lambda S: tY(S) == max(Y[k] for k in "ABD" if S[k]) and ((tY(S) == hp) == is_(S, "AA")))
    claim("TY >=2 heavy with C, or >=3 heavy: tau >= 2h'", lambda S: (heavy(S) >= 2 and S["C"] >= 1) or heavy(S) >= 3, lambda S: tY(S) >= 2 * hp)
    claim("TX C and another chore: tau >= L", lambda S: S["C"] and size(S) >= 2, lambda S: tX(S) >= L)
    claim("TX light only: cost < h; three or more: tau >= 2e", lightonly, lambda S: cX(S) < h and (size(S) < 3 or tX(S) >= 2 * e))
    claim("F2: one heavy and at most two C's: Y-cost < 2h'", lambda S: heavy(S) == 1 and S["C"] <= 2, lambda S: cY(S) < 2 * hp)
    claim("F3: one heavy, Y-cost >= 2h' => at least a+1 C's", lambda S: heavy(S) == 1 and cY(S) >= 2 * hp, lambda S: S["C"] >= a + 1)
    # Case I
    claim("I: tau_Y < h' => single heavy or C only", lambda S: tY(S) < hp, lambda S: (size(S) == 1 and heavy(S) == 1) or S["C"] == size(S))
    claim("I.a: tau_X <= d => single chore or two light chores", lambda S: tX(S) <= d, lambda S: size(S) == 1 or (lightonly(S) and size(S) == 2))
    claim("I.b: tau_X <= h => {C},{A,A},{A},{A,l} or light only", lambda S: tX(S) <= h, lambda S: is_(S, "C", "AA", "A", "AB", "AD") or lightonly(S))
    claim("I.b: tau_X < h => {C},{A} or light only", lambda S: tX(S) < h, lambda S: is_(S, "C", "A") or lightonly(S))
    claim("I.c: tau_X <= L, at most one C => {C},{C,s},AAA,AA,AAl,{A}+R, light only", lambda S: tX(S) <= L and S["C"] <= 1,
          lambda S: is_(S, "C", "AC", "BC", "CD", "AAA", "AA", "AAB", "AAD") or (S["C"] == 0 and S["A"] <= 1))
    claim("I.c: tau_X < 2h, at most one C => no {C,s}, at most two A's, no AAl", lambda S: tX(S) < 2 * h and S["C"] <= 1,
          lambda S: not (S["C"] and size(S) > 1) and S["A"] <= 2 and not is_(S, "AAB", "AAD"))
    # Case II
    claim("II.1: tau_X < h with a heavy chore => {A} or light only", lambda S: tX(S) < h and heavy(S) >= 1, lambda S: is_(S, "A") or lightonly(S))
    claim("II.1.a: heavy chore and tau_Y <= h' => single heavy, {A,C}, {A,A}", lambda S: heavy(S) >= 1 and tY(S) <= hp, lambda S: size(S) == 1 or is_(S, "AC", "AA"))
    claim("II.1.b: heavy chore and tau_Y <= h'+v => one heavy (+C's) or two heavy and no C", lambda S: heavy(S) >= 1 and tY(S) <= hp + v, lambda S: heavy(S) == 1 or (heavy(S) == 2 and S["C"] == 0))
    claim("II.1.b: one heavy + k>=1 C's, tau_Y <= h'+u => k <= 2", lambda S: heavy(S) == 1 and S["C"] >= 1 and tY(S) <= hp + u, lambda S: S["C"] <= 2)
    claim("II.1.b: one heavy + k>=1 C's, tau_Y <= h'+v => k <= 3", lambda S: heavy(S) == 1 and S["C"] >= 1 and tY(S) <= hp + v, lambda S: S["C"] <= 3)
    claim("II.2.x: C-free, X-cost >= L => at least two A's and three heavy chores", lambda S: S["C"] == 0 and cX(S) >= L, lambda S: S["A"] >= 2 and heavy(S) >= 3)
    claim("II.2.x: C-free, X-cost >= L, tau_X <= L+e => AAA or AA with one or two light chores", lambda S: S["C"] == 0 and cX(S) >= L and tX(S) <= L + e,
          lambda S: is_(S, "AAA") or (S["A"] == 2 and 1 <= light(S) <= 2))
    claim("II.2.y.2: heavy chore and tau_Y < 2h' => one heavy (+C's) or two heavy and no C", lambda S: heavy(S) >= 1 and tY(S) < 2 * hp, lambda S: heavy(S) == 1 or (heavy(S) == 2 and S["C"] == 0))
    claim("II.2.y.2: {B or D} + k>=1 C's has tau_Y >= h'+u", lambda S: heavy(S) == 1 and S["A"] == 0 and S["C"] >= 1, lambda S: tY(S) >= hp + u)
    by = {name(S): S for S in ALL}
    assert cY(by["AC"]) < hp + u and tY(by["BC"]) == hp + v > cY(by["ACC"]) == hp + 2 * g; cnt += 1
    return cnt
total = 0
for a in (4, 5, 6, 7):
    c = run(a, 2, 3, 2 * a + 4, 4 * a + 9, 2, 3, 5, 2 * a + 7); total += c
    print(f"ok  family costs, a = {a} (n = {2*a+2}): {c} claims")
random.seed(8); k = 0
while k < 30:
    a = random.choice([4, 5, 6]); e = random.randint(2, 9); d = random.randint(e + 1, 2 * e - 1)
    h = d + a * e + random.randint(1, 7); L = 2 * h + random.randint(1, e - 1)
    g = random.randint(2, 9); u = random.randint(g + 1, 2 * g - 1); v = random.randint(2 * g + 1, 3 * g - 1); hp = (a + 3) * g + random.randint(1, 7)
    total += run(a, e, d, h, L, g, u, v, hp); k += 1
print("ok  30 random admissible cost vectors (a in {4,5,6})")
print(f"THEOREM 2 PROOF ARITHMETIC OK ({total} claim checks)")
````

`cegar.py`, `sweep.py` and `show.py` (search tooling, not needed to check the proof) are on the pages `src/cegar.py.md`, `src/sweep.py.md`, `src/show.py.md`.
