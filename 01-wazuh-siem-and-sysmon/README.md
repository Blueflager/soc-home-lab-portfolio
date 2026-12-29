- [x] **Lab 1:** [SIEM & Log Analysis (Wazuh + Sysmon)](01-wazuh-siem-and-sysmon/README.md)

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
```

4. Restarted `WazuhSvc` and confirmed Sysmon events arrived in Wazuh Threat Hunting (`30 hits` over 15 minutes).

## Investigation & Evidence

### 1. Sysmon Telemetry Verification
Query used in Wazuh Threat Hunting (**Events**):

```text
data.win.system.channel:"Microsoft-Windows-Sysmon/Operational"
```

* **Result:** 30 hits received from `Win11-Client`, including Rule `92031` (Level 3 — *Discovery activity executed*) and Rule `92205` (Level 9 — *PowerShell process created an executable file*).

![Sysmon Discovery Activity Executed](Discovery%20activity%20executed.png)

### 2. Failed Logon Detection (Event ID `4625`)
Triggered 5 consecutive wrong-password attempts on `Win11-Client`, confirmed the event in **Windows Event Viewer**, and queried Wazuh:

```text
data.win.system.eventID:4625
```

* **Result:** **5 hits** recorded between `Dec 29, 2026 @ 04:29:18.067` and `04:29:54.247`
* **Rule Triggered:** `60122` (Level `5`) — *Logon Failure - Unknown user or bad password*
* **Event Breakdown:** Windows Event ID `4625` confirmed `Audit Failure` with interactive logon type (`2`) from localhost (`127.0.0.1`).

![Event ID 4625 in Windows Event Viewer](Find%20Event%20ID%204625%20in%20Windows%20Event%20Viewer%2002.png)

![Failed Login 4625 Alerts in Wazuh](failed%20login%20(4625)%20event.png)

## Mitigation & SOC Takeaways
* **Threshold Alerting:** A single `4625` event is typically a typo, while bursts like 5 attempts in under a minute warrant correlation with source IP and account lockout policies.
* **Hardening:** Enforce account lockout thresholds, strong passwords, and MFA where applicable; review `Logon Type 3` (network) and `10` (RDP) failures separately from local console (`Type 2`) attempts.
