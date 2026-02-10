# Performance and reliability pitfalls of eBPF

**Speaker(s):** Usama Saqib

## Summary
This talk delves into the performance and reliability challenges encountered with different eBPF program types during the development of production-ready eBPF-based products at Datadog.

### Key Topics
*   **Varying kprobe Performance:** The speaker discusses how the performance of kprobes can fluctuate significantly across different kernel versions, posing challenges for consistent monitoring and overhead management.
*   **fentry Reliability:** Issues with `fentry` reliability are highlighted, specifically tracing them back to bugs within the kernel itself.
*   **Scaling Uprobes:** The difficulties associated with scaling uprobes (user-space probes) in high-throughput or complex environments are explored.

The talk provides practical insights for engineers building or maintaining eBPF applications in production, focusing on the "gotchas" that appear when moving from prototypes to real-world deployment.
