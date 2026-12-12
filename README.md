# Cost-Optimized Software House Network (Cisco Packet Tracer)

A two-floor **Software House Enterprise LAN** designed and implemented in **Cisco Packet Tracer**, focused on **cost optimization**, **VLAN segmentation**, **automated IP management**, and **role-based network security**.

![Software House Network Topology](topology.png)

## Key Features
- **Cost-Optimized Hardware:** Only **1 Core Router (`Cisco 2911`)**, **2 Layer-2 Switches (`Cisco 2960-24TT`)**, and **1 All-in-One Server (`Server-Main`)** serving 5 departments across 2 floors.
- **VLAN Segmentation & 802.1Q Trunking:** 5 logically isolated VLANs connected over IEEE 802.1Q trunk links.
- **Inter-VLAN Routing (Router-on-a-Stick):** Single physical router interface (`Gig0/0`) divided into 5 virtual subinterfaces (`Gig0/0.10` – `Gig0/0.50`).
- **Dedicated DHCP Server + DHCP Relay (`ip helper-address`):** Automatic IP allocation for all 18 PCs from `Server-Main` (`192.168.10.2`), with `.1–.10` reserved for Gateways, Server, and Printers.
- **Extended ACL Security (`RESTRICT_DEPT`):**
  - **Admin (VLAN 10):** Full access to all departments and `Server-Main`.
  - **HR, Development, Designer, Testing (VLANs 20–50):** Full intra-VLAN communication; blocked from initiating cross-VLAN traffic or accessing Admin/Server.

## VLAN & IP Addressing Plan

| Floor | Department | VLAN ID | Subnet | Default Gateway | Switch & Ports | Devices |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **Basement** | Admin + Server | `10` | `192.168.10.0/24` | `192.168.10.1` | `Basement-Switch` (`Fa0/1–10`) | 1 Server (`.2`), 2 PCs (DHCP), 1 Printer (`.5`) |
| **Basement** | HR | `20` | `192.168.20.0/24` | `192.168.20.1` | `Basement-Switch` (`Fa0/11–20`) | 2 PCs (DHCP), 1 Printer (`.5`) |
| **1st Floor** | Development | `30` | `192.168.30.0/24` | `192.168.30.1` | `Floor1-Switch` (`Fa0/1–7`) | 6 PCs (DHCP) |
| **1st Floor** | Designer | `40` | `192.168.40.0/24` | `192.168.40.1` | `Floor1-Switch` (`Fa0/8–14`) | 3 PCs (DHCP) |
| **1st Floor** | Testing / QA | `50` | `192.168.50.0/24` | `192.168.50.1` | `Floor1-Switch` (`Fa0/15–21`) | 5 PCs (DHCP) |

## Repository Contents
- `CN_Project.pkt` — Cisco Packet Tracer simulation file
- `topology.png` — Network topology diagram
- `1_Project_Proposal.pdf` — Academic project proposal

## How to Run
1. Open `CN_Project.pkt` in **Cisco Packet Tracer**.
2. Wait for all switch/router link lights to turn green (or click **Fast Forward Time**).
3. Test connectivity:
   - **Admin-PC1** $\rightarrow$ ping any PC in HR, Dev, Designer, Testing, or `Server-Main` (**Success**).
   - **Dev-PC1** $\rightarrow$ ping `Dev-PC2` (**Success**).
   - **Dev-PC1** $\rightarrow$ ping Testing, HR, Admin, or `Server-Main` (**Blocked by ACL**).
