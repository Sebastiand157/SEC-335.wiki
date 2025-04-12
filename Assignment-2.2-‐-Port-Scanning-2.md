# Assignment 2.2 - Port Scanning 2

## Click [here](https://docs.google.com/document/d/1T9525VjOafF7tOR7lRsXyA0rrd_KRTqa3nAfRjuj0ng/edit?usp=sharing) to see the deliverables for this assignment.

The link above in it is easier: https://docs.google.com/document/d/1T9525VjOafF7tOR7lRsXyA0rrd_KRTqa3nAfRjuj0ng/edit?usp=sharing

My IPs:

Windows IP 10.0.17.54
Kali IP 10.0.17.42

### Windows:

* Ipconfig
* Ping 10.0.17.42

### Kali:

* Ip addr
* Ping 10.0.17.54 -c 1
* Sudo nmap 10.0.17.57 -p 9999
* Sudo nmap -p 3389 10.0.17.54
* Sudo nmap -sV -p 3389 10.0.17.54
* Sudo nmap -A -p 3389 10.0.17.54
* Sudo nmap -p1-6000 10.0.17.54
* Sudo nmap -Sv -p 135,139,445,3389 10.0.17.54
* Sudo nmap -A -sC -sV – traceroute -p 135,139,445,3389 10.0.17.54

### Notes:

nmap
Purpose: Network scanner used to discover hosts and services on a network.

Command: nmap [options] [target]
Common nmap flags:
🔹 -p
Purpose: Specifies which ports to scan.

Example: nmap -p 80,443 192.168.1.1

Only scans ports 80 and 443 on the target.

🔹 -sV
Purpose: Attempts to determine the version of the services running on open ports.

Use case: Useful for figuring out what software is running (e.g., Apache 2.4.29).

Example: nmap -sV 192.168.1.1

🔹 -A
Purpose: Enables aggressive scan, which includes:

OS detection (-O)

Version detection (-sV)

Script scanning (-sC)

Traceroute

Example: nmap -A 192.168.1.1

Note: Can be loud on the network and easily detected.

🔹 -sC
Purpose: Runs default Nmap scripts (NSE scripts).

Use case: Helps identify vulnerabilities, misconfigurations, etc.

Example: nmap -sC 192.168.1.1

🔹 traceroute (or tracert on Windows)
Purpose: Maps the route packets take to reach a destination.

How it works: Sends packets with increasing TTL values to discover each hop along the path.

Use case: Diagnosing network issues, identifying where delays or failures occur.

Example: traceroute google.com

Reflection:

The part I struggled with the most was deliverable 3 since I had no idea what the process was for getting that setup. Once I was able to get FreeRDP to run I now had to figure out what needed to go in the domain name for information. After trial and error I was able to figure out that it was the windows system IP and password for that given account.

