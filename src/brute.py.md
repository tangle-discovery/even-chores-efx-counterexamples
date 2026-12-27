# brute.py

Brute force over all maps chore -> agent (cross-check only).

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
