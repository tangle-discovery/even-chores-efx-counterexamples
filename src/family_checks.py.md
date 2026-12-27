# family_checks.py

Checks the bundle-level claims of the proof of Theorem 2 over all bundles, a = 4..7 and random admissible costs.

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
