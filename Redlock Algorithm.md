
## Overview

**Redlock** is a distributed lock algorithm designed by Salvatore Sanfilippo (creator of Redis) to manage locks across multiple independent Redis instances without a single point of failure.
## Core Mechanism

1. **Acquisition Attempt:** A client requests a lock with a short auto-expiration time (TTL) and a unique identifier from $N$ independent Redis master nodes (typically 5).
2. **Elapsed Time Calculation:** The client tracks how long the lock acquisition process takes across all instances.
3. **Success Criteria:** The lock is granted **only if**:
    - The client acquires the lock from a **majority** of nodes ($\ge \frac{N}{2} + 1$, e.g., 3 out of 5).
    - The total acquisition time is less than the lock's TTL.
4. **Failure Cleanup:** If the lock attempt fails or times out, the client releases the lock from all instances it successfully locked.
## Key Advantages

- **High Availability:** Operates continuously even if individual Redis nodes crash.
- **Deadlock Prevention:** Auto-expiring TTL ensures locks are freed if a client crashes mid-operation.
## Limitations

- **Clock Dependency:** Relies on synchronized system clocks across nodes.
- **Pause Vulnerability:** Long process pauses (such as GC cycles) or network delays can break lock guarantees.