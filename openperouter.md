# OpenPERouter: Turning Your Kubernetes Nodes into a Provide Edge Router

**Speaker(s):** Miguel Duarte, Federico Paolinelli

## Summary
This session introduces **OpenPERouter**, a lightweight, open-source Provider Edge (PE) router designed to integrate traditional networking with cloud-native environments.

### Architecture & Features
*   **Deployment:** Runs directly on Linux hosts and Kubernetes nodes.
*   **Core Functionality:**
    *   Terminates VPN protocols.
    *   Exposes a BGP (Border Gateway Protocol) interface for routing updates.
*   **Integration:** The talk covers how OpenPERouter integrates with standard Kubernetes networking components like **Calico** and **MetalLB**.
*   **Protocols:** Interactions with Layer 3 protocols and Layer 2 interfaces are detailed.
*   **Roadmap:** The speakers discuss the future direction and planned features for the project.

This tool aims to bridge the gap between legacy network infrastructure and modern Kubernetes deployments by making the node itself a capable router.
