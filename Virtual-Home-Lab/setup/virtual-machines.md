# Virtual machine setup

The original environment used Oracle VirtualBox. Enable hardware virtualization where applicable and obtain compatible images from the official sources linked in the main README. The documented configuration used 64-bit guest profiles; compatibility with other host architectures is not established.

| VM | Documented resources | Installation media | Network |
|---|---|---|---|
| Kali Linux | 2 GB RAM, 2 CPUs | Kali installer ISO | Internal Network: labnet |
| Metasploitable 2 | 2 GB RAM, 2 CPUs | Existing Metasploitable VMDK | Internal Network: labnet |
| pfSense CE | 2 GB RAM, 8–16 GB storage | pfSense installer ISO | NAT + Internal Network: labnet |
| Wazuh | Not recorded | Wazuh VM image | Internal Network: labnet |

## Kali Linux

Create a Linux VM using the Kali installer, configure the internal adapter, and complete the graphical installation. The original notes describe guided disk partitioning and installation of GRUB. Start pfSense before verifying the assigned address using `ip a`.

## Metasploitable 2

Create a Linux VM using the existing extracted VMDK rather than an installer ISO. Attach it only to the internal lab network. Verify its assigned address using `ip a`. The vulnerable web interface can be accessed from within the lab network.

## pfSense and Wazuh

See the dedicated configuration guides for these systems. Do not expose intentionally vulnerable machines directly to an untrusted network.
