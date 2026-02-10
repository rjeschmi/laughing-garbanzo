# VM Integration in systemd

**Speaker(s):** Lennart Poettering

## Summary
The talk, "VM Integration in systemd," discusses various loosely connected features that enhance systemd's interaction with virtual machines (VMs), both as a guest and on the host.

### systemd as a Guest
*   **VM Detection:** systemd can detect if it's running inside a VM (e.g., QEMU, Hyper-V) using `systemd-detect-virt` and `ConditionVirtualization` in unit files, allowing services to be conditioned on the VM environment. VMM developers are encouraged to implement detection mechanisms (CPUID, SMBIOS, device tree).
*   **SMBIOS Type 11:** This mechanism allows VMMs to pass arbitrary data, including systemd credentials, efficiently to the guest. This is an alternative to traditional, slower provisioning methods like cloud-init.
*   **systemd Credentials:** Introduced as a secure alternative to environment variables for passing secrets and data to services. They are exposed as files, have opt-in propagation, access control, and can be encrypted using TPM.
*   **sd_notify for VMs:** Extends the `sd_notify` protocol (used for service initialization) to VMs via AF_VSOCK. This allows the VMM to receive ready notifications, boot progress, SSH availability, hostname, machine ID, and shutdown details (including exit status and reboot strings) from the guest.
*   **AF_VSOCK for SSH:** systemd automatically binds SSH to AF_VSOCK if available, enabling fast, simple, and secure SSH connections to VMs without network configuration. SSH keys can also be provisioned via credentials. This is disabled for confidential computing scenarios.
*   **systemd-boot in UEFI Firmware:** systemd-boot can be embedded in UEFI firmware, allowing VM images to omit bootloaders while still providing boot menus, counting, and an API.
*   **Journal Logging via AF_VSOCK:** systemd-journald can forward logs to an AF_VSOCK socket, providing live, efficient access to VM logs from the host.
*   **systemd-repart:** This dynamic partitioning tool is useful in VMs for automatically resizing disks and file systems based on the host's allocated size, especially for golden images.
*   **Secure Boot Auto-Enrollment:** systemd-boot can automatically enroll Secure Boot keys in the VM's DB (keyring) when booting in setup mode, locking down the VM to a specific payload. This is particularly robust in VM environments due to simpler firmware.

### systemd on the Host
*   **systemd-ssh-proxy:** A trivial proxy that enables SSH clients to connect to VMs via AF_VSOCK, working in conjunction with the guest-side SSH binding.
*   **systemd-nspawn-resource:** Provides a way to assign user namespaces and tap interfaces to unprivileged clients, offering real networking (DHCP, routing, DNS) for VMs as an alternative to user-space networking.
*   **systemd-machined:** Tracks local machines and containers, making information like AF_VSOCK CIDs available to other systemd components (e.g., systemd-ssh-proxy) and enhancing process tracking (e.g., `ps` output).
*   **systemd-vmspawn:** A tool for spawning VMs that simplifies QEMU command-line generation, credential passing, and registration, offering a user-friendly interface similar to `systemd-nspawn` for local VM management and testing.

The speaker emphasizes the simplicity, efficiency, and security benefits of these integrations, particularly for provisioning, debugging, and managing VMs.
