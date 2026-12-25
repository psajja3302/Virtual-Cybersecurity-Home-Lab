# Virtual Cybersecurity Home Lab

## Overview

A personal cybersecurity lab built in Oracle VirtualBox to practice network security, controlled penetration testing, and centralized security monitoring. The environment combines pfSense for routing and firewall management, Kali Linux as the attack platform, Metasploitable 2 as an intentionally vulnerable target, and Wazuh as a dedicated SIEM virtual machine.

## Project highlights

- Configured four virtual machines and a dedicated internal IPv4 network.
- Configured pfSense WAN/LAN interfaces, DHCP addressing, and outbound traffic restrictions.
- Established a controlled environment for testing vulnerable services using Kali Linux.
- Set up a separate Wazuh manager and documented internal dashboard access.
- Documented pre-attack safety checks, VM snapshots, and host-sharing restrictions.

## System architecture

```mermaid
flowchart TD
    EXT[External network] -->|VirtualBox NAT| FW[pfSense CE - WAN/LAN]
    FW -->|LAN: 192.168.67.1/24| LAN[labnet - 192.168.67.0/24]
    LAN --- K[Kali Linux - 192.168.67.67]
    LAN --- M[Metasploitable 2 - 192.168.67.68]
    LAN --- W[Wazuh - 192.168.67.69]
```

All three endpoint VMs use the same VirtualBox internal network. pfSense has a separate NAT-facing WAN adapter and an internal LAN adapter. This topology separates the virtual lab from direct attachment to the physical LAN, but outbound connectivity depends on firewall configuration. Traffic between endpoints on the same subnet does not necessarily traverse pfSense.

## Network configuration

| Component | Role | IPv4 address |
|---|---|---|
| pfSense CE | Router, firewall, DHCP | `192.168.67.1/24` |
| Kali Linux | Attack platform | `192.168.67.67/24` |
| Metasploitable 2 | Vulnerable target | `192.168.67.68/24` |
| Wazuh | Security monitoring | `192.168.67.69/24` |

| Setting | Value |
|---|---|
| Internal network | `labnet` |
| Subnet | `192.168.67.0/24` |
| Default gateway | `192.168.67.1` |
| DHCP pool | `192.168.67.67–192.168.67.100` |
| Router hostname | `homelabrouter` |
| Internal domain | `homelab.arpa` |

Addresses are historical assignments from the setup notes, not confirmed static reservations.

## Security controls

The lab setup included an outbound blocking rule on pfSense, internal networking, and a pre-attack checklist covering snapshots, firewall verification, removal of shared folders and host-mounted drives, and separation of the monitoring VM from the attack target. The original notes record that the outbound blocking rule was later removed to restore internet connectivity; isolation must therefore be re-established and verified before testing.

## Security monitoring

Wazuh was configured as a separate VM on the internal network, with dashboard access from Kali Linux. This provides a foundation for centralized security monitoring and investigation. Endpoint log forwarding, custom detection rules, and historical alert evidence are not included in the surviving setup documentation.

## Attack simulations

The lab was used for tutorial-guided testing of the vulnerable vsftpd 2.3.4 service on Metasploitable 2. Original attack screenshots and alert outputs are not available in this repository. The tutorials are credited below; detailed attack and detection write-ups are deferred until supporting evidence can be recovered or the tests repeated.

## Technical documentation

- [Virtual machine setup](setup/virtual-machines.md)
- [pfSense and network configuration](setup/pfsense-configuration.md)
- [Wazuh setup](setup/wazuh-configuration.md)
- [Pre-attack safety checklist](setup/safety-checklist.md)

## Technologies

Oracle VirtualBox · pfSense CE · Kali Linux · Metasploitable 2 · Wazuh · IPv4 · DHCP · NAT · Firewall management

## References

- [VirtualBox downloads](https://www.virtualbox.org/wiki/Downloads)
- [Kali Linux downloads](https://www.kali.org/get-kali/)
- [Rapid7 Metasploitable](https://www.rapid7.com/products/metasploit/metasploitable/)
- [pfSense downloads](https://www.pfsense.org/download/)
- [Wazuh documentation](https://documentation.wazuh.com/)
- vsftpd tutorial references: [Video 1](https://www.youtube.com/watch?v=QHgoftzD_dI), [Video 2](https://www.youtube.com/watch?v=HdeMyKi2XCg)
