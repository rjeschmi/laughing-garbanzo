# How I Turned a Raspberry Pi into an Open-Source Edge Cloud with OpenNebula

**Speaker(s):** Pablo del Arco

## Summary
This presentation by Pablo del Arco, a Cloud Edge Innovation Engineer at OpenNebula Systems, discusses transforming a Raspberry Pi into an open-source edge cloud using OpenNebula.

### Key Concepts
*   **OpenNebula Overview:** An open-source cloud management platform capable of managing VMs, containers, and Kubernetes clusters from a single control plane. It spans from enterprise data centers to tiny edge devices like Raspberry Pis.
*   **Edge Computing Suitability:** OpenNebula is highlighted as ideal for edge computing due to its robust ARM support (contrasting with Proxmox or VMware), lightweight control plane, and native support for edge/IoT use cases.
*   **Key Features:**
    *   Multi-hypervisor support.
    *   Hybrid cloud capabilities, allowing deployment across public clouds (AWS, Azure) and migration to local devices.
    *   Kubernetes integration.
    *   AI integration.

### Demonstration & Use Cases
*   **Installation Methods:** The speaker demonstrates two methods:
    *   `mini one`: For quick, all-in-one testing on a single node.
    *   `one deploy`: For production-grade, multi-node environments.
*   **Custom Appliances:** Shows how to create custom ARM appliances for various applications, such as Home Assistant or even Arduino integration.
*   **Real-World Applications:**
    *   Home labs.
    *   IoT data processing.
    *   Educational research.
    *   European projects (e.g., OCI) leveraging OpenNebula for the cloud-edge-IoT continuum.

### Takeaways
Edge computing is becoming increasingly accessible with the combination of powerful ARM hardware and software like OpenNebula, which offers flexible deployment options managed by a unified control plane.
