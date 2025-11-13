# cyber-security-assignment_1
🔍 Local Network Port Scanning using Nmap

Objective: Discover active devices and their open ports within a local network to understand network exposure and potential security risks.
Tools Used:

Nmap (primary scanning tool)

Wireshark (optional for deep packet analysis)

📘 Overview

This project demonstrates how to perform a network scan on a local subnet using Nmap, identify active hosts, and analyze open ports.
Port scanning is a fundamental step in:

Network monitoring

Vulnerability assessment

Ethical hacking

Understanding network exposure

Two types of scans were performed:

SYN Scan (-sS) + Version Detection (-sV)

TCP Connect Scan (-sT) + Version Detection (-sV)

Outputs are saved in both TXT and XML formats.

📂 Files in This Project
File	Description
scan_results.txt	Results from SYN Scan (nmap -sS -sV --open) 

scan_results


scan_results.xml	Results from TCP Scan (nmap -sT -sV) 

scan_results


README.md	Documentation (this file)
(Optional) Wireshark capture	Packet-level network analysis
🛠 Commands Used
1️⃣ SYN Scan (Stealth Scan) – Fast & Common
nmap -sS -sV --open -oN scan_results.txt 10.135.23.74/24


-sS → Stealth SYN scan

-sV → Service version detection

--open → Show only open ports

-oN → Save output in plain text

2️⃣ TCP Connect Scan – More Reliable on Firewalled Networks
nmap -sT -sV -oN scan_results.xml 10.135.23.74/24


-sT → Full TCP handshake

-sV → Service version detection

-oN → Save output

📊 Summary of Scan Findings
▶️ Active hosts discovered: 3 devices

(From both scans across 256 IPs)

▶️ Open Ports Identified
1. Host: 10.135.23.10

From scan_results.txt & scan_results.xml:

3306/tcp – OPEN — MySQL (unauthorized)

MAC: 50:84:92:C1:1B:C8 (Intel Corporate)

This means a MySQL database is exposed on the local network.

2. Host: 10.135.23.44

53/tcp – OPEN — dnsmasq 2.51 (DNS service)

MAC: 3E:C9:93:72:21:4C

This device is running a DNS forwarder (common in routers or IoT devices).

3. Host: 10.135.23.74

From scan_results.xml:

All ports closed or ignored

This is likely your scanning machine itself

🧠 What These Results Mean

MySQL on port 3306 being open may expose sensitive data if not protected.

DNS service on port 53 indicates a resolver or router device.

Most devices had 999 closed or filtered ports, showing good security hygiene.

Open ports indicate services that may require:

Authentication

Firewall restrictions

Patching

🧪 Optional Wireshark Analysis

Wireshark can be used to analyze:

SYN packets

DNS requests

MySQL responses

Scanning patterns

This helps visualize how Nmap interacts with the network.

📝 How to Run This Scan Yourself
1. Install Nmap
sudo apt install nmap

2. Find your local subnet
ip a


Example: 10.135.23.74/24

3. Run a basic scan
nmap 10.135.23.0/24

4. Run a detailed scan (like this project)
nmap -sS -sV --open 10.135.23.0/24

🛡 Recommendations

Close unnecessary ports on MySQL host (10.135.23.10)

Disable external database access unless required

Restrict DNS service access to internal devices only

Consider enabling a firewall on all devices (UFW, iptables, router firewall)

📌 Conclusion

This project shows how Nmap can quickly:

Identify live hosts

Detect open ports

Recognize running services

Reveal potential vulnerabilities

It forms the foundation of any cybersecurity assessment.
