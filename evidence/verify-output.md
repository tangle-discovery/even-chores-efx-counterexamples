# Output of verify.py and crosscheck.py

Produced by `g++ -O2 -o efx efx.cpp && python3 crosscheck.py 7 300 300 && python3 verify.py` (g++ 13+, Python 3.12, numpy 2.4). Kinds are printed in program order: (D, B, C, A) for the family and n = 7, (D, E, C, B, A) for n = 8. A line `EFX | t:c1,c2,... | ...` lists one bundle per agent, t = 0 for X and 1 for Y, counts in program order.

## crosscheck.py

````
small instances: brute force = efx.cpp = efx_dp.py on 265 (0 with no EFX allocation)
mid-size instances: efx.cpp = efx_dp.py on 300 (3 with no EFX allocation)
CROSSCHECK OK
````

## verify.py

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

## hand_checks.py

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

## family_checks.py

````
ok  family costs, a = 4 (n = 10): 24 claims
ok  family costs, a = 5 (n = 12): 24 claims
ok  family costs, a = 6 (n = 14): 24 claims
ok  family costs, a = 7 (n = 16): 24 claims
ok  30 random admissible cost vectors (a in {4,5,6})
THEOREM 2 PROOF ARITHMETIC OK (816 claim checks)
````
