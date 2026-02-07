## Assignment Overview

For this assignment, we created a powershell script to aid us in DNS resolution.

## Assignment Procedure
We are first given the following one-liner:

<img width="1051" height="115" alt="image" src="https://github.com/user-attachments/assets/79ba80a8-cd28-463c-af3b-fde9ee687002" />

> This one-liner asks the DNS server on 192.168.4.4 to resolve the IP address 192.168.3.100, which returns FREEMAN105.

I want to extend this one-liner by creating a powershell script that will take the network prefix and the DNS server to use (one of the cyber.local DNS servers). It will then check in the subnet (192.168.3.(1-254), for example).

To start, I added the parameters, as shown in the example:

<img width="276" height="49" alt="image" src="https://github.com/user-attachments/assets/4d9f11b0-fb67-455f-a3cf-7e2ecf83f01e" />

Next, I implemented an if statement to loop through the /24 network, setting the network to $prefix.$i:

<img width="321" height="41" alt="image" src="https://github.com/user-attachments/assets/ebd6f709-3bef-4100-ace5-0a75fced9913" />

After this, I replicated my command from earlier:

<img width="845" height="25" alt="image" src="https://github.com/user-attachments/assets/ac2f8519-63e5-421f-85a1-2a05509870a8" />

Lastly, I made a for loop to print the up hosts found in the scan:

<img width="460" height="106" alt="image" src="https://github.com/user-attachments/assets/75e8e8ca-d956-4906-a038-4562d2c01de4" />

Here is my full script, as well as its output!

<img width="950" height="687" alt="image" src="https://github.com/user-attachments/assets/9668269a-6d97-4d65-a2ad-4a9b295a40c6" />

**this concludes my work for this lab!**

### Troubleshooting/Notes
* I found it hard to figure out how to start the script. However, after talking to some classmates, I was able to format my script into a way I found makes sense, and got it to work!