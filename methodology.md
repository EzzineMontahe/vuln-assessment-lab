# Assessment Methodology

## Phase 1  Lab Setup
- Deployed Metasploitable 2 as target VM in VirtualBox
- Configured isolated Internal Network (labnet)  no internet access
- Assigned static IPs: attacker 192.168.56.20 / target 192.168.56.10
- Verified connectivity via ping before scanning

## Phase 2  Reconnaissance
- Service version scan: nmap -sV 192.168.56.10
- Identified 23 open ports and running service versions

## Phase 3  Vulnerability Scanning
- Deep vuln scan: nmap -sV --script vuln 192.168.56.10
- Saved full output to vuln_report.txt
- Cross-referenced findings with CVE database

## Phase 4  Analysis & Reporting
- Classified vulnerabilities by severity (Critical / High / Medium)
- Documented each CVE with description and impact
- Produced remediation recommendations

## Tools Used
- Kali Linux 2026.1
- Nmap 7.98
- Wireshark
- VirtualBox 7.x

## Ethics Statement
All testing was performed exclusively on intentionally vulnerable
machines in a closed lab environment. No external systems were
accessed at any point.
