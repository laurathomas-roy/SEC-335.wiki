## Activity Overview

For this assignment, we enumerated the hosts in our target network, 10.0.5.0/24, using various techniques. We began with "living-off-the-land techniques" and then moved to tools. 

## Activity Procedure

Starting off on my Kali VM, I began a Wireshark capture on **eth0** and pinged **10.0.5.21** manually. 

<img width="946" height="281" alt="image" src="https://github.com/user-attachments/assets/b48863fd-4a5a-4ddb-8fa6-abad17b21fc2" />

Next, I needed to write a bash script/one liner to ping IPs in the range of **10.0.5.2 - 10.0.5.50**. It needed to output a list of "up" IP addresses into a file named **sweep.txt**. Here is the script I wrote:

<img width="543" height="104" alt="image" src="https://github.com/user-attachments/assets/6abb885f-9092-4722-a1ff-763ef62040b1" />

<img width="383" height="186" alt="image" src="https://github.com/user-attachments/assets/1e053604-1c82-499e-bae5-748d4c00731c" />

After writing a ping script/one-liner, we wrote an fping command that allows us to include a range of IP addresses (-g) and reporting the "up" hosts (-a). This method was much easier than ping!

<img width="547" height="379" alt="image" src="https://github.com/user-attachments/assets/62835ab9-59c0-4415-8ec2-c2e053a35e59" />

<img width="248" height="29" alt="image" src="https://github.com/user-attachments/assets/03820819-00d9-43d4-8196-3f6da83495b8" />



* struggled a bit with IP regex. I over-complicated it and tried to make hyper-specific regex, but my professor helped me realize I could just use the generic IP regex.