# Wazuh configuration

Wazuh was deployed as a separate monitoring VM, rather than on the intentionally vulnerable target.

1. Obtain a compatible Wazuh virtual machine image using the official documentation.
2. Attach the VM network adapter to the VirtualBox internal network `labnet`.
3. Start pfSense to provide DHCP addressing.
4. Verify the assigned IPv4 address using `ip a`. The recorded address was `192.168.67.69/24`.
5. Access the dashboard from Kali Linux at `https://192.168.67.69` using the configured administrator credentials.

## Documentation scope

The surviving notes cover manager deployment, network connectivity and dashboard access. They do not establish the Wazuh version, agent enrollment, syslog forwarding configuration, custom rules or alert results. Those details are intentionally not reconstructed as completed work.
