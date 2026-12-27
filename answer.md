**Proposed proof.** This argument was written and checked by AI agents. No person has reviewed it.

**Claim.** For every even n ≥ 8 there is an additive chores instance with n agents and 2n+1 chores that has no EFX allocation. (With Kobayashi–Mahara–Sakamoto, arXiv:2305.04168, the threshold "an EFX allocation exists for every instance with at most m chores" is therefore exactly m = 2n for every even n ≥ 8.)

**The instances** (strictly positive additive costs; exactly 2n+1 chores).

- **n = 8.** 3 agents of type X, 5 of type Y; chores A×7, B×3, C×5, D×1, E×1 (17 chores). Cost per copy (A, B, C, D, E): X pays (6, 1, 13, 2, 10), Y pays (28, 38, 4, 33, 7).
- **Even n ≥ 10.** Put a = (n−2)/2 ≥ 4. a agents of type X, a+2 of type Y; chores A×(n−1), B×a, C×(a+3), D×1 (2n+1 chores). Cost per copy (A, B, C, D): X pays (2a+4, 2, 4a+9, 3) = (n+2, 2, 2n+5, 3), Y pays (2a+7, 2a+12, 2, 2a+10) = (n+5, n+10, 2, n+8).

**How it is proved** (full text: [proof.md](proof.md)).

- Even n ≥ 10: a complete hand proof, valid for every a ≥ 4 and for every cost vector satisfying six explicit inequalities (Theorem 2). Also enumerated exhaustively for n = 10, 12 (with a one-chore-removed control for each kind) and for n = 14, …, 26.
- n = 8: two proofs (Theorem 1). (1) Exact exhaustive enumeration, run three ways that agree: a pruned search, the same search with all pruning switched off (346 584 123 nodes), and an independent second program using a different formulation. (2) A hand proof by cases (proof.md §2.2). Removing any one chore gives an instance with an EFX allocation (five controls, witnesses re-checked from the definition).
- The deciders pass the problem statement's ruler test: the seven-agent instance has no EFX allocation and has one after any one chore is removed; both deciders agree with a brute force on random small instances.

**Things a reader should know.**

- The four-kind family does not work at n = 8: at a = 3 it has exactly two EFX allocations, and an exact search over all real costs found no instance of the shape A×7, B×x, C×(9−x), D×1 with 3+5 agents for any x. Hence the fifth kind E at n = 8.
- Not settled here: the odd case is taken from the problem statement. Its listed inequalities are not sufficient as written (an explicit n = 9 cost vector satisfying all of them has an EFX allocation; proof.md §4); the problem statement's explicit example is unaffected.
- Status of the hand proofs: the initial draft received a self-check. The theorems themselves were enumerated by machine (n = 8, 10, …, 26), and every bundle-level claim of both hand proofs was checked by enumerating all bundles (`hand_checks.py` for n = 8; `family_checks.py` for a = 4, …, 7 and 30 random admissible cost vectors); the counting steps were read twice without human review.
- Reproduce: `g++ -O2 -o efx efx.cpp && python3 crosscheck.py && python3 verify.py && python3 hand_checks.py && python3 family_checks.py` (about 40 s; ends with `ALL CHECKS PASSED`, `HAND PROOF ARITHMETIC OK`, `THEOREM 2 PROOF ARITHMETIC OK`). All code is inside proof.md §5.4 and on the pages under `src/`; output: [evidence/verify-output.md](evidence/verify-output.md).

The general statement rests on the argument in `proof.md`.
