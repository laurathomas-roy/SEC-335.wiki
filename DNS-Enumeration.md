## Assignment Overview

For this assignment, we learned how to use DNS enumeration as a tool for Pen Testing/Eth Hacking!

## Assignment Procedure
### DNS Enumeration Using Bash
Starting off, I modified my code from week two to repeat the scan against 10.0.5.0/24, targeting the TCP port associated with DNS.

<img width="571" height="456" alt="image" src="https://github.com/user-attachments/assets/af674d58-b32d-4ce1-8f6b-ec2706adb221" />

<img width="318" height="74" alt="image" src="https://github.com/user-attachments/assets/c7f54cc1-7053-4238-b20a-5c2d971444d3" />

### Organizing our Source Code
We were tasked with organizing our source code since we will be writing a decent amount of code in this class. Mine was already organized by weeks, so I just committed my two new files into a week3 folder via `git add/commit -m/push`. 

### DNS Reverse Lookup
Now, back to looking at the DNS server I found, 10.0.5.22. We are going to attempt a zone transfer with `dig axfr`. However, it will not work since this is a secured DNS server:

<img width="512" height="136" alt="image" src="https://github.com/user-attachments/assets/b49be945-7d88-4c46-84cc-33a543c1115c" />

Now, to try a reverse lookup. We are forcing nslookup to use a specific dns server to lookup a host:

<img width="507" height="75" alt="image" src="https://github.com/user-attachments/assets/40802b9f-5bca-4f71-886e-91a876499164" />

I created a script that takes a network prefix and specific dns server to perform a lookup.

<img width="554" height="330" alt="image" src="https://github.com/user-attachments/assets/fb1ab6ba-7b6b-4105-ac10-75b6389f2f2b" />

### Using nmap

Now, we used nmap to find our DNS servers. I skipped host discovery, sent results to a file, 

<img width="847" height="146" alt="image" src="https://github.com/user-attachments/assets/7c56724c-a906-4f79-a15b-251d2d9b60ed" />

### Reverse Lookup with nmap

<img width="1274" height="309" alt="image" src="https://github.com/user-attachments/assets/0ba89608-806b-41e6-bb0c-0a7e900d244b" />

### Zone Transfer
We are doing a zone transfer! I ran the following commands:

<img width="649" height="216" alt="image" src="https://github.com/user-attachments/assets/882a2d44-5793-4a94-a52e-aff625174750" />

I was able to get results in a readable format by running:

<img width="649" height="216" alt="image" src="https://github.com/user-attachments/assets/9cb70b6e-3975-4c04-9e08-6fd17adbb44a" />

I made it even better (with the help of Rune, thank you Rune)

<img width="1496" height="370" alt="image" src="https://github.com/user-attachments/assets/2982527b-e0bd-404a-b25e-ed0a0daf2393" />

**this concludes my work for this lab!**

### Troubleshooting/Notes
* I had a lot of trouble with regex with my files, especially the last deliverable. I asked for help from Rune and Googled to figure out exactly what I needed!