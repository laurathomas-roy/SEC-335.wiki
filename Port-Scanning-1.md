## Assignment Overview

For this assignment, we utilized 

## Assignment Procedure

### Without bash - single host single port
Starting off on my Kali VM, I began a Wireshark capture on **eth0** ran the command `bash -c "echo >/dev/tcp/10.0.5.21/80"` and filtered for tcp port 80. This captured the TCP handshake, the push, and the tear-down!

<img width="1238" height="255" alt="image" src="https://github.com/user-attachments/assets/fb8a41cb-ef1e-48cf-bdda-e8b59a628ead" />

### With bash - single host single port
For the next part, we made a list of targets (I used sweep.txt from the class lab) and a list of popular tcp ports called `tcpports.txt`.




**this concludes my work for this lab!**

### Troubleshooting/Notes

* 