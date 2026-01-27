## Assignment Overview

For this assignment, we utilized 

## Assignment Procedure

### Without bash - single host single port
Starting off on my Kali VM, I began a Wireshark capture on **eth0** ran the command `bash -c "echo >/dev/tcp/10.0.5.21/80"` and filtered for tcp port 80. This captured the TCP handshake, the push, and the tear-down!

<img width="1238" height="255" alt="image" src="https://github.com/user-attachments/assets/fb8a41cb-ef1e-48cf-bdda-e8b59a628ead" />

### With bash - single host single port
For the next part, we made a list of targets (I used sweep.txt from the class lab) and a list of popular tcp ports called `tcpports.txt`. We were tasked with enhancing a portscanner script which originally looked like this:

<img width="662" height="256" alt="image" src="https://github.com/user-attachments/assets/710bb2a5-9f52-457b-83ab-6f65a346201f" />

For my script enhancements, I added a help menu with script usage and error checking (correct parameters used, correct file type, existing files). Here's my updated script:

<img width="750" height="660" alt="image" src="https://github.com/user-attachments/assets/e5f581ac-813d-4b42-8797-4d701c67772a" />

In our script, we target the file /dev/tcp/thehostIP/theTCPport. Looking in kali, 

**this concludes my work for this lab!**

### Troubleshooting/Notes

* 