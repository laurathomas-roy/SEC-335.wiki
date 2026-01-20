## Activity Overview

For this assignment, we enumerated the hosts in our target network, 10.0.5.0/24, using various techniques. We began with "living-off-the-land techniques" and then moved to tools. 

## Activity Procedure

Starting off on my Kali VM, I began a Wireshark capture on **eth0** and pinged **10.0.5.21** manually. 

![wireshark1](https://github.com/user-attachments/assets/b48863fd-4a5a-4ddb-8fa6-abad17b21fc2)

### PING

Next, I needed to write a bash script/one liner to ping IPs in the range of **10.0.5.2 - 10.0.5.50**. It needed to output a list of "up" IP addresses into a file named **sweep.txt**. Here is the script I wrote:

![bash1](https://github.com/user-attachments/assets/6abb885f-9092-4722-a1ff-763ef62040b1)

![sweep1](https://github.com/user-attachments/assets/1e053604-1c82-499e-bae5-748d4c00731c)

### FPING

After writing a ping script/one-liner, we wrote an fping command that allows us to include a range of IP addresses (-g) and reporting the "up" hosts (-a). This method was much easier than ping!

![sweep2](https://github.com/user-attachments/assets/03820819-00d9-43d4-8196-3f6da83495b8)

![bash2](https://github.com/user-attachments/assets/62835ab9-59c0-4415-8ec2-c2e053a35e59)

### NMAP

Lastly, we played around with nmap. We started off by using nmap's -sn switch, which makes it a ping scan, not a port scan. Using this to scan 10.0.5.21, we were able to see it is up and captured the following Wireshark capture:

![wireshark2](https://github.com/user-attachments/assets/7fc4ed1d-1eea-4e8e-b5d0-4e90e934e848)

> In the use case, I examine ports 80 and 65224 (ephemeral port) being utilized. This utilization is a bit different from the ping and fping tests I ran, as those consisted of just the ICMP protocol. With the nmap scan, I saw both ICMP and TCP protocols, the TCP packets specifically including SYN, ACK, and RST.

Lastly, I wrote a bash script with an nmap -sn scan of 10.0.5.2-50 to output to sweep3.txt. The script and output are below:

![](https://github.com/user-attachments/assets/44192621-154f-4351-8ec3-8954f0f9a03c)

![](https://github.com/user-attachments/assets/ed55c0a9-ba71-4ae9-92d3-93c7fd9b5829)

**this concludes my work for this lab!**

### Troubleshooting/Notes

* I struggled a bit with IP regex. I over-complicated it and tried to make hyper-specific regex, but my professor helped me realize I could just use the generic IP regex.
* I had a lot of trouble with remembering bash syntax since I took Linux/Unix programming two years ago. To refresh my memory, I took a look at my old scripts and it helped me format the ones to write for this lab!
* I did not know which tags or fields to specifically include in my scripts. I looked up the manual pages for each command I was running and filed through them all, this helped me find my solutions!
* I ran into a problem with my last nmap script, as I needed to grep the IP portion only. After talking through it with the professor, I was able to figure out to have a temp text file to work with!