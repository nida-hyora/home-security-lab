# 🛡️ Home Security Lab

Finding weaknesses in a deliberately vulnerable machine, and working out how to fix them.

![Kali](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?logo=virtualbox&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?logo=wireshark&logoColor=white)

## Lab setup

```mermaid
flowchart LR
    I((Internet)) -- NAT --- K["Kali Linux (Live)<br>192.168.56.102"]
    K -- Host-only --- M["Metasploitable 2<br>192.168.56.101"]
```

The vulnerable machine is on a **host-only** network, so it is not exposed to the internet or my LAN.

## Summary

| Exercise | Finding | Fix |
|---|---|---|
| Port scan | 30 open TCP ports | Disable unused services, firewall |
| Traffic analysis | Telnet leaks credentials | Replace with SSH |
| SQL injection | All user records returned | Parameterised queries |

## 1. Port and service scan

```bash
sudo nmap -sV -p- -oN scan.txt 192.168.56.101
```

Priority findings:

| Port | Service | Risk |
|---|---|---|
| 1524 | Root shell | Full control without a password |
| 21 | vsftpd 2.3.4 | Version with a known backdoor (CVE-2011-2523), not exploited here |
| 23 | Telnet | Unencrypted remote login |

![Nmap scan](nmap-scan.png)

## 2. Telnet vs SSH

I captured a login over each protocol in Wireshark and followed the TCP stream.

**Telnet:** username and password readable in plain text.

![Telnet capture](telnet.png)

**SSH:** version banner and algorithm negotiation visible, session encrypted.

![SSH capture](ssh.png)

## 3. SQL injection (DVWA, low security)

Payload: `' OR '1'='1`

The input was joined into the query as code, so the condition was always true.

**Fix:** parameterised queries, supported by input validation and least privilege.

![SQL injection](sqli.png)

---

*All testing was performed only on my own lab machines.*
