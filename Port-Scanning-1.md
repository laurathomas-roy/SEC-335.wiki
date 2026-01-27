## Assignment Overview

For this assignment, we utilized bash scripts and nmap to try out different methods of port scanning and discovery.

## Assignment Procedure

### Without bash - single host single port
Starting off on my Kali VM, I began a Wireshark capture on **eth0** ran the command `bash -c "echo >/dev/tcp/10.0.5.21/80"` and filtered for tcp port 80. This captured the TCP handshake, the push, and the tear-down!

<img width="1238" height="255" alt="image" src="https://github.com/user-attachments/assets/fb8a41cb-ef1e-48cf-bdda-e8b59a628ead" />

### With bash - single host single port
For the next part, we made a list of targets (I used sweep.txt from the class lab) and a list of popular tcp ports called `tcpports.txt`. We were tasked with enhancing a portscanner script which originally looked like this:

<img width="662" height="256" alt="image" src="https://github.com/user-attachments/assets/710bb2a5-9f52-457b-83ab-6f65a346201f" />

For my script enhancements, I added a help menu with script usage and error checking (correct parameters used, correct file type, existing files). Here's my updated script:

<img width="750" height="660" alt="image" src="https://github.com/user-attachments/assets/e5f581ac-813d-4b42-8797-4d701c67772a" />

In our script, we target the file /dev/tcp/thehostIP/theTCPport. Doing some digging on the internet, it seems like this is a special "pseudo-device" file that bash supports read/write operations on. By attempting to write to the file, we can test to see if a tcp port is open or not. If it is open, we can successfully write to the file. If not, we cannot! Overall, this file allows bash to "open a TCP connection to the associated socket".

> sources: https://tldp.org/LDP/abs/html/devref1.html, https://andreafortuna.org/2021/03/06/some-useful-tips-about-dev-tcp/

### NMAP
We first started a new Wireshark session and ran a default scan against 10.0.5.31.

    sudo nmap 10.0.5.31

Below is a portion of the output of this scan:

<img width="1170" height="287" alt="image" src="https://github.com/user-attachments/assets/86d9f48d-da61-40d1-a341-aaebc5fff011" />

I am able to filter for an open port (as seen from nmap) by filtering on Wireshark as so:

<img width="1144" height="154" alt="image" src="https://github.com/user-attachments/assets/240d802e-7025-4aea-bb9e-cc446c4e81b3" />

> The open ports look different from closed ports, as there is no response from the the target on closed ports!

Next, we redid the capture but instead included a port to scan for on nmap. (in ss, top is without sudo and bottom is with)

    sudo nmap 10.0.5.31 -p 3389

<img width="1202" height="477" alt="image" src="https://github.com/user-attachments/assets/9b33aa4b-6450-4922-ac26-901bbcaa669c" />

> running with and without sudo didn't really show any differences except UDP packets... not sure if it's supposed to or not!

### Limiting NMAP's host discovery with -Pn

Using the -Pn flag runs a simple SYN scan, as it treats all hosts as online and skips host discovery. 

<img width="932" height="341" alt="image" src="https://github.com/user-attachments/assets/e9fdf90b-4ea6-4016-a15c-c8e8cf933345" />

**this concludes my work for this lab!**

### Troubleshooting/Notes
* I ran into some trouble trying to figure out how to properly enhance the script. I started off by looking at the recommendations on the assignment, and then branched out to looking at previous Automation and Scripting assignments. This made it easy to integrate some cool and useful enhancements.