## 2025-05-22 - [Optimization of LLM Service Routing]
**Learning:** Repeatedly joining message contents into a prompt string and re-hashing it for cache keys creates significant overhead (hundreds of milliseconds) for large payloads (>4MB). Hoisting these operations to the start of the request lifecycle eliminates redundant work and reduces memory pressure.
**Action:** Always look for repeated string operations or hashing on large input data in routing/middleware layers.
