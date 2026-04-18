# Assignment Overview

For this assignment, we revisited Nancurinir and Cupcake to utilize Metasploit to achieve a foothold and root/Admin perms.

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
Now, time to revisit Nancurinir. I started the process the same as in my personal exploitation of Nancurinir. I first pinged, scanned for open ports, services, and versions:

<img width="691" height="209" alt="image" src="https://github.com/user-attachments/assets/359fcbea-0dde-4060-884a-fbde76e6aeb0" />

<img width="820" height="268" alt="image" src="https://github.com/user-attachments/assets/508e462c-dc4b-4be1-bac7-b001876e9541" />

***
I navigated to the website and took the credentials from the inspector:

<img width="537" height="207" alt="image" src="https://github.com/user-attachments/assets/ce48a693-7641-43a5-9672-c045e2934cd2" />

***
Using dirb, I found a new directory and navigated to it:

<img width="589" height="550" alt="image" src="https://github.com/user-attachments/assets/721fc38d-31ed-4253-8c87-0fbb59ac4224" />

<img width="855" height="607" alt="image" src="https://github.com/user-attachments/assets/54d0383c-2df5-4b71-8c22-012e5135961a" />

***
I placed the credentials found and used them in as my login information. I was able to log in and see the phpMyAdmin version information:

<img width="1401" height="885" alt="image" src="https://github.com/user-attachments/assets/f89ff1cb-a14a-44c4-9209-d08dc152c25b" />

***
Let's see what I can use this for within Metasploit.

<img width="851" height="280" alt="image" src="https://github.com/user-attachments/assets/ab47f9c4-574d-4fd4-8eba-40729212da52" />

This provides two CVEs: 2018-12613. Using metasploit-framework/modules/:

<img width="819" height="120" alt="image" src="https://github.com/user-attachments/assets/81f0bc42-0641-4ed1-a258-ba4c1ab7027d" />

***
I started metasploit in a separate terminal:

<img width="815" height="784" alt="image" src="https://github.com/user-attachments/assets/cde1861b-a64b-4b44-8bb7-d860416c6fb5" />

***
I used the exploit and displayed options. I want to set RHOSTS to 10.0.5.28, LPORT to 443, USERNAME to gandalf, and PASSWORD to shallnotpass.

<img width="812" height="805" alt="image" src="https://github.com/user-attachments/assets/596acf7d-0191-4a9b-b99c-f77be294f33b" />

<img width="781" height="207" alt="image" src="https://github.com/user-attachments/assets/001e205a-7588-4599-b8fa-979057f3cd42" />

***
Then, I exploited!

<img width="823" height="113" alt="image" src="https://github.com/user-attachments/assets/808d4694-a4aa-49fc-bddf-1f2ec70fa6c4" />

```
sessions 1
getuid
```

<img width="329" height="116" alt="image" src="https://github.com/user-attachments/assets/215ff45e-3b39-4d0e-a056-2674ec82911e" />

```
shell
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

<img width="523" height="49" alt="image" src="https://github.com/user-attachments/assets/6db29be8-87cc-46be-befd-4acab9f3b504" />

***
<img width="590" height="261" alt="image" src="https://github.com/user-attachments/assets/89e3c8a2-3ea2-40e7-953f-12c49fe24251" />

<img width="819" height="329" alt="image" src="https://github.com/user-attachments/assets/3cceb872-ae5b-4a0f-86b7-2bde4f6d222f" />

Easy!

***
**this concludes my work for this lab!**

### Troubleshooting
* I didn't have any problems with this lab at all! I was able to use a lot of the same workarounds and commands from my Exploiting Nancurinir assignment when I was stuck on parts, such as accessing an interactive environment. Metasploit made the process extremely straightforward and fun!

***
### Reflection
* When working with my hand-crafted exploits, I felt like I learned a LOT more about the process of what I was doing and why. I was able to investigate what I needed to do, rather than just guess and try a random script. However, hand-crafted exploits took a very long time to conduct, from research to investigation and implementation.
* Metasploit was an extremely simple and straightforward tool to work with. It made the process of exploiting and leveraging very easy. However, it did not give me an opportunity to investigate and explore the same I did when I made my hand-crafted exploits. There are definitely pros and cons to both techniques, but as a student, I find it very valuable to craft my own exploits and explore at my own pace.