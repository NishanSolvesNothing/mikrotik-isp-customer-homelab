# MikroTik ISP-to-Customer Network Homelab

A simulated ISP-to-customer network infrastructure built using **MikroTik RouterOS and VMware Workstation Pro**. This project demonstrates practical network configuration, routing, DHCP, NAT, firewalling, virtualization, and connectivity troubleshooting.

## Project Overview

The lab simulates a simplified ISP network providing connectivity to a customer network. It uses two virtual MikroTik routers:

- **MikroTik-ISP:** Receives upstream connectivity from a physical NETGEAR home router, provides DHCP connectivity to the customer router, and performs NAT.
- **MikroTik-Customer:** Receives its WAN configuration from the ISP router, provides DHCP services to customer devices, performs NAT, and enforces firewall policies.

Windows 10 and Kali Linux are connected to the customer LAN.

## Network Topology

![Network Topology](diagrams/network-topology.png)

Traffic follows this path:

**`Windows 10 / Kali Linux → MikroTik-Customer → MikroTik-ISP → NETGEAR Home Router → Internet`**

## IP Addressing

| Device | Interface / Role | IP Address |
|---|---|---|
| NETGEAR Home Router | LAN | `192.168.0.1/24` |
| MikroTik-ISP | WAN | `192.168.0.104/24` |
| MikroTik-ISP | Transit | `10.10.10.1/30` |
| MikroTik-Customer | WAN | `10.10.10.2/30` |
| MikroTik-Customer | LAN | `192.168.100.1/24` |
| Windows 10 | Customer client | `192.168.100.200/24` |
| Kali Linux | Customer client | `192.168.100.199/24` |

The ISP WAN, customer WAN, and customer client addresses are assigned through DHCP.

## Technologies Used

- VMware Workstation Pro 26H1u1
- MikroTik RouterOS 7.25.2 (Stable), x86
- Windows 11 (host operating system)
- Windows 10 (customer client)
- Kali Linux (customer client)
- RouterOS CLI and WinBox

## Implementation

The lab includes:

- VMware virtual network configuration using VMnet0, VMnet2, and VMnet3.
- Two virtual MikroTik RouterOS routers.
- WAN and LAN interface configuration.
- DHCP client, DHCP server, and address pool configuration.
- Default routing and DNS configuration.
- Source NAT (masquerading) on both routers, resulting in double NAT.
- Stateful firewall rules on the customer router.
- RouterOS configuration export and import for lab recovery.

## Verification

Connectivity and configuration were tested from the routers and client machines. The tests included:

- WAN address assignment through DHCP.
- Transit connectivity between the two routers.
- Customer LAN address assignment through DHCP.
- Gateway and external IP reachability.
- DNS resolution and HTTPS connectivity.
- Windows 10 and Kali Linux internet connectivity.
- Firewall and NAT configuration inspection.

The documented connectivity tests completed successfully.

## Repository Contents

| Directory / File | Description |
|---|---|
| `documentation/` | Detailed project report in PDF and DOCX formats |
| `diagrams/` | Network topology diagrams |
| `screenshots/isp/` | ISP router configuration and verification screenshots |
| `screenshots/customer/` | Customer router, firewall, DHCP, and client testing screenshots |
| `screenshots/vmware/` | VMware virtual network configuration screenshots |

Both CLI and WinBox screenshots are included where applicable.

## Security Considerations and Limitations

This is an educational homelab, not a production ISP deployment.

- The customer router uses stateful firewall rules and a default-deny policy for unmatched forwarded traffic.
- LAN management access is broad and should be restricted further.
- The ISP router's firewall policy requires separate review.
- Windows and Kali Linux are not separated using VLANs.
- No IDS/IPS, centralized logging, or network monitoring platform has been deployed.
- The lab uses a RouterOS 24-hour trial license and remains subject to MikroTik's licensing terms.
- Double NAT may complicate inbound connections, port forwarding, and some VPN applications.

## Future Improvements

Potential extensions include VLANs, inter-VLAN routing, stricter firewall policies, WireGuard VPN, static routing, network monitoring with Zabbix or LibreNMS, packet analysis, IDS/IPS, and centralized logging.

## Detailed Documentation

For the complete setup procedure, configuration commands, explanations, troubleshooting notes, and verification evidence, see the files in the [`documentation/`](documentation/) directory.

## License

Original documentation, diagrams, and screenshots created for this project are licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You may share and adapt these materials, including for commercial purposes, provided appropriate attribution is given and changes are indicated.

This license does not grant rights to third-party software, trademarks, or other materials that are not owned by the project author. MikroTik RouterOS and other third-party products remain subject to their respective licenses and terms.

See the [`LICENSE`](LICENSE) file for the full license terms.

---

**Disclaimer:** This project is intended for educational purposes and authorized lab testing only. It is not a production-ready ISP network configuration.
