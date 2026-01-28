## Assignment Overview

For this assignment, we 

## Assignment Procedure
Prior to beginning, I added a network device to my Win10 VM (WAN) and I turned it on. I made sure I got an IP in the same range as my kali VM:

<img width="424" height="227" alt="image" src="https://github.com/user-attachments/assets/4cdfb7c3-c0d1-48df-a4c8-b1d1e0cbee67" />

Next, I changed the password for champuser. I could disable champuser and make a new admin account, but I decided to just do the former. 

### ICMP and Windows 10
First, I recorded my Win10 IP address (10.0.17.61) and attempted to ping Win10 from kali (10.0.17.40). This ping fails. Doing the opposite (kali to Win10) does not fail, however:

<img width="521" height="108" alt="image" src="https://github.com/user-attachments/assets/74df8481-04a1-4eff-8c96-8cb58defa01a" />

<img width="451" height="178" alt="image" src="https://github.com/user-attachments/assets/76a1c5e5-91c6-4284-aeb3-9b96f67d8e6a" />

I opened Wireshark on eth0 and began a capture, filtering for my windows host IP address. While capturing, I ran `sudo nmap 10.0.17.61 -p 9999`. I am able to see that the host was found via an ARP request!

<img width="1285" height="736" alt="image" src="https://github.com/user-attachments/assets/a9bc762b-9b81-42d6-95b1-4fa3e164b608" />

> Nmap uses a simple text file to make an initial guess as to the service.  As you see above port 9999 is associated with the abyss services.

### Remote Desktop

To enable Remote Desktop Services on my Win10 VM, I first ran PowerShell as Administrator. Next, I enabled RDP using the following commands:

<img width="726" height="60" alt="image" src="https://github.com/user-attachments/assets/3bf70a0e-313d-4c4c-9fe6-de96bd5e5e30" />

> These commands modify the registry setting and configure the firewall to allow RDP connections!

Running an nmap scan against the rdp tcp port (3389) on the Win10 VM shows that it is now open!

<img width="516" height="203" alt="image" src="https://github.com/user-attachments/assets/b6b272b4-3b32-46a2-a101-ff9e57fef496" />


**this concludes my work for this lab!**

### Troubleshooting/Notes
* 