# pfSense and network configuration

## Interfaces and addressing

Create a FreeBSD 64-bit VM with 2 GB RAM and 8–16 GB storage. Configure adapter 1 as NAT and adapter 2 as Internal Network (`labnet`). Install pfSense Community Edition, remove the installer media after installation, and verify the WAN/LAN interface assignments. The notes identify `em0` and `em1`, with `em1` assigned to LAN.

Configure the LAN interface with `192.168.67.1/24` and enable DHCP with the range `192.168.67.67` through `192.168.67.100`. No upstream LAN gateway or IPv6 address was configured in the documented setup. Set the hostname to `homelabrouter` and domain to `homelab.arpa`.

## Firewall configuration

The original outbound restriction was configured at the top of Firewall > Rules > LAN:

| Field | Value |
|---|---|
| Action | Block |
| Protocol | Any |
| Source | LAN subnets |
| Destination | Any |
| Purpose | Restrict routed outbound traffic from the lab |

Apply changes and verify connectivity restrictions from Kali. The original checklist used a ping to `8.8.8.8`; a failed ping alone does not establish complete isolation. Verify other relevant outbound paths and firewall state before testing. The rule was later removed to restore internet access, so its historical presence does not establish current isolation.

## Management access

The original notes used HTTP for the web configurator. For a rebuilt lab, prefer HTTPS and unique administrator credentials. No historical passwords are reproduced here.
