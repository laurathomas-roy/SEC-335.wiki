## Activity Overview

For this assignment, we enumerated the hosts in our target network, 10.0.5.0/24, using various techniques. We began with "living-off-the-land techniques" and then moved to tools. 

## Activity Procedure

Starting off on my Kali VM, I began a Wireshark capture on **eth0** and pinged **10.0.5.21** manually. 

<img width="946" height="281" alt="image" src="https://github.com/user-attachments/assets/b48863fd-4a5a-4ddb-8fa6-abad17b21fc2" />

Next, I needed to write a bash script/one liner to ping IPs in the range of **10.0.5.2 - 10.0.5.50**. It needed to output a list of "up" IP addresses into a file named **sweep.txt**. Here is the script I wrote with help of team mates: