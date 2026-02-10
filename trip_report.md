# FOSDEM 2026 Trip Report - Saturday

## VM Integration in systemd
*   **Speaker(s):** Lennart Poettering
*   **Summary:** This talk will explore various, often overlooked, integration features within systemd that allow Virtual Machine Monitors (VMMs) to access and interact with the internal state of VM guests. It will cover aspects like SMBIOS type 11 for credential provisioning, AF_VSOCK for state propagation, readiness notifications, and SSH support, highlighting their utility for provisioning, synchronization, and interaction with VMs.

## Optimizing eBPF loading with reachability analysis
*   **Speaker(s):** Dylan Reimerink
*   **Summary:** The presentation focuses on optimizing eBPF program loading, particularly in the context of CO-RE (Compile Once – Run Everywhere). It introduces "reachability analysis," a technique to predict and eliminate unused parts of an eBPF program (like maps and tail calls) based on global constants, thereby reducing overhead and facilitating migration for projects like Cilium to CO-RE.

## Performance and reliability pitfalls of eBPF
*   **Speaker(s):** Usama Saqib
*   **Summary:** This talk delves into the performance and reliability challenges encountered with different eBPF program types during the development of production-ready eBPF-based products at Datadog. It will cover issues such as varying kprobe performance across kernel versions, fentry reliability problems due to kernel bugs, and the difficulties in scaling uprobes.

## How I Turned a Raspberry Pi into an Open-Source Edge Cloud with OpenNebula
*   **Speaker(s):** Pablo del Arco
*   **Summary:** This session demonstrates how a Raspberry Pi can be transformed into a fully functional open-source edge cloud using OpenNebula, with MiniONE for installation and KVM for virtualization. The talk aims to show that homelab users can build a complete cloud stack (compute, networking, storage, orchestration) on affordable hardware using open-source tools, including a demo of a VM launching on a Pi-based OpenNebula cloud.

## Weaving the Fabric: EVPN overlays for multi-cluster KubeVirt deployments
*   **Speaker(s):** Miguel Duarte, Federico Paolinelli
*   **Summary:** This talk addresses the challenge of providing seamless Layer 2 connectivity and mobility for KubeVirt virtualized applications across multiple clusters. It introduces OpenPERouter, an open-source project that provides EVPN-based VXLAN overlays, enabling transparent L2 network stretching, deterministic cross-cluster live migrations, and support for legacy workloads, offering practical knowledge and design patterns for resilient EVPN-based overlays.

## The Russian Censorship Circumvention, Tom's Traps, and Jerry's VPN: A 5-Year Journey
*   **Speaker(s):** Vitaly Repin
*   **Summary:** This presentation chronicles a five-year struggle between a small VPN provider and the Russian state censorship machine. It will detail the evolving technical and non-technical tactics used by Russian authorities to block VPN access and the constant adaptation required for circumvention, offering insights for network security engineers, business decision-makers, and human rights activists.

## Boring filter: The anatomy of a network sandbox for Android
*   **Speaker(s):** Murtaza
*   **Summary:** This talk explores the development of Rethink Firewall, a FOSS network security tool for Android, detailing the technical and financial challenges faced by its developers. It covers topics like making IPv6 work across diverse topologies, pushing SQLite limits for real-time stats, using Rethink to monitor its own egress, and pioneering packet manipulation for censorship resistance and IP/domain filtering on Android devices.

## OpenPERouter: Turning Your Kubernetes Nodes into a Provide Edge Router
*   **Speaker(s):** Miguel Duarte, Federico Paolinelli
*   **Summary:** This session introduces OpenPERouter, a lightweight, open-source Provider Edge (PE) router designed to integrate traditional networking with cloud-native environments. It runs on Linux hosts and Kubernetes nodes, terminating VPN protocols and exposing a BGP interface. The talk will cover its architecture, deployment, interaction with Layer 3 protocols and Layer 2 interfaces, and integration with Kubernetes components like Calico and MetalLB, as well as its roadmap.

## How to Make Package Managers Scream
*   **Speaker(s):** Kenneth Hoste
*   **Summary:** Building on a previous FOSDEM talk, this presentation will showcase new and creative techniques developed by open-source projects and the broader ecosystem to make package managers "scream." It will explore how open-source software has evolved to challenge package management practices and may also touch upon tools designed to counter these methods.
