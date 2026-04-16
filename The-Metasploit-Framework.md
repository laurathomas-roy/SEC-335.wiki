# Assignment Overview

For this assignment, we 

# Assignment Procedure
> Metasploit is a sophisticated tool. It can greatly enhance the efficiency of a pen test. It can also be extended to deal with new exploits as they are discovered. Before launching an exploit, it is advisable to look at the metasploit exploit ruby module description and code. In many cases, they credit the work of someone who took the time to find the exploit by hand.

## Revisiting Cupcake
We are given a Metasploit Framework demonstration to go through and achieve foothold on Cupcake, escalating privileges to root/Administrator. I will be following this demonstration and recording the process below.

First, I pinged the target to make sure it was running:

<img width="796" height="247" alt="image" src="https://github.com/user-attachments/assets/604b5d21-849b-4832-9302-e6cdbdef5462" />

***
Next, I ran an nmap scan to discover open ports, and then to discover information about said ports:

<img width="815" height="289" alt="image" src="https://github.com/user-attachments/assets/3ea7ae0a-d239-4039-a71f-d00207dd35f4" />

<img width="816" height="289" alt="image" src="https://github.com/user-attachments/assets/f9516a0e-8292-4705-9382-d1634d5c5944" />

***
I manually investigated port 80:

<img width="818" height="288" alt="image" src="https://github.com/user-attachments/assets/af5ab3e5-ea04-4f39-8d49-10f0b81929a4" />

***
From this information of Apache 2.2.15 and cgi-bin, I am able to find the following exploit:

<img width="1368" height="412" alt="image" src="https://github.com/user-attachments/assets/7aa6097d-3cbc-4e15-b227-a95e33746a20" />

This provides two CVEs: 2014-6278,6271. Using **metasploit-framework/modules/**:

<img width="920" height="138" alt="image" src="https://github.com/user-attachments/assets/0f3e23b7-6548-4619-bce6-932951e6d0d4" />

***
I started metasploit in a separate terminal:

<img width="721" height="675" alt="image" src="https://github.com/user-attachments/assets/f7825e25-de7c-4737-96d2-e05f96755e22" />

***
I chose one of the exploits I found and displayed the options. The options displayed important information such as RHOSTS, TARGETURI, and my IP and port:

<img width="716" height="73" alt="image" src="https://github.com/user-attachments/assets/4161c1df-64fa-443b-9d8f-ff57c1d8344d" />

<img width="1033" height="769" alt="image" src="https://github.com/user-attachments/assets/74e5dc57-5f0b-469b-be09-29f1b74bb052" />

***
I changed the options to what I need for the exploit:

<img width="818" height="138" alt="image" src="https://github.com/user-attachments/assets/04fd1c13-eadd-4e1d-95d9-95c07ca9ef04" />

***
...And then I started the exploit!

<img width="935" height="495" alt="image" src="https://github.com/user-attachments/assets/58a1dbca-8966-45c7-b0e1-ab1640e51246" />

***
I gathered some more information for escalation, including the samwise user (cat /etc/passwd) and the linux kernel version number (uname -a):

<img width="472" height="113" alt="image" src="https://github.com/user-attachments/assets/cd38f89a-7365-4d09-b3a8-2b2134f6f052" />

***
I began searching again for more escalation. I was able to find the Dirty Cow exploit which I used for exploiting previously:

<img width="857" height="261" alt="image" src="https://github.com/user-attachments/assets/72e77fce-85b7-42c9-83d8-5c74c0355ed1" />

***
I used the CVE given (40839) and ran the following in another terminal:
<img width="565" height="100" alt="image" src="https://github.com/user-attachments/assets/def423a9-f7a6-4943-95ba-c7267dd00c6e" />

***
I next used nano to change the password file backup name in the case other students used passwd.bak:

<img width="515" height="106" alt="image" src="https://github.com/user-attachments/assets/7afdb91c-bfd6-4e36-8e14-fd8fa6dd9784" />

***
I exited the shell I was in and ran the following commands to upload the exploit and find it in the target:

<img width="833" height="481" alt="image" src="https://github.com/user-attachments/assets/949d18cc-dce9-4d05-9f19-0c7334fd685e" />

***
Lastly, I compiled, gave permissions, and ran the exploit:

<img width="565" height="153" alt="image" src="https://github.com/user-attachments/assets/d6ec2ba4-3220-4113-9976-a50bd1a547b4" />

After entering a password, it created a user for firefart with root permissions and I am able to escalate.

<img width="704" height="479" alt="image" src="https://github.com/user-attachments/assets/033d38ec-d2d5-4de3-9b8c-0c8bf457e3fb" />

***
## Revisiting Nancurinir

***

**this concludes my work for this lab!**