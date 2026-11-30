Windows Troubleshooting Lab
Author: Keyaun Johnson  
Environment: Windows 11 Home  
Project type: Beginner IT support and networking lab
1. Objective
Practice basic Windows system-information and network-connectivity commands, interpret the results, and document the findings in a format suitable for an IT portfolio.
2. System information
Item	Result
Operating system	Microsoft Windows 11 Home
OS version/build	10.0.26300, Build 26300
System manufacturer	CyberPowerPC
System model	GamingPC
Installed physical memory	16,171 MB (approximately 16.2 GB)
3. Commands and tests performed
Test A: Identify the computer's IP configuration
Command:
```cmd
ipconfig
```
Observed result: The computer's IPv4 address was `192.168.1.126`.
What this demonstrates: `ipconfig` displays network configuration information for Windows network adapters. The address shown is in the private IPv4 address range and is used on the local network.
Test B: Test connectivity to an internet host
Command:
```cmd
ping google.com
```
Observed result:
4 packets sent
4 packets received
0 packets lost (0% loss)
Average round-trip time: 16 ms
The name `google.com` resolved to an IPv6 address.
What this demonstrates: The computer successfully resolved the hostname and received replies from the destination at the time of the test. This is evidence that DNS name resolution and connectivity to that destination were working during the test.
Test C: Test connectivity to the local router
Command:
```cmd
ping 192.168.1.1
```
Observed result:
4 packets sent
4 packets received
0 packets lost (0% loss)
Reply times were less than or equal to 1 ms.
What this demonstrates: The computer successfully communicated with the device responding at `192.168.1.1` on the local network. This address is likely the router/default gateway, but the gateway role should be confirmed with `ipconfig` by checking the Default Gateway field.
Test D: Gather Windows system information
Command:
```cmd
systeminfo
```
Observed result: The command displayed the Windows edition/build, computer manufacturer and model, and installed physical memory recorded above.
What this demonstrates: `systeminfo` provides a summary of operating-system and hardware details that can help an IT technician identify a computer before troubleshooting.
4. Summary
All three connectivity checks completed without packet loss in the results provided:
The computer's local IPv4 address was identified.
`google.com` resolved and responded to four ping requests.
The local device at `192.168.1.1` responded to four ping requests.
Windows system information was collected.
These results show that basic connectivity to the tested destinations was working at the time of testing. They do not prove that every website, application, or network service is working correctly.
5. Skills practiced
Windows Command Prompt
`ipconfig`
`ping`
`systeminfo`
IPv4 and IPv6 basics
DNS name resolution
Network latency and packet-loss interpretation
Basic technical documentation
6. Next steps
To extend this lab:
Run `ipconfig` again and record the Default Gateway (do not publish private network details if you prefer to keep them private).
Run `ipconfig /all` to inspect adapter details.
Practice `tracert google.com` to view the route toward a destination.
Add screenshots with personal identifiers and private network details hidden.
---
Portfolio note: This is a beginner practice lab performed on a personal Windows computer. Results reflect the tests at the time they were run.
