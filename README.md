# 🏢 Office Network Simulation — Cisco Packet Tracer

A fully configured office network simulation designed in **Cisco Packet Tracer 9.0**, spanning three departments with enterprise-grade services including VLANs, DHCP, DNS, SSH, and ACLs.

---

## 📡 Network Topology

The network follows a **hierarchical star topology**:

```
                        [Router1]
                       /    |    \
                      /     |     \
               [SW-Admin] [SW-Sales] [SW-IT]
                  |            |         |
               PCs/Printers  PCs/Printers  PCs/Printers/Server
```

- **1x Cisco 2811 Router** — central routing and inter-VLAN routing
- **3x Cisco 2960 Switches** — one per department
- **PCs, Printers, and a Server** — end devices per department

---

## 🗂️ Department & IP Addressing

| Department | VLAN | Network | Gateway |
|---|---|---|---|
| Admin | VLAN 10 | 192.168.1.0/26 | 192.168.1.1 |
| Sales | VLAN 20 | 192.168.1.64/26 | 192.168.1.65 |
| IT | VLAN 30 | 192.168.1.128/26 | 192.168.1.129 |

> Server0 (DHCP/DNS) is hosted in the IT department at `192.168.1.134`

---

## ⚙️ Services Configured

### ✅ DHCP
- Centralized DHCP server hosted on **Server0** in the IT department
- `ip helper-address` configured on Admin and Sales router interfaces to forward DHCP broadcasts to Server0
- All PCs receive IP addresses, subnet masks, gateways, and DNS automatically

### ✅ DNS
- Internal DNS service running on **Server0**
- A records configured for internal domain name resolution
- All PCs point to Server0 (`192.168.1.134`) as their DNS server

### ✅ VLANs
- Three VLANs configured across all switches:
  - **VLAN 10** — Admin
  - **VLAN 20** — Sales
  - **VLAN 30** — IT
- Inter-VLAN routing handled by the central router (separate physical interfaces per department)

### ✅ SSH
- SSH v2 enabled on Router1 and all switches
- VTY lines configured with `transport input ssh` for secure remote access
- Telnet disabled across all network devices

### ✅ ACL (Access Control Lists)
- Extended ACLs configured on Router1
- Controls inter-department traffic based on security policy
- Applied to router interfaces (inbound/outbound) as required

---

## 🔧 Key Configuration Snippets

### DHCP Helper Address (Router)
```
interface GigabitEthernet0/0
 ip helper-address 192.168.1.134

interface GigabitEthernet0/1
 ip helper-address 192.168.1.134
```

### SSH Configuration (Router/Switch)
```
ip domain-name office.local
crypto key generate rsa
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
```

### VLAN Assignment (Switch)
```
interface fa0/1
 switchport mode access
 switchport access vlan 10
```

---

## 📁 Files

| File | Description |
|---|---|
| `Office.pkt` | Cisco Packet Tracer project file |
| `topology.png` | Network topology screenshot |

---

## 💡 What I Learned

- Designing and implementing a hierarchical office network from scratch
- Configuring inter-VLAN routing using separate router interfaces
- Setting up centralized DHCP with IP helper addresses for cross-department support
- Implementing internal DNS for local name resolution
- Securing remote access with SSH v2 and disabling Telnet
- Writing and applying ACLs to control inter-department traffic
- Troubleshooting connectivity issues using `ping`, `show` commands, and Packet Tracer simulation mode

---

## 🛠️ Tools Used

- **Cisco Packet Tracer 9.0**
- **Cisco IOS CLI**

---

## 👤 Author

> Bill

---

*Built as part of a networking portfolio project.*
