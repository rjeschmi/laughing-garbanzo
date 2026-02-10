# Optimizing eBPF loading with reachability analysis

**Speaker(s):** Dylan Reimerink (Danny Hammewing in transcript)

## Summary
This presentation by Danny Hammewing from Isolvalent (now Cisco) discusses optimizing eBPF loading in Selium, a 10-year-old project that was an early adopter of eBPF.

### Problem
Historically, Selium shipped with `clang` and source code to compile eBPF programs on the target, allowing for dynamic configuration. However, this approach is outdated, slow, increases image size, and introduces security vulnerabilities. The goal is to move to ahead-of-time compilation, shipping pre-compiled eBPF programs (ELF files) and configuring them at load-time.

### Challenge with Load-Time Configuration
Selium has 94 different settings (Booleans, numbers, IP addresses) that previously used pre-processor macros for conditional compilation. With ahead-of-time compilation, all code is compiled in, and features must be enabled/disabled at load-time. While the eBPF verifier can perform dead code elimination (removing unused branches based on static variable values) and track read-only maps (treating their content as scalar values), a critical issue arises: even if a map's usage is eliminated by dead code, the verifier still associates the map with the program and increments its reference count, preventing its release and wasting memory.

### Previous Workarounds and Their Limitations
1.  **Double Load:** Load the program once with minimal map sizes, read back the instructions to identify eliminated maps, then reload the program with actual maps, patching out unused map file descriptors.
    *   **Limitations:** Very slow (200ms for large Selium programs), high CPU/memory usage, hits kernel limits on the number of maps (Selium has ~80 maps, kernel limit is 64), doesn't work for kernel-unsupported map types (e.g., arena maps), and fails on secure systems that prevent reading loaded instructions.
2.  **User Space Matching:** Manually mirror the C-code's conditional logic in user space to determine which maps to load.
    *   **Limitations:** Difficult to maintain synchronization between C and user space code, prone to errors, and can lead to programs failing to load.

### Proposed Solution: Reachability Analysis
The speaker introduces "reachability analysis" as a robust solution. This involves:
*   **Pre-kernel Analysis:** Recreating a small part of the eBPF verifier's logic in user space to determine which instructions (and thus which maps, tail calls, or BPF-to-BPF functions) are reachable *before* loading the program into the kernel.
*   **Mechanism:**
    *   Break down the eBPF program into basic blocks (sequential instructions guaranteed to run together).
    *   Identify branching instructions and jump targets to define block boundaries.
    *   Analyze instructions that load configuration values from read-only maps and compare them.
    *   Predict the outcome of branching instructions based on configuration values.
    *   Mark unreachable blocks, and consequently, any associated maps or functions, as dead.
*   **Handling Compiler Optimizations:** The analysis must account for compiler behaviors like inserting random instructions, signed/unsigned number handling, bit masking, and storing variables on the stack (which can be tricky to trace). A workaround for stack-stored variables involves using ASM blocks to force dereferencing right before branching instructions.

### Benefits
*   Avoids loading unused maps, saving memory and reducing complexity.
*   Reduces program load times.
*   Addresses most concerns of previous approaches, especially regarding kernel limits and secure systems.
*   Applicable not only to maps but also to tail calls and global BPF-to-BPF functions.

### Limitations/Future Work
*   Requires significant engineering effort to implement the user-space analysis.
*   The current system "errors on the side of caution," meaning it has false negatives (keeps maps it *could* eliminate) but no false positives (never eliminates a map that is actually used).
*   The speaker hopes the kernel's verifier could be improved to release map reference counts for dead code, which would simplify things, though reachability analysis would still be valuable for tail calls and BPF-to-BPF functions.
*   The code is currently available in the Selium repository (`package bpf/analyze`).
