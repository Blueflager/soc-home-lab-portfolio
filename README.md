# SOC & Cybersecurity Home Lab Portfolio

A practical, isolated VMware Workstation home lab built to simulate real-world SOC analyst workflows—from SIEM log ingestion and File Integrity Monitoring to attack simulation, packet capture, and vulnerability remediation.

## Network Topology

![Home Lab Topology](topology.png)

* **Network:** VMware NAT (`VMnet8`) — `192.168.71.0/24`
* **Gateway:** `192.168.71.2`

| Host | OS | Interface & IP | Specs | Role |
| :--- | :--- | :--- | :--- | :--- |
| `Wazuh-Server` | Ubuntu 24.04.5 LTS | `ens33` — `192.168.71.129` | 4 GB RAM, 2 CPU, 50 GB SCSI | SIEM / Log Collection / Dashboard |
| `kali-linux` | Kali Linux 2025.3 | `eth0` — `192.168.71.130` | 2 GB RAM, 4 CPU, 80.1 GB SCSI | Red Team / Scanning / Traffic Analysis |
| `Win11-Client` | Windows 11 | `Ethernet0` — `192.168.71.131` | 4 GB RAM, 2 CPU, 64 GB NVMe | Monitored Endpoint (Wazuh Agent + Sysmon) |

## Practical Lab Simulations

- [x] **Lab 0:** Build isolated VMware NAT lab & Cisco Packet Tracer documentation
- [ ] **Lab 1:** [SIEM & Log Analysis (Wazuh + Sysmon)](01-wazuh-siem-and-sysmon/README.md)
- [ ] **Lab 2:** [Hashing & File Integrity Monitoring (FIM)](02-fim-and-hashing/README.md)
- [ ] **Lab 3:** [Controlled Brute-Force Attack & Detection](03-brute-force-simulation/README.md)
- [ ] **Lab 4:** [Network Traffic Analysis with Wireshark](04-network-traffic-analysis/README.md)
- [ ] **Lab 5:** [Vulnerability Assessment (Nmap & Greenbone/Nessus)](05-vulnerability-assessment/README.md)
- [ ] **Lab 6:** [OWASP Juice Shop & Phishing Email Analysis](06-web-app-and-phishing/README.md)

## Skills & Tools Demonstrated

`Wazuh SIEM` • `Sysmon` • `Windows Event Viewer` • `Linux Administration` • `Wireshark` • `Nmap` • `Nessus / Greenbone` • `Burp Suite` • `OWASP Top 10` • `Incident Documentation`
