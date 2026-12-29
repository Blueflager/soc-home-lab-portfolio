
# Lab 1: SIEM Log Ingestion & Failed Login Detection (Wazuh + Sysmon)

## Objective
Verify active endpoint monitoring on `Win11-Client` (`192.168.71.131`), deploy Microsoft Sysmon for granular process/network telemetry, forward Sysmon events to `Wazuh-Server` (`192.168.71.129`), and detect simulated failed Windows logon attempts (Event ID `4625`).

## Environment
* **SIEM Manager:** `Wazuh-Server` (Ubuntu 24.04.5 LTS, `192.168.71.129`, Wazuh `v4.14.11`)
* **Monitored Endpoint:** `Win11-Client` (Windows 11, `192.168.71.131`, Wazuh Agent ID `001`)
* **Telemetry Tool:** Microsoft Sysmon `v15.31` with SwiftOnSecurity `sysmonconfig-export.xml`

## Configuration Steps
1. Verified `WazuhSvc` was running on `Win11-Client` and showing **Active** in the Wazuh dashboard.

![Verify Wazuh Agent on Win11-Client](Verify%20the%20Wazuh%20agent%20on%20Win11-Client.png)

2. Installed Sysmon (`Sysmon64.exe -accepteula -i sysmonconfig-export.xml`) and confirmed the `SysmonDrv` driver started.
3. Added the Sysmon operational event channel to `C:\Program Files (x86)\ossec-agent\ossec.conf`:
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
