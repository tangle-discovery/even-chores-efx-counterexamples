# efx.cpp

Decider 1: exhaustive EFX search over bundle multisets (C++).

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
