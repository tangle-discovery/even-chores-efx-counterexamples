# cegar.py

Counterexample-guided exact search that found the n = 8 and n = 10 instances (needs z3-solver).

````python
#!/usr/bin/env python3
"""Counterexample-guided exact search for chores instances with no EFX allocation.

Shape: agent-type counts and chore-kind multiplicities. Unknowns: cost[t][k] (rationals >= 1).
Loop: z3 proposes costs violating every EFX allocation seen so far; the exhaustive decider
(efx.cpp) returns EFX allocations of the proposal; each one is added as a clause
"some EFX inequality of this allocation fails by margin >= 1" (homogeneous, so wlog).
Ends with an instance (decider: NO_EFX) or with UNSAT (no costs of this shape work).
"""
import sys, subprocess, time, json, os
from fractions import Fraction
from math import lcm
import z3

BIN = os.path.join(os.path.dirname(os.path.abspath(__file__)), "efx")


def run_decider(ncnt, mult, cost, cap=1, timeout=None):
    T, K = len(ncnt), len(mult)
    inp = f"{T} {K}\n{' '.join(map(str, ncnt))}\n{' '.join(map(str, mult))}\n" + "\n".join(" ".join(map(str, r)) for r in cost) + f"\n{cap}\n"
    out = subprocess.run([BIN], input=inp, capture_output=True, text=True, timeout=timeout).stdout
    allocs = []
    for line in out.splitlines():
        if line.startswith("EFX"):
            parts = line.split(" | ")[1:]
            al = []
            for p in parts:
                t, v = p.split(":")
                al.append((int(t), tuple(int(x) for x in v.split(","))))
            allocs.append(al)
    res = "NO_EFX" if "RESULT NO_EFX" in out else ("EFX_EXISTS" if "RESULT EFX_EXISTS" in out else "ERROR")
    return res, allocs, out


def search(ncnt, mult, fixed=None, extra=None, cap=60, maxit=2000, verbose=True, tlimit=600, intmax=None):
    """fixed: dict (t,k)->value; extra: function(c, solver) adding constraints."""
    T, K = len(ncnt), len(mult)
    if intmax:
        c = [[z3.Int(f"c_{t}_{k}") for k in range(K)] for t in range(T)]
    else:
        c = [[z3.Real(f"c_{t}_{k}") for k in range(K)] for t in range(T)]
    s = z3.Solver()
    for t in range(T):
        for k in range(K):
            s.add(c[t][k] >= 1)
            if intmax:
                s.add(c[t][k] <= intmax)
    if fixed:
        for (t, k), v in fixed.items():
            s.add(c[t][k] == v)
    if extra:
        extra(c, s)
    seen = set()
    t0 = time.time()
    for it in range(maxit):
        if time.time() - t0 > tlimit:
            return "TIMEOUT", None, it
        r = s.check()
        if r != z3.sat:
            return "UNSAT", None, it
        m = s.model()
        vals = [[m.eval(c[t][k], model_completion=True) for k in range(K)] for t in range(T)]
        fr = [[Fraction(v.numerator_as_long(), v.denominator_as_long()) if not intmax else Fraction(v.as_long()) for v in row] for row in vals]
        L = 1
        for row in fr:
            for v in row:
                L = lcm(L, v.denominator)
        cost = [[int(v * L) for v in row] for row in fr]
        if max(max(r) for r in cost) > 10**15:
            return "OVERFLOW", cost, it
        res, allocs, out = run_decider(ncnt, mult, cost, cap=cap)
        if res == "NO_EFX":
            return "FOUND", cost, it
        added = 0
        for al in allocs:
            key = tuple(sorted(al))
            if key in seen:
                continue
            seen.add(key)
            atoms = []
            pairs = sorted(set(al))
            from collections import Counter
            cnt = Counter(al)
            bundles = sorted(set(b for _, b in al))
            bcount = Counter(b for _, b in al)
            for (t, X) in pairs:
                cx = sum(c[t][k] * X[k] for k in range(K))
                for Y in bundles:
                    if Y == X and bcount[Y] == 1:
                        continue
                    if Y == X:
                        continue  # c(X)-c(g) > c(X) impossible
                    cy = sum(c[t][k] * Y[k] for k in range(K))
                    for g in range(K):
                        if X[g] > 0:
                            atoms.append(cx - c[t][g] - cy >= 1)
            s.add(z3.Or(atoms) if atoms else z3.BoolVal(False))
            added += 1
        if verbose and it % 20 == 0:
            print(f"  it {it}: clauses {len(seen)} (+{added}) time {time.time()-t0:.1f}s", flush=True)
        if added == 0:
            return "STUCK", cost, it
    return "MAXIT", None, maxit


if __name__ == "__main__":
    spec = json.loads(sys.argv[1])
    ncnt, mult = spec["ncnt"], spec["mult"]
    fixed = {tuple(map(int, k.split(","))): v for k, v in spec.get("fixed", {}).items()}
    res, cost, it = search(ncnt, mult, fixed=fixed, cap=spec.get("cap", 60), tlimit=spec.get("tlimit", 600), intmax=spec.get("intmax"), verbose=spec.get("verbose", True))
    print(json.dumps({"ncnt": ncnt, "mult": mult, "result": res, "cost": cost, "iterations": it}))
````
