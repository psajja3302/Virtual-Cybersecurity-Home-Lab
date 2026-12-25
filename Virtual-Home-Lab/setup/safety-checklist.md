# Pre-attack safety checklist

Adapted from the original lab notes. Complete these checks before each controlled attack simulation:

- [ ] Snapshot pfSense, Kali Linux, Metasploitable 2 and Wazuh.
- [ ] Verify the vulnerable VM is attached only to the intended internal network.
- [ ] Confirm pfSense restrictions prevent unintended access to external networks and the physical LAN.
- [ ] Disable shared folders and host-mounted drives on vulnerable VMs.
- [ ] Keep the Wazuh manager on a separate VM outside the attack target scope.
- [ ] Verify dashboard access from Kali Linux.

The checklist documents intended precautions, not a guarantee of containment or proof that every historical test satisfied them. Restrict testing to systems you own or are authorized to assess.
