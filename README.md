Home Vulnerability Assessment Lab

A hands-on penetration testing lab built using Kali Linux and Metasploitable 2 in an isolated VirtualBox environment. Simulates a real-world vulnerability assessment workflow from network discovery to CVE identification and reporting.

Overview

This lab demonstrates the full lifecycle of a basic vulnerability assessment:

Setting up a safe, isolated lab network
Performing host discovery and service enumeration
Running deep vulnerability scans using Nmap scripts
Identifying critical CVEs across multiple services
Documenting findings in a professional security report

All testing was performed exclusively on intentionally vulnerable machines in a closed virtual environment. No external systems were involved.

Technologies Used

ToolPurposeKali Linux 2026.1Attacker machine / scanning platformMetasploitable 2Intentionally vulnerable target machineVirtualBoxVirtualization  isolated Internal NetworkNmap 7.98Port scanning, service detection, vuln scriptsWiresharkPacket capture and traffic analysis

Lab Architecture

VirtualBox / Internal Network "labnet"

   Kali Linux         Metasploitable 2  
  192.168.56.20        192.168.56.10   
  (Attacker)            (Target)        

   No internet access / fully isolated


Scans Performed
 
1. Service Version Scan
bashnmap -sV 192.168.56.10
Discovered 23 open ports with service versions identified.
2. Deep Vulnerability Scan
bashnmap -sV --script vuln 192.168.56.10 -oN vuln_report.txt
Active vulnerability testing against all open ports using Nmap's vuln script library.

Critical Vulnerabilities Found

CVEServiceSeverityDescriptionCVE-2011-2523vsftpd 2.3.4CriticalBackdoor — gives instant root shellN/AUnrealIRCdCriticalTrojaned IRC server with backdoorN/AJava RMI 1099CriticalRemote code execution via RMI registryN/ABindshell 1524CriticalRoot shell open with no authenticationCVE-2014-0224PostgreSQL SSLHighSSL/TLS CCS Injection (MitM)CVE-2014-3566SMTP/SSLHighSSL POODLE — cleartext data leakCVE-2015-4000SMTP/SSLHighLogjam — TLS downgrade attackCVE-2007-6750Apache 2.2.8HighSlowloris Denial of Service

Open Ports Discovered

21/tcp   FTP      vsftpd 2.3.4
22/tcp   SSH      OpenSSH 4.7p1
23/tcp   Telnet   Linux telnetd
25/tcp   SMTP     Postfix smtpd
53/tcp   DNS      ISC BIND 9.4.2
80/tcp   HTTP     Apache 2.2.8 (Ubuntu) DAV/2
111/tcp  RPC      rpcbind 2
139/tcp  SMB      Samba 3.X-4.X
445/tcp  SMB      Samba 3.X-4.X
512/tcp  exec     netkit-rsh rexecd
513/tcp  login    OpenBSD rlogind
514/tcp  shell    Netkit rshd
1099/tcp RMI      GNU Classpath grmiregistry
1524/tcp shell    Metasploitable root shell
2049/tcp NFS      2-4
2121/tcp FTP      ProFTPD 1.3.1
3306/tcp MySQL    5.0.51a
5432/tcp PgSQL    PostgreSQL 8.3.0-8.3.7
5900/tcp VNC      VNC protocol 3.3
6000/tcp X11      (access denied)
6667/tcp IRC      UnrealIRCd
8009/tcp AJP      Apache Jserv
8180/tcp HTTP     Apache Tomcat 1.1

Web Application Findings

SQL injection vulnerabilities on Mutillidae and DVWA forms
CSRF vulnerabilities across multiple web applications
phpMyAdmin panel exposed with no network restriction
WebDAV enabled on Apache , potential file upload vector
JSESSIONID cookies missing httponly flag
TikiWiki, TWiki, DVWA, Mutillidae all accessible


Security Recommendations

Disable or replace vsftpd 2.3.4 immediately , actively backdoored
Remove UnrealIRCd , replace with a verified clean version
Close port 1524 , no service should expose a raw root shell
Upgrade OpenSSL , fix POODLE, CCS Injection, and Logjam
Restrict database ports (3306, 5432) to localhost only
Disable Telnet , replace with SSH for all remote access
Add httponly and secure flags to all session cookies
Restrict phpMyAdmin access to localhost
Disable WebDAV unless explicitly required
Apply input validation on all web forms to prevent SQL injection


Skills Demonstrated

Penetration Testing/ Nmap /Vulnerability Assessment/ CVE Analysis/ Kali/ Linux/ Wireshark/ Network Security/ Security Reporting/ VirtualBoxLab Setup/ Linux

All testing performed on intentionally vulnerable machines in a fully isolated lab environment. No unauthorized access to any real systems.
