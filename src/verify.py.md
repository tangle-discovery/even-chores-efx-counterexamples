# verify.py

Reproduces every machine-checked statement of proof.md.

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
