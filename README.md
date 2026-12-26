# Virtual Cybersecurity Home Lab

## Overview

Hello! I developed a virtual cybersecurity home lab using Oracle VirtualBox to gain hands-on experience in network security, penetration testing, and security operations. 
The environment consists of pfSense for routing and firewall management, Kali Linux for attack simulations, Metasploitable 2 as a vulnerable target, and Wazuh for centralized 
security monitoring.

I conducted three controlled attack simulations against vulnerable versions of vsftpd, PostgreSQL, and Samba using Metasploit. Following exploitation, I configured remote syslog
forwarding, application-specific logging, and archive indexing to investigate security events through Wazuh.

This project allowed me to correlate exploitation-related PostgreSQL events, troubleshoot log collection and timestamp discrepancies, and identify monitoring limitations across 
different services.

## Project Documentation

- [Lab Overview and Architecture](Virtual-Home-Lab/README.md)
- [Virtual Machine, Network, and Wazuh Configuration](Virtual-Home-Lab/setup/)
- [Attack Simulations and SIEM Investigations](Virtual-Home-Lab/attacks/)

## Technologies Used

VirtualBox · pfSense · Kali Linux · Metasploitable 2 · Metasploit · Nmap · Wazuh · Linux · Syslog
