# 🔐 Network Security Assessment Lab (Nmap)

## 📌 Overview
This project demonstrates a hands-on network security lab built in an isolated virtual environment using Kali Linux and Metasploitable 2. The objective was to perform network reconnaissance and analyse exposed services and potential vulnerabilities using Nmap.

---

## 🛠️ Technologies Used
- Kali Linux
- Metasploitable 2
- Nmap
- Oracle VirtualBox
- TCP/IP Networking

---

## 🧪 Lab Setup
- Configured two virtual machines (Kali Linux as attacker and Metasploitable 2 as target)
- Established an isolated internal network using VirtualBox
- Verified connectivity between machines using ICMP (ping)

---

## 🔍 Scanning Techniques Used
- **SYN Scan (Stealth Scan)** – Identifies open ports without completing TCP handshake
- **TCP Connect Scan** – Full connection scan, more detectable
- **UDP Scan** – Detects UDP services (slower and less reliable)
- **ACK Scan** – Used to analyse firewall rules and filtering

---

##  Key Findings
- Identified open ports including FTP (21), SSH (22), HTTP (80), and others
- Analysed port states (open, closed, filtered)
- Observed differences in detection between scan types
- Evaluated potential security risks associated with exposed services



## Security Insights
- Open ports increase the attack surface of a system
- Firewalls play a key role in filtering and controlling traffic
- Stealth scans are harder to detect compared to full connection scans

## full report 
## 📄 Full Report
[View Full Network Security Assessment Report](./network-security-nmap-lab%20report%20document.pdf)



##  Conclusion
This lab provided practical experience in network scanning, service enumeration, and basic vulnerability assessment using Nmap in a controlled environment.



##  Author
Dini Vumijojo
