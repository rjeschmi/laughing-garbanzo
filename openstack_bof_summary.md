# FOSDEM 2026 OpenStack BoF Summary

**Date:** Sunday, February 2026  
**Source:** Etherpad dump (`sunday_openstack_meetup.md`)

## 👥 Attendance & Demographics
*   **Participants:** ~20 listed attendees (including contributors, operators, and end-users).
*   **Roles:**
    *   **Operators:** 21 (Largest group)
    *   **Public Cloud:** 6
    *   **Private Cloud:** 17
    *   **End Users:** 1
    *   **Contributors:** 5
*   **Geographic Note:** No attendees from the recent Ops Meetup in Berlin were present.

## 📊 Deployment & Usage Stats

### OpenStack Versions in Use
The group showed a wide spread of versions, with a strong trend towards newer releases:
*   **Legacy:** Mitaka (1), Queens (2), Train (1), Ussuri (1), Victoria (2), Wallaby (1), Xena (1).
*   **Modern:** Yoga (6), Zed (1), Bobcat (2).
*   **Current/Bleeding Edge:** **Caracal (9)**, Dalmatian (1), Epoxy (5), pre-Hibiscus (3).

### Deployment Methods
*   **Kolla-Ansible:** 8 (Most popular)
*   **OpenStack-Charms:** 3
*   **Puppet/OpenVox:** 2
*   **Yaook:** 2
*   **Debian Packages:** 2
*   **Atmosphere:** 1
*   **Others (OoO, OpenStack-Helm, OpenStack-Ansible):** 0

### Networking Stack
*   **OVN:** 12 (Dominant)
*   **OVS:** 9
*   **Linuxbridge:** 1
*   **L2Gateway:** 0

### Storage
*   **Block Storage:**
    *   **Cinder:** 19
    *   **Ceph:** 18 (Highly correlated with Cinder usage)
    *   **NetApp/NAS:** 2
*   **Object Storage:**
    *   **Ceph:** 10
    *   **Swift:** 4

## 🛠️ Key Topics & Technical Issues

### Pain Points
*   **RBAC Migration:** Described as "scary," causing some users to stay on older versions like Victoria.
*   **Documentation:** General concerns raised.
*   **Heat:** Reported as "no longer deploying" by some; terraform is the preferred alternative.

### Specific Technical Issues
*   **Live Migration:** Sync issues between Cinder and Nova. Arnaud to share a script to check for mismatches. Mention of a 10-year-old issue (Kurt).
*   **Nova:** IO threads feature received thanks.
*   **Libvirt/Networking Appliances:** UUID XML update issues during cold migrations.
*   **Octavia (Load Balancing):**
    *   Scheduling VMs in different Availability Zones (AZs) using placement filters is problematic. Anti-affinity issues in Nova can compromise HA.
    *   Concurrency issues and hangs during failover (observed in Yaook).
*   **Neutron:** Race conditions with Rally (create/delete cycles) leading to memory issues.
*   **Barbican:** Issues with ephemeral key creation.

## 📢 Community & Calls to Action
*   **OpenInfra Days:** Volunteers needed for roadshow organization.
*   **Public Cloud SIG:** Invitation to join (Wiki link provided).
*   **Surveys:**
    *   Diversity Survey: https://openinfra.org/about/diversity
    *   Ops Radio Hour Survey (Open until Feb 25): https://openinfrafoundation.formstack.com/forms/openstack_ops_radio_hour_survey
*   **Ops Radio Hour:** Regular meeting info available on the Wiki.
