# efx_dp.py

Decider 2: independent threshold + reachability decider (Python, numpy).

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
