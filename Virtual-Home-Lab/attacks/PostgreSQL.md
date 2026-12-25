# PostgreSQL Exploitation and SIEM Investigation

## Overview

On December 25, 2026, I conducted a controlled attack simulation against PostgreSQL 8.3.1 on Metasploitable 2. My objective was to obtain remote access and investigate the 
resulting activity through Wazuh.

## Lab Environment

| Machine | IP Address | Role |
| --- | --- | --- |
| Kali Linux | `192.168.67.67` | Attacking machine |
| Metasploitable 2 | `192.168.67.68` | Vulnerable target |
| Wazuh | `192.168.67.69` | SIEM |

## Attack Process

### 1. Select the Exploit

I selected the PostgreSQL payload module in Metasploit. The framework displayed its configured Linux x86 Meterpreter reverse TCP payload.

<img width="607" height="88" alt="image" src="https://github.com/user-attachments/assets/9638a897-8e49-43ad-9b21-b39d2478c5ea" />


### 2. Configure the Hosts and Establish a Session

I configured Metasploitable as the remote host and Kali as the local host for the reverse connection. Metasploit identified PostgreSQL 8.3.1 on TCP port 5432 and reported a 
successful Meterpreter session at 5:10:22 PM EST.

I opened a shell and ran `whoami`, which returned `postgres`. This confirmed access under the database service account, rather than root privileges.

<img width="961" height="242" alt="image" src="https://github.com/user-attachments/assets/9c529b8f-8fcd-435d-8e4e-59ee8089ff85" />

### 3. Explore the Meterpreter Session

I returned to Meterpreter and used `ls` to examine the PostgreSQL data directory (`/var/lib/postgresql/8.3/main`). The output showed database directories and 
configuration-related files.

<img width="615" height="335" alt="image" src="https://github.com/user-attachments/assets/7f50c6eb-9ead-45b2-a006-ed8c8ea1d72b" />

I also reviewed the help menu to understand the available functionality, including file management and system interaction. The menu displayed camera, microphone and audio 
commands, but I did not demonstrate use of these features.

<img width="716" height="831" alt="image" src="https://github.com/user-attachments/assets/eaa9aeb3-7d8b-4122-a0d5-6782a8c89342" />

### 4. Verify Target Information

I used `sysinfo` to verify the remote system. The output identified `metasploitable.localdomain`, Ubuntu 8.04, kernel 2.6.24-16-server and i686 architecture.

<img width="435" height="127" alt="image" src="https://github.com/user-attachments/assets/e35477f6-5d51-413e-97c8-adeac4a696fe" />


## Wazuh Log Investigation

### 1. Initial Investigation

I initially examined `wazuh-statistics-*`. These records represented Wazuh processing statistics, not the attack payload. Searches in the archives did not initially return the 
PostgreSQL evidence I was looking for.

<img width="1343" height="742" alt="image" src="https://github.com/user-attachments/assets/eec44c67-fe0b-45b5-adc5-562ec22013ca" />

I examined the local PostgreSQL logs and identified an incompatible shared library error, a temporary database function statement and an unexpected connection termination. 
The library name matched the original Metasploit output, although the clocks were not synchronized at the time.

<img width="721" height="321" alt="image" src="https://github.com/user-attachments/assets/93eca857-3543-4dd6-8c5e-b9b7c102166e" />

### 2. Address Logging and Timestamp Gaps

I enabled PostgreSQL syslog integration and connection/disconnection logging. I verified that PostgreSQL startup and local connection events appeared in both its dedicated 
log and syslog.

I also identified that Metasploitable's clock was approximately 3 hours and 33 minutes behind Kali and Wazuh. 
I corrected the clock and confirmed that a test syslog message appeared in Wazuh. Configuration details belong in [Wazuh Configuration](../setup/wazuh-configuration.md).

<img width="1023" height="872" alt="image" src="https://github.com/user-attachments/assets/b6ba703e-3d60-4123-9067-b4c40c8476cb" />

### 3. Validate Attack Telemetry

After correcting the logging and timestamp issues, I repeated the simulation and investigated `wazuh-archives-*`. The following events were recorded by PostgreSQL at 5:52:32 PM EST and appeared in Wazuh at approximately 5:52:34 PM.

<img width="1589" height="257" alt="image" src="https://github.com/user-attachments/assets/d857e3a7-e4f4-4035-97d7-21b7013799b2" />

<img width="1591" height="316" alt="image" src="https://github.com/user-attachments/assets/748c6ba3-d2c6-434b-acfd-d4fa20cde563" />


| Observed evidence | Finding |
| --- | --- |
| `connection received: host=192.168.67.67` | Connection originated from Kali. |
| `connection authorized: user=postgres database=postgres` | Database authentication succeeded. |
| Temporary function creation statement and external shared library reference | Activity consistent with the exploitation attempt. |
| `incompatible library` / `missing magic block` | PostgreSQL reported a library loading error. |
| `unexpected EOF on client connection` | Database connection terminated unexpectedly. |
| `location: 192.168.67.68` | Identifies the forwarding target as Metasploitable. |

Wazuh matched rule **1002**, level **2**, with the description “Unknown problem somewhere in the system.” This was a generic error rule match in the archives, 
not a dedicated PostgreSQL exploit alert.

## Results

The original simulation successfully established a Meterpreter session under the `postgres` account. After improving logging and correcting clock synchronization, I was able 
to correlate a subsequent simulation with database connection and exploitation-related events in Wazuh.

The SIEM evidence demonstrates visibility into the exploitation attempt, but does not independently prove successful shell access or capture the complete network payload. 
Successful remote access was verified separately through the original Metasploit screenshots. No custom detection rule or privilege escalation was demonstrated. If I were to 
create a custom rule, I would filter using "missing magic block" due to the improbability of it occuring in a real production environment.
