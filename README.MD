# Enterprise VLAN Segmentation with ROAS (Router-on-a-Stick)

## Overview

This enterprise network project demonstrates VLAN segmentation using a Router-on-a-Stick (ROAS) design, along with basic network security hardening and service configuration.

---

## Network Topology

- 1 Router (R1)
- 1 Core Switch
- 2 Access Switches
- 8 PCs
- 1 Printer
- 5 VLANs

![Network Topology](images/topology.png)

---

## Subnetting Plan

| VLAN | Name       | Subnet          | Mask          | Gateway      | Purpose           | Addressing |
| ---- | ---------- | --------------- | ------------- | ------------ | ----------------- | ---------- |
| 10   | Admin      | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | Admin PCs         | DHCP       |
| 20   | Sales      | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | Sales PCs         | DHCP       |
| 30   | HR         | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | HR/Finance PCs    | DHCP       |
| 40   | Printers   | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | Shared printer    | Static     |
| 99   | Management | 192.168.99.0/24 | 255.255.255.0 | 192.168.99.1 | Switch Management | Static     |

---

## Device Addressing Table

| Device   | Interface | VLAN | IP Address    | Notes              |
| -------- | --------- | ---- | ------------- | ------------------ |
| R1       | G0/1.10   | 10   | 192.168.10.1  | Admin Gateway      |
| R1       | G0/1.20   | 20   | 192.168.20.1  | Sales Gateway      |
| R1       | G0/1.30   | 30   | 192.168.30.1  | HR Gateway         |
| R1       | G0/1.40   | 40   | 192.168.40.1  | Printer Gateway    |
| R1       | G0/1.99   | 99   | 192.168.99.1  | Management Gateway |
| Core-SW  | VLAN 99   | 99   | 192.168.99.2  | Switch Management  |
| Acc-SW1  | VLAN 99   | 99   | 192.168.99.3  | Switch Management  |
| Acc-SW2  | VLAN 99   | 99   | 192.168.99.4  | Switch Management  |
| Printer1 | NIC       | 40   | 192.168.40.10 | Static IP          |

---

## VLAN Configuration

This section verifies VLAN creation and correct port assignment for each department using `show vlan brief`.

![VLAN Table](images/acc-sw1-show-vlan-brief.png)
![VLAN Table SW2](images/acc-sw2-show-vlan-brief.png)

## Inter-VLAN Routing (ROAS)

Router-on-a-Stick (ROAS) is implemented using subinterfaces on `GigabitEthernet0/1`.

Each VLAN is mapped to a dedicated subinterface with 802.1Q encapsulation, enabling the router to perform inter-VLAN routing.

All subinterfaces are operational (up/up), confirming successful trunking and VLAN tagging.

![ROAS Configuration](images/r1-roas-config-and-interfaces.png)

---

## DHCP Configuration

DHCP is configured on the router for dynamic address allocation across VLANs.

- Address pools are defined per VLAN
- Default gateways correspond to subinterface IPs
- Reserved address ranges are excluded for infrastructure and static devices

![DHCP Pools](images/r1-dhcp-pool.png)
![DHCP Running Config](images/r1-running-config-dhcp.png)
![DHCP Bindings](images/r1-dhcp-binding.png)

---

## Configuration Highlights

- All unused switch ports are administratively shut down to reduce attack surface
- Trunk links are configured with explicit VLAN allowance
- Management VLAN (99) is used for device administration

![Access Switch Trunk](images/acc-sw1-interfaces-trunk.png)
![Core Switch Trunks](images/core-sw-interfaces-trunk.png)
![Interfaces Status SW1](images/acc-sw1-interfaces-status.png)
![Interfaces Status SW2](images/acc-sw2-ip-interface-brief.png)

---

## Verification

Connectivity was successfully verified using:

- `ipconfig` on end devices
- `ping` tests within VLANs
- `ping` tests across VLANs

This confirms proper Layer 2 segmentation and Layer 3 routing.

![Same VLAN Ping](images/admin-pc1-same-vlan-ping.png)
![Inter-VLAN Ping](images/admin-pc2-other-vlan-ping.png)
![DHCP Verification](images/admin-pc2-dhcp-verification.png)

---

## Security Hardening

- SSH is enabled for secure remote access
- Telnet is disabled (`transport input ssh`)
- Local user authentication is enforced (`login local`)
- All VTY lines (0–15) are consistently configured
- Idle sessions are automatically terminated (`exec-timeout`)
- Brute-force protection is implemented on the router using:

'login block-for 60 attempts 3 within 30'

> Note: This feature is not supported on Layer 2 switches in Packet Tracer, so SSH security is enforced using authentication and transport restrictions.

![VTY Config R1](images/r1-line-vty-config.png)
![VTY Config SW2](images/acc-sw2-vty-line-config.png)
![User Access](images/acc-sw1-user-access.png)

## Key Takeaways

- Implemented VLAN segmentation for departmental isolation
- Configured trunking to allow VLAN communication across switches
- Implemented Router-on-a-Stick (ROAS) for inter-VLAN routing
- Deployed DHCP services for dynamic IP management
- Applied basic network security hardening techniques
- Verified end-to-end connectivity across the network

---

## Author

Anna Marakasova
