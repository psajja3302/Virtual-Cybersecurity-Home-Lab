# Wazuh Logging Configuration

## Overview

I configured Wazuh to centrally collect system and authentication logs from Metasploitable 2 using remote syslog. I also enabled archive indexing so that raw events could be investigated directly in the Wazuh dashboard, including events that did not trigger security alerts.

| Component | Configuration |
| --- | --- |
| Wazuh server | 192.168.67.69 (v4.13.1) |
| Metasploitable 2 | 192.168.67.68 |
| Transport | UDP 514 |
| Logging daemon | syslogd |
| Collection method | Remote syslog without an endpoint agent |

## 1. Configure Wazuh to Receive Syslog

On the Wazuh server, back up and edit the manager configuration:

```bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
sudo nano /var/ossec/etc/ossec.conf
```

Add the following block inside the existing `<ossec_config>` element. Retain the existing secure TCP 1514 listener.

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.67.68/32</allowed-ips>
  <local_ip>192.168.67.69</local_ip>
</remote>
```

Restart the manager and verify that `wazuh-remoted` is listening on UDP 514:

```bash
sudo systemctl restart wazuh-manager
sudo ss -lunp | grep ':514'
```

## 2. Configure Metasploitable Log Forwarding

Metasploitable 2 uses the legacy `syslogd` daemon. Back up and edit its configuration:

```bash
sudo cp /etc/syslog.conf /etc/syslog.conf.bak
sudo nano /etc/syslog.conf
```

Append the following line, retaining the existing local logging rules:

```text
*.*     @192.168.67.69
```

Restart the logging daemon:

```bash
sudo /etc/init.d/sysklogd restart
```

This forwards syslog-generated messages to Wazuh over UDP. It does not collect every local application log file or capture network packets.

## 3. Verify Log Transmission

On Wazuh, monitor incoming syslog traffic:

```bash
sudo tcpdump -ni eth0 -A 'udp port 514'
```

On Metasploitable, generate a test message:

```bash
logger -p auth.notice "HOME_LAB_SYSLOG_TEST"
```

I successfully verified that the test message was transmitted to Wazuh. Stop the packet capture with `Ctrl+C` after verification.

## 4. Enable Raw Event Archiving

In `/var/ossec/etc/ossec.conf`, set the following option inside the existing `<global>` block:

```xml
<logall_json>yes</logall_json>
```

Restart the manager:

```bash
sudo systemctl restart wazuh-manager
```

Raw events are stored in `/var/ossec/logs/archives/archives.json`. This allows Wazuh to retain received events even when no detection rule generates an alert.

## 5. Enable Filebeat Archive Indexing

Back up and edit the Filebeat configuration on Wazuh:

```bash
sudo cp /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.bak
sudo nano /etc/filebeat/filebeat.yml
```

Update the existing Wazuh module configuration:

```yaml
filebeat.modules:
  - module: wazuh
    alerts:
      enabled: true
    archives:
      enabled: true
```

Validate the configuration and restart Filebeat:

```bash
sudo filebeat test config
sudo systemctl restart filebeat
sudo systemctl status filebeat
```

The configuration test returned `Config OK`, and Filebeat was confirmed to be active and running.

## 6. Configure the Wazuh Dashboard

1. Navigate to **Dashboard Management > Index Patterns**.
2. Create an index pattern named `wazuh-archives-*`.
3. Select `timestamp` as the time field and create the pattern.
4. Open **Discover** and select `wazuh-archives-*` from the index pattern dropdown.

| Index pattern | Purpose |
| --- | --- |
| `wazuh-alerts-*` | Events that generate security alerts |
| `wazuh-archives-*` | Raw collected events, including non-alerting events |

## 7. Validate and Investigate Logs

I verified the logging pipeline by generating a test syslog message and performing a sudo authentication test on Metasploitable. The dashboard displayed the test message, authentication failures, sudo command activity, and PAM session events. Approximately 600 archived events were visible after archive indexing was enabled.

For investigations, I used Discover with a restricted time range and the `full_log` column to inspect original messages. Searching for `HOME_LAB_SYSLOG_TEST` or `authentication failure` provides a starting point for locating the verified test events.

Raw archives also contain routine Wazuh server and dashboard activity. An IP address or generic keyword alone can match unrelated events, so I distinguish relevant host events from background activity using the event contents and source fields. I use Threat Hunting to review rule-generated alerts separately.

## Results and Limitations

The completed pipeline successfully collects and indexes Metasploitable system and authentication events:

**Metasploitable → Syslog → Wazuh Manager → Filebeat → Wazuh Indexer → Dashboard**

This configuration provides centralized host log visibility, not comprehensive network monitoring. Archive indexing increases storage usage and does not automatically eliminate unrelated events. UDP syslog is unencrypted and is used here within the controlled lab network. The configured IP addresses must remain consistent with the listener and forwarding settings.

## Reference

- [Wazuh documentation — Event logging](https://documentation.wazuh.com/current/user-manual/manager/event-logging.html)
