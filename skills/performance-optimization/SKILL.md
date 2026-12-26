---
name: performance-optimization
description: Profiles and improves application performance, startup time, memory, CPU, network, rendering, and storage efficiency.
---
# Performance Optimization

Measure first. Define a user-visible goal and representative workload, establish a baseline, profile the relevant subsystem, identify the dominant bottleneck, and make the smallest high-impact change. Measure again under equivalent conditions.

Consider startup, rendering, database queries, network payloads, memory lifetime, concurrency, caching, and I/O. Avoid premature optimization, unbounded queues, and caches without invalidation policies. Check correctness and regressions after each change.

Record hardware, workload, tools, measurements, and limitations. Never fabricate benchmarks or claim improvement without comparative evidence.
