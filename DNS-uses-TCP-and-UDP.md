## Assignment Overview

For this assignment, we explored the differences of TCP and UDP in terms of DNS!

## Assignment Procedure
First, I ran nmap against 10.0.5.22 with both 53/tcp+udp checked:

<img width="693" height="201" alt="image" src="https://github.com/user-attachments/assets/06ef638e-d11a-4a0c-af9a-0aff54b34e17" />

Going into Wireshark, I created a capture filter for port 53 in interface wg0 and ran an nslookup against 10.0.5.21:

<img width="1132" height="408" alt="image" src="https://github.com/user-attachments/assets/9221b995-93d9-462a-a988-f1f56e39b0f1" />

Next, I got nslookup to work with tcp using `-vc`, capturing packets to tcp/udp 53:

<img width="1235" height="578" alt="image" src="https://github.com/user-attachments/assets/ab3cf4d1-c292-4ef1-89ef-ab2f0acd7851" />

Lastly, I captured the zone transfer we did in activity 3.1 and followed the TCP stream:

<img width="1272" height="734" alt="image" src="https://github.com/user-attachments/assets/08ff9188-a701-476a-bbc9-41dfeffcfba9" />

**this concludes my work for this lab!**

### Troubleshooting/Notes
* I had no problems with this lab!

### Reflection
* I think I would like to have more insight regarding what exactly these streams/packets mean in relation to this class and our insight.