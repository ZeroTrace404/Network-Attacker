# Network Attacker

## 📌 Overview
**Network Attacker** is an advanced penetration testing tool written in Python, designed for security researchers, ethical hackers, and network administrators. The script can verify if a target host is online, perform a fast TCP SYN scan on the first 1024 ports, and optionally execute an SSH brute-force attack using a customizable password wordlist.  
It uses the `scapy` library for crafting and sending network packets and `paramiko` for SSH connections, making it a powerful utility for assessing network security in authorized environments. With its modular design, it can be adapted for more advanced reconnaissance or brute-force capabilities.  

⚠ **Important:** This tool is meant solely for ethical hacking, cybersecurity training, and testing systems you own or have explicit permission to audit. Unauthorized use may violate laws and result in severe penalties.

---

## 🚀 Features
- **Host Availability Check** – ICMP ping to verify target status.
- **Port Scanning** – Fast TCP SYN scan for ports 1-1024.
- **SSH Brute Force** – Attempts logins using a password list.
- **Customizable Wordlist** – Easily replace `PasswordList.txt` with your own.
- **Clear Output** – Real-time status of scanned ports and brute-force attempts.

---

## 📦 Installation
### 1. Clone the repository:
```bash
git clone https://github.com/yourusername/network-attacker.git
cd network-attacker
