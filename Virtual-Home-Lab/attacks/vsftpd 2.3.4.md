# vsftpd 2.3.4 Backdoor Exploitation

## Overview

The objective of this attack simulation was to exploit a vulnerable version of vsftpd (2.3.4) running on Metasploitable 2 and obtain a remote command shell from Kali Linux. The attack was conducted within my virtual home lab using Metasploit Framework on December 25, 2026.

## Lab Environment

| Machine | IP Address | Role |
| --- | --- | --- |
| Kali Linux | `192.168.67.67` | Attacking machine |
| Metasploitable 2 | `192.168.67.68` | Vulnerable target |

## Attack Process

### 1. Test Network Connectivity

From the Kali Linux terminal, I pinged the Metasploitable 2 machine to verify that the target was reachable before attempting exploitation.

```bash
ping 192.168.67.68
```

### 2. Launch Metasploit and Select the Exploit

I launched the Metasploit Framework using `msfconsole` and selected the vsftpd 2.3.4 backdoor exploit module. Metasploit automatically selected its default command interaction payload.

<img width="487" height="61" alt="image" src="https://github.com/user-attachments/assets/1357fff9-842e-470e-8a9c-4782560579d0" />

### 3. Configure the Target and Execute the Exploit

Within Metasploit, I configured the remote host (RHOST) to point to the Metasploitable 2 machine and executed the selected module.

The output identified the FTP service on TCP port 21 as vsFTPd 2.3.4, reported that the backdoor service had spawned, and confirmed that a command shell session had been opened.

### 4. Verify Successful Exploitation

After obtaining the command shell, I ran the following commands to verify the identity of the user and the machine I had accessed:

```bash
whoami
ip a
```

- `whoami` returned `root`, confirming that the shell was running with root privileges.
- `ip a` displayed the target's IP address, `192.168.67.68/24`, confirming that the commands were being executed on Metasploitable 2 rather than Kali Linux.

<img width="906" height="428" alt="image" src="https://github.com/user-attachments/assets/2a18e552-a53e-4e97-a73c-be9f0389c542" />

## Results

The attack successfully resulted in a remote command shell with root privileges on Metasploitable 2. This demonstrated that the vulnerable FTP service could be exploited to gain remote command execution with administrative privileges in the controlled lab environment.

## Wazuh Log Analysis

Following successful exploitation, I investigated the collected logs through the Wazuh dashboard using the `wazuh-archives-*` index pattern.

I searched for activity associated with the Kali Linux machine (`192.168.67.67`) and examined the available logs to identify potential indicators of exploitation.

### Findings

- Identified FTP connections originating from the Kali Linux machine in Metasploitable's local vsftpd logs.
- Verified that system and authentication logs from Metasploitable were successfully collected by Wazuh.
- Observed events containing the Kali Linux IP address in Wazuh, although some were associated with dashboard activity rather than FTP exploitation. Timestamps correlated with the attack.
- Could not conclusively identify the backdoor trigger, payload, or resulting root shell within the collected Wazuh logs.

<img width="616" height="33" alt="image" src="https://github.com/user-attachments/assets/cb3c9a3d-918d-494e-937e-0b830e331583" />

<img width="1479" height="200" alt="image" src="https://github.com/user-attachments/assets/8b08b945-d276-48e1-90af-57a9539e2cfb" />


### Detection Limitations

Although the exploitation was successful, the existing syslog-based monitoring configuration provided limited visibility into the attack. A source IP address alone was insufficient to distinguish malicious activity from legitimate connections.

This investigation demonstrated the importance of correlating multiple indicators and distinguishing relevant security events from routine system activity.

For details regarding the logging infrastructure, refer to [Wazuh Configuration](../setup/wazuh-configuration.md).
