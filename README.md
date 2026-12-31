# Home Security Lab

Practice lab: Kali Linux (Live) and Metasploitable 2 in VirtualBox,
on a host-only network (Kali also has a NAT adapter for internet).

## Port and service scan
`sudo nmap -sV -p- <target>`

Found 30 open TCP ports, including a root shell (1524) and vsftpd 2.3.4.

Fix: disable unused services, patch, restrict with a firewall.

![Nmap scan](nmap-scan.png)

## Telnet vs SSH (Wireshark)
Telnet exposed the username and password in plain text.
SSH traffic was encrypted after key exchange.

Fix: disable Telnet, use SSH.

![Telnet capture](telnet.png)
![SSH capture](ssh.png)

## SQL injection (DVWA, low security)
`' OR '1'='1` returned every user.

Fix: parameterised queries, input validation, least privilege.

![SQL injection](sqli.png)

All testing was done only on my own lab machines.
