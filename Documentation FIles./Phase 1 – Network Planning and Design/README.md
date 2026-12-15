
# Two-Building Campus Network
## Phase 1 - Network Planning and Design

## 1. Project Overview

This document contains the initial network planning and design for a Two-Building Campus Network using Cisco Packet Tracer.

It includes the device inventory, VLAN assignments, default gateway addresses, and IP addressing plan for the campus network.

**Network Topology:** The initial topology was designed on paper. The Packet Tracer topology screenshot will be added after the physical network deployment.

---

## 2. Device Inventory

The following devices are planned for the campus network:

| Device | Quantity |
|---|---:|
| Edge Router | 1 |
| ISP Router | 1 |
| Layer 3 Switch | 1 |
| Access Switch | 3 |
| Wireless Access Point | 2 |
| Server | 1 |
| PCs | 8 |
| Printers | 2 |
| **Total** | **19** |

---

## 3. VLAN Plan

The network will use VLAN segmentation to separate departments and network services.

| VLAN ID | VLAN Name | Network Address |
|---:|---|---|
| 10 | Administration | 192.168.10.0/24 |
| 20 | HR | 192.168.20.0/24 |
| 30 | IT | 192.168.30.0/24 |
| 40 | Operations | 192.168.40.0/24 |
| 50 | Guest Network | 192.168.50.0/24 |
| 60 | Server | 192.168.60.0/24 |
| 99 | Management | 192.168.99.0/24 |
| 100 | Printer | 192.168.100.0/24 |

---

## 4. VLAN Default Gateway Assignments

The following IP addresses are planned as the default gateways for each VLAN. These gateways will be configured on the Layer 3 Core Switch using Switched Virtual Interfaces (SVIs).

| VLAN ID | Department / Purpose | Default Gateway |
|---:|---|---|
| 10 | Administration | 192.168.10.1 |
| 20 | HR | 192.168.20.1 |
| 30 | IT | 192.168.30.1 |
| 40 | Operations | 192.168.40.1 |
| 50 | Guest Network | 192.168.50.1 |
| 60 | Server | 192.168.60.1 |
| 99 | Management | 192.168.99.1 |
| 100 | Printer | 192.168.100.1 |

---

## 5. IP Addressing Table

The following table contains the planned IP addressing assignments for the campus endpoints.

### 5.1 Administration - VLAN 10

| Device | IP Address | Addressing Method |
|---|---|---|
| PC0 | DHCP | Dynamic |
| PC1 | 192.168.10.20 | Static |

### 5.2 HR - VLAN 20

| Device | IP Address | Addressing Method |
|---|---|---|
| PC2 | DHCP | Dynamic |
| PC3 | 192.168.20.20 | Static |

### 5.3 IT - VLAN 30

| Device | IP Address | Addressing Method |
|---|---|---|
| PC4 | DHCP | Dynamic |
| PC5 | 192.168.30.20 | Static |

### 5.4 Operations - VLAN 40

| Device | IP Address | Addressing Method |
|---|---|---|
| PC6 | DHCP | Dynamic |
| PC7 | 192.168.40.20 | Static |

### 5.5 Printers - VLAN 100

| Device | IP Address | Addressing Method |
|---|---|---|
| Printer0 | 192.168.100.10 | Static |
| Printer1 | 192.168.100.20 | Static |

### 5.6 Campus Server - VLAN 60

| Device | IP Address | Addressing Method |
|---|---|---|
| Campus Server | 192.168.60.10 | Static |

---

## 6. Project Planning Notes

- The campus network consists of two buildings.
- Both buildings will have wireless access points for the Guest Network.
- Both printers will belong to VLAN 100, even if they are located in different buildings.
- The Layer 3 Core Switch will provide inter-VLAN routing.
- The Edge Router will provide connectivity between the campus network and the ISP.
- DHCP configuration and other network services will be implemented in later phases.
- Physical connections and interface assignments will be documented during Phase 2.

---

## 7. Phase 1 Status

**Status: Completed**

The initial network planning and design have been completed, including the device inventory, VLAN plan, gateway assignments, and IP addressing table.

**Next Phase:** Phase 2 - Physical Deployment and Basic Configuration.
