HackerDNA Learning Lab 102 — MX-200 Console Server

Platform: HackerDNA
Difficulty: Beginner / Easy
Topics: Nmap Enumeration, Banner Grabbing, Telnet, Default Credentials, Privilege Escalation

Overview

Find open / vulnerable ports
Find a Telnet service using weak credentials and do a privilege escalation to root.

1. Reconnaissance

I started by scanning the target IP to identify open ports and running services:
bash
nmap -sV <TARGET-IP>

Findings

 The Nmap scan returned two ports: 80; 23
• Port 80 (HTTP)
• Port 23 (Telnet)
Reading the nmap fingerprints, I noticed a line that says:
"WARNING: service accounts are still on their factory defaults" 

2. Initial Access

First, I accessed port 80 on my browser, and tried to spot some relevant information in the page source. I didn't find anything useful 

After reading the Telnet banner, I connected to port 23 using the telnet client:

telnet <TARGET_IP> 23

Troubleshooting & Exploitation

At my first attempt, I thought I should use some password wordlist on Kali to find some pass using a bruteforce, but, after I tried it twice, using "pass.txt" as wordlist, I noticed that I should try connect as a user.
Once inside the shell using a user login, I found and read the user flag:

ls -la
cat flag-user.txt
# Flag: [REDACTED]

3. Privilege Escalation

With a standard user shell, I checked /etc/passwd to see what other accounts existed on the machine:

cat /etc/passwd

Once I located root as the administrative account, I used su to switch accounts with the superuser one.
When it asked for a password, just using logic, I tried the most used default password, repeating the user name, just like: "root"; "root".
Once connected to the administrative account.

su root
cd /root && ls -la
cat flag-root.txt
# Flag: [REDACTED]

4. Remediation

To be safe from these threats, maybe you should try some of these options below:

• Disable Telnet: Telnet transmits all data. Usernames, passwords, session commands, none of these are safe, they are unencrypted and threat actors could use them to intercept and take advantage with administrative credentials
• Change Default Credentials: The easiest and basic way to avoid those type of threats is to change default credentials or leaked credentials.