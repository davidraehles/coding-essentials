## 2025-05-22 - [LLM Prompt String Hoisting]
**Learning:** Large string operations (joining and hashing) on LLM prompts (>4MB) create significant overhead in Node.js. Hoisting these calculations to the start of the request lifecycle in 'LLMService' avoids redundant O(N) operations and reduces GC pressure.
**Action:** Always check for repeated transformations of large input data (like LLM messages) and hoist them to the entry point of the service or function.
