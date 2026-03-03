# Assignment Overview

For this assignment, we learned more about the structure of /etc/shadow entries, as well as used tools such as John the Ripper and Hashcat to crack passwords!

# Assignment Procedure
> we are going to derive passwords we have recovered from an exploited system! we have several tools at our disposal >:) we are continuing hacking bios.shire.local (10.0.5.21)!

I first downloaded the seclists package to kali: `sudo apt install seclists`. I then investigated the `/usr/share/seclists` directory and lookedd through the `Passwords/Common-Credentials` sub-directory.

### Escalating Privilege
Now, moving back to bios.shire.local, I want to figure out who has more privileged access. I sshed in as samwise using the credentials from last week and ran `id` against the four accounts. I found that peregrin.took is part of the wheel group! I logged in as peregrin.took via ssh using creds from last week and leveraged to root.

<img width="393" height="120" alt="image" src="https://github.com/user-attachments/assets/ea614929-7ebd-424f-af92-a21b020ba553" />

### /etc/passwd and /etc/shadow
I dumped the last three entries to in the `/etc/passwd` file:

<img width="593" height="119" alt="image" src="https://github.com/user-attachments/assets/c8fc0038-91c0-4c10-8544-8dc76385a0e2" />

I also dumped the last three entries in the `/etc/shadow` file:

<img width="399" height="154" alt="image" src="https://github.com/user-attachments/assets/3bf4b51c-0eac-4171-a384-c977c9d18819" />

> Looking at the /etc/shadow file, I can tell that the hashing algorithm used is SHA-256. This is due to the first field after the username being "$6."

On kali, I made a /week6 directory and added two files: etc_passwd.txt and etc_shadow.txt. I added the two tailed excepts to the respective files.

<img width="437" height="311" alt="image" src="https://github.com/user-attachments/assets/47c11832-a9d1-469d-8fd5-a04d0a2c1c1d" />

### /etc/shadow Entry: Galadriel
Looking closer at Galadriel's shadow entry:

<img width="1022" height="81" alt="image" src="https://github.com/user-attachments/assets/947b0a7d-ea41-434e-af60-d2bc6e01bb1f" />

> red = salt, blue = hashed salt and password!

### John the Ripper
Now, time to figure out how to use the unshadow utility to creatr a file usable by John the Ripper and crack the unshadowed files hashes!

<img width="825" height="244" alt="image" src="https://github.com/user-attachments/assets/7aaadc12-9582-4600-b4c9-9b0b96e457f2" />

I saved the unshadow results to a file (made a smaller file of just names to make much faster) and ran it through john:

<img width="1715" height="478" alt="image" src="https://github.com/user-attachments/assets/e0af726c-ff86-49e2-8154-54d7fd9db01c" />

I was able to reverse engineer the shadow file using python:

<img width="822" height="139" alt="image" src="https://github.com/user-attachments/assets/f481cdb3-990e-457b-9488-19c448c7cb2b" />

### Using Hashcat
I used hashcat to crack hashes similarly to JtR:

<img width="829" height="228" alt="image" src="https://github.com/user-attachments/assets/7294b3b3-38bf-41a5-a9c5-044d1e21f1e5" />

> -m indicates the method or algorithm that produced the hash! in this case, 1800 is sha512crypt.

Yay! Cracked!

<img width="819" height="191" alt="image" src="https://github.com/user-attachments/assets/3f5f15e3-3929-47d5-b3f8-f3f7d7a23d4c" />

### New Password File
I want to begin to store all of my known passwords for users so far. 

<img width="509" height="430" alt="image" src="https://github.com/user-attachments/assets/3ef3baf0-73c3-4918-abf3-03327f58b0fe" />

Perfect!

**this concludes my work for this lab!**

### Troubleshooting/Notes
* [Understanding /etc/shadow file format on Linux](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)

### Reflection
This lab was really fun and I didn't find it too challenging to comprehend! I enjoyed learning more about /etc/shadow files and their inner workings. Following this lab, I believe it is of upmost importance to have strong passwords that cannot be found elsewhere. Utilizing a password manager that can hold complex passwords is vital in avoiding unauthorized access by adversaries.