# crosscheck.py

Cross-check of the three programs on random instances.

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
