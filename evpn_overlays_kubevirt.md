# Weaving the Fabric: EVPN overlays for multi-cluster KubeVirt deployments

**Speaker(s):** Miguel Duarte, Federico Paolinelli

## Summary
This talk addresses the challenge of providing seamless Layer 2 connectivity and mobility for KubeVirt virtualized applications across multiple clusters.

### Key Technologies & Concepts
*   **Problem Statement:** Moving virtualized workloads (KubeVirt) between clusters often breaks Layer 2 connectivity, which many legacy applications rely on.
*   **OpenPERouter:** The speakers introduce OpenPERouter, an open-source project designed to bridge this gap.
*   **EVPN-based VXLAN Overlays:** The core solution involves using EVPN (Ethernet VPN) with VXLAN to create network overlays. This allows for:
    *   Transparent Layer 2 network stretching across physical boundaries.
    *   Deterministic cross-cluster live migrations (maintaining network state).
    *   Support for legacy workloads that cannot easily be refactored for cloud-native networking.

The session offers practical knowledge and design patterns for building resilient EVPN-based overlays in a Kubernetes/KubeVirt environment.
