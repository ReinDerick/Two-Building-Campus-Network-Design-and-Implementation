# Phase 2 – Physical Deployment and Basic Configuration

## 1. Overview

This phase focuses on selecting, placing, organizing, and physically connecting network devices according to the approved Two-Building Campus Network design.

The deployment includes Building A, Building B, a central Layer 3 core switch, a server network, and an ISP simulation.

## 2. Device Deployment

The following devices were selected and placed in Cisco Packet Tracer:

- 2 Cisco 2911 Routers
- 1 Cisco 3560-24PS Multilayer Switch
- 3 Cisco 2960 Access Switches
- 2 Wireless Access Points
- 1 Campus Server
- 8 PCs
- 2 Printers

## 3. Physical Network Connections

### Router Connections

| Device A | Interface | Device B | Interface |
|---|---|---|---|
| ISP Router | G0/1 | Edge Router | G0/0 |
| Edge Router | G0/1 | Layer 3 Core Switch | G0/1 |

### Core Switch Connections

| Device A | Interface | Device B | Interface |
|---|---|---|---|
| Layer 3 Core Switch | Fa0/1 | Building A Switch | Fa0/2 |
| Layer 3 Core Switch | Fa0/2 | Building B Switch | Fa0/2 |
| Layer 3 Core Switch | Fa0/3 | Server Access Switch | Fa0/2 |

### Server Network

| Device A | Interface | Device B | Interface |
|---|---|---|---|
| Server Access Switch | Fa0/24 | Campus Server | Fa0 |

### Building A Connections

| Device A | Interface | Device B | Interface |
|---|---|---|---|
| Building A Switch | Fa0/20 | Printer0 | Fa0 |
| Building A Switch | Fa0/19 | Guest Access Point | Port0 |
| Building A Switch | Fa0/24 | PC0 | Fa0 |
| Building A Switch | Fa0/23 | PC1 | Fa0 |
| Building A Switch | Fa0/22 | PC2 | Fa0 |
| Building A Switch | Fa0/21 | PC3 | Fa0 |

### Building B Connections

| Device A | Interface | Device B | Interface |
|---|---|---|---|
| Building B Switch | Fa0/20 | Printer1 | Fa0 |
| Building B Switch | Fa0/19 | Guest Access Point | Port0 |
| Building B Switch | Fa0/24 | PC4 | Fa0 |
| Building B Switch | Fa0/23 | PC5 | Fa0 |
| Building B Switch | Fa0/22 | PC6 | Fa0 |
| Building B Switch | Fa0/21 | PC7 | Fa0 |

## 4. Cable Selection

Copper Straight-Through cables were used for all planned Ethernet connections.

## 5. Phase Status

**Completed:**
- Device selection and deployment.
- Physical topology organization.
- Connection and interface planning.
- Physical cabling between network devices.

**Pending:**
- Basic device configuration.
- Physical connectivity and interface verification.
- Final project saving and topology documentation.

## 6. Next Steps

- Task 2.5 – Basic Device Settings.
- Task 2.6 – Verify Physical Connectivity and Interface Status.
- Task 2.7 – Save Packet Tracer Project and Document Topology.
