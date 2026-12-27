# show.py

Pretty-printer for EFX allocations of one instance.

````python
#!/usr/bin/env python3
"""show.py 'ncnt' 'mult' 'cost rows ; separated' [cap] -- run decider and pretty-print EFX allocations."""
import sys, subprocess, os
BIN = os.path.join(os.path.dirname(os.path.abspath(__file__)), "efx")
ncnt = sys.argv[1].split(); mult = sys.argv[2].split(); rows = [r.split() for r in sys.argv[3].split(";")]
cap = sys.argv[4] if len(sys.argv) > 4 else "0"; names = sys.argv[5] if len(sys.argv) > 5 else "DBCAPQRS"
inp = f"{len(ncnt)} {len(mult)}\n{' '.join(ncnt)}\n{' '.join(mult)}\n" + "\n".join(" ".join(r) for r in rows) + f"\n{cap}\n"
out = subprocess.run([BIN], input=inp, capture_output=True, text=True).stdout
for line in out.splitlines():
    if line.startswith("EFX"):
        parts = line.split(" | ")[1:]
        print("  " + " | ".join("XYZW"[int(p.split(":")[0])] + ":" + "".join(int(n) * ch for n, ch in zip(p.split(":")[1].split(","), names)) for p in parts))
    else:
        print(line)
````
