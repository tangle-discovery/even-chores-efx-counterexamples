# hand_checks.py

Checks the bundle-level arithmetic of the hand proof of Theorem 1 over all bundles of the n = 8 instance.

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
