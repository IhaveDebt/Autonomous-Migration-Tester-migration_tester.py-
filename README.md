
---

# 6 — Autonomous Migration Tester (migration_tester.py)

**File:** `src/migration_tester.py`
```python
#!/usr/bin/env python3
"""
Autonomous Migration Tester (prototype)
- Simulates applying a migration to a dataset and compares query results/performance.
Run: python3 src/migration_tester.py
"""
import time, random, json
from typing import Callable, List

class MiniDB:
    def __init__(self, schema):
        self.schema = schema
        self.rows = []

    def insert(self, row):
        self.rows.append(row)

    def query(self, predicate: Callable[[dict], bool]):
        start = time.time()
        res = [r for r in self.rows if predicate(r)]
        return res, (time.time()-start)*1000

def run_test():
    old = MiniDB({"users":["id","name","active"]})
    new = MiniDB({"users":["id","username","active","created_at"]})
    # populate
    for i in range(1000):
        old.insert({"id": i, "name": f"user{i%50}", "active": random.choice([True,False])})
        new.insert({"id": i, "username": f"user{i%50}", "active": random.choice([True,False]), "created_at": time.time()})
    queries = [
        lambda r: r.get("active") is True,
        lambda r: "user1" in (r.get("name") or r.get("username") or "")
    ]
    report = []
    for q in queries:
        ro, to = old.query(q)
        rn, tn = new.query(q)
        report.append({"old_count": len(ro), "new_count": len(rn), "old_ms": to, "new_ms": tn})
    print(json.dumps(report, indent=2))

if __name__ == "__main__":
    run_test()
