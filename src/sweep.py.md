# sweep.py

Parallel driver for cegar.py.

````python
#!/usr/bin/env python3
"""Run cegar.search over a list of shapes in parallel; append JSON lines to an output file."""
import sys, json, multiprocessing as mp, time
import cegar

def work(spec):
    t0 = time.time()
    try:
        res, cost, it = cegar.search(spec["ncnt"], spec["mult"], cap=spec.get("cap", 60), tlimit=spec.get("tlimit", 300), verbose=False)
    except Exception as e:
        res, cost, it = "EXC " + repr(e)[:200], None, -1
    return {"ncnt": spec["ncnt"], "mult": spec["mult"], "result": res, "cost": cost, "iterations": it, "sec": round(time.time() - t0, 1)}

if __name__ == "__main__":
    specs = [json.loads(l) for l in open(sys.argv[1]) if l.strip()]
    out = open(sys.argv[2], "a")
    procs = int(sys.argv[3]) if len(sys.argv) > 3 else 4
    with mp.Pool(procs) as pool:
        for r in pool.imap_unordered(work, specs):
            out.write(json.dumps(r) + "\n"); out.flush()
            if r["result"] == "FOUND":
                print("FOUND", json.dumps(r), flush=True)
    print("sweep done", flush=True)
````
