# Search ledger (exact searches run on 2026-12-14)

Tool: `cegar.py` (z3 over rational costs + exhaustive decider `efx.cpp`). "UNSAT" is exact: no real cost vector of that shape kills every EFX allocation the decider produced, hence no instance of that shape exists. "FOUND" returns integer costs that the decider confirms to have no EFX allocation. Agent groups are (number of X-agents, number of Y-agents[, number of Z-agents]); multiplicities are per chore kind, costs per kind free unless "fixed".

| n | groups | kinds × copies | costs | result |
|---|---|---|---|---|
| 7 | (3,4) | (1,3,5,6) | free | FOUND ([[5,2,25,12],[21,28,3,17]]), 77 iterations — reproduces the known odd case (tool test) |
| 8 | (3,5) | (1,x,9−x,7), x = 1…8 | free | UNSAT for all eight |
| 8 | (3,5) | (4,6,7) | free | UNSAT |
| 8 | (4,4) | (5,5,7) | free | UNSAT |
| 8 | (3,5) | **(1,1,5,3,7)** | free | **FOUND** ([[2,10,13,1,6],[33,7,4,38,28]]), 372 iterations, 790 s — the instance I₈ |
| 8 | (3,4,1) | (1,3,5,6,1,1) | X,Y costs on the first four kinds fixed to the problem statement's seven-agent instance; the rest free | UNSAT (no one-agent, two-chore extension of that instance) |
| 8 | (4,4), (3,5) | (1,3,5,6,1,1), (1,3,5,6,2) | first four kinds fixed to the seven-agent instance | UNSAT (all four) |
| 8 | (3,5) | (1,3,5,7,1), (1,2,6,7,1), (1,3,6,6,1), (1,3,4,7,2), (1,3,4,7,1,1), (1,2,5,7,1,1), (1,3,5,6,1,1), (1,1,6,7,2), (1,3,6,5,2) | first four kinds fixed to the family formula at a = 3 (X = (3,2,21,10), Y = (16,18,2,13)) | UNSAT (all nine) |
| 10 | (4,6) | (1,4,7,9) | free | **FOUND** ([[3,2,25,12],[18,20,2,15]]), 142 iterations, 357 s — the a = 4 member of the family |

Stopped unfinished when I₈ was found (no result, neither FOUND nor UNSAT): (3,4,1) with (1,3,5,6,1,1) and (1,3,5,6,2), all costs free; (3,5) with (1,1,x,8−x,7) for x ≠ 3 and (4,4) with (1,1,x,8−x,7); (3,4,1), (4,3,1), (3,3,2), (2,4,2) with (1,3,6,7) and (1,4,5,7); (4,4) with (1,5,5,6), (1,3,6,7), (1,2,7,7); (3,5) with (1,4,6,6).

Raw result lines are reproduced by re-running `cegar.py` with the JSON spec `{"ncnt": [...], "mult": [...]}` (optional `"fixed": {"t,k": value}`).
