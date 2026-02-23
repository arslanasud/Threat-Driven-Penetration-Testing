# Threat-Driven-Penetration-Testing
Research project exploring Threat‑Driven Penetration Testing, segmentation testing, and adversary simulation in a multi‑segment virtual lab.


Threat‑Driven Penetration Testing — Research Documentation
Overview
This repository documents my research into Threat‑Driven Penetration Testing (TDPT) — a methodology that aligns offensive security testing with real attacker behaviour rather than traditional vulnerability‑centric approaches.

The goal of this project is to:

Build a realistic, multi‑segment enterprise lab

Simulate adversary behaviour

Map identity‑based attack paths

Validate segmentation boundaries

Analyse lateral movement techniques

Produce actionable insights for zero‑trust security models

This work forms part of my ongoing cybersecurity research portfolio.

1. Introduction
Traditional penetration testing focuses on identifying vulnerabilities, but real attackers rarely follow predictable patterns. They exploit:

Identity weaknesses

Misconfigurations

Trust relationships

Segmentation gaps

Poor visibility

Threat‑Driven Penetration Testing shifts the focus from “finding vulnerabilities” to understanding how an attacker would compromise the environment and what they would do next.

2. Lab Architecture
This research is conducted in a custom‑built virtual environment designed to simulate a small enterprise network.

Network Segments
Segment	Purpose	OS
UserNet	Workstation environment	Windows 10
AppNet	Application hosting	Ubuntu Server
DBNet	Database services	MySQL/MSSQL
MgmtNet	Administrative services	Windows Server
AttackerNet	Offensive testing	Kali Linux
Segmentation
All segments are isolated using VirtualBox Internal Networks, enabling controlled testing of:

Lateral movement

Firewall rules

Segmentation bypass attempts

East‑west traffic visibility

3. Methodology
The TDPT methodology used in this project includes:

3.1 Threat Modelling
Identify high‑value assets

Map trust relationships

Define likely attacker goals

Prioritise realistic attack paths

3.2 Reconnaissance
Targeted scanning (Nmap, Masscan)

Service enumeration

Identity enumeration (BloodHound)

3.3 Exploitation
Credential harvesting

Misconfiguration abuse

Privilege escalation

Segmentation bypass attempts

3.4 Lateral Movement
Pass‑the‑hash

Remote service abuse

SSH tunneling

Proxychains pivoting

3.5 Validation
Confirm segmentation boundaries

Analyse east‑west traffic

Document attack paths

Recommend mitigations

4. Tools Used
Tool	Purpose
Nmap	Targeted discovery
Masscan	High‑speed scanning
BloodHound	Identity attack path mapping
Netcat	Connectivity testing
hping3	Firewall rule validation
Wireshark	Traffic analysis
Proxychains	Pivoting and tunneling
Metasploit	Exploitation framework
5. Key Findings
5.1 Identity is the primary attack vector
Most lateral movement stems from credential abuse, not network vulnerabilities.

5.2 Segmentation must be tested under real attack conditions
Policies that appear secure on paper may fail when tested with adversarial techniques.

5.3 East‑west visibility is essential
Without monitoring internal traffic, segmentation gaps remain invisible.

5.4 Threat modelling improves testing accuracy
Focusing on realistic attacker goals produces more meaningful results than broad scanning.

6. Future Work
Planned enhancements include:

Automated segmentation testing scripts

Identity‑based attack path visualisation

Integration with SIEM for east‑west monitoring

Expanded documentation and reporting

7. Conclusion
Threat‑Driven Penetration Testing provides a more realistic and impactful approach to evaluating enterprise security.
By aligning testing with actual attacker behaviour, organisations can:

Reduce lateral movement

Strengthen segmentation

Improve identity security

Build measurable zero‑trust strategies

This repository will continue to evolve as I expand my research and publish new findings.
