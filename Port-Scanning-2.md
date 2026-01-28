## Assignment Overview

For this assignment, we utilized nmap for network discovery, port scanning, and information discovery!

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

On my kali VM, I made sure xfreerdp is installed and initiated a RDP session my Win10 VM as such:

<img width="548" height="202" alt="image" src="https://github.com/user-attachments/assets/63e0f33f-b654-43a9-9fab-86881ba7e8a2" />

<img width="576" height="268" alt="image" src="https://github.com/user-attachments/assets/3a1b3089-51c7-40ea-9281-6abe4deeff72" />

### Version Detection

Using nmap, we can retrieve specific information on a system! We started with retrieving information about the OS:

<img width="711" height="231" alt="image" src="https://github.com/user-attachments/assets/18c40f41-c273-4965-8a58-a562be9e5fd5" />

We can replace -sV with -A to attempt to get more info about the host/exposed device:

<img width="710" height="565" alt="image" src="https://github.com/user-attachments/assets/a3c7ab5d-d5ff-450e-8b15-8c9ad92b35ff" />

We next ran an nmap scan against my Win10 VM, targeting tcp ports 1-6000.

<img width="517" height="151" alt="image" src="https://github.com/user-attachments/assets/36f10784-5a5f-46e4-baf6-44f5fd7a7236" />

### Opening more ports

On Win10, I turned on file and print sharing.

<img width="681" height="430" alt="image" src="https://github.com/user-attachments/assets/a6894bdf-f787-4549-887f-a80850213fb5" />

Then, I rescanned ports 1-6000. I am able to see the new open ports!

<img width="516" height="230" alt="image" src="https://github.com/user-attachments/assets/9430e39c-5020-48db-b568-d872675b8c27" />

To run a version scan against only the ports exposed above, I ran the following nmap command:

<img width="521" height="232" alt="image" src="https://github.com/user-attachments/assets/1284d28e-7eaf-476a-a831-9d001ba100f1" />

We lastly increased our output of our previous command by running OS Detection, Version Detection, Script Scanning, and traceroute. 

<img width="771" height="671" alt="image" src="https://github.com/user-attachments/assets/0e29e67d-6471-4e5b-b737-f284c5f5d41c" />

**this concludes my work for this lab!**

### Troubleshooting/Notes
* I did not run into any problems during this lab besides needing to add a network interface to my Win10 VM. This was an easy fix, however, as I realized it from the beginning from the 265 labs I have been working on!

### Reflection
* This lab was a really good reminder on nmap and network scanning. I enjoyed seeing how I can utilize nmap to discover information about the hosts, such as OS Detection, Version Detection, Script Scanning, and traceroute!