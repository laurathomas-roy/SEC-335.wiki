# Assignment Overview

For this assignment, we explored suid programs and the vulnerabilities these programs may possess if configured incorrectly.

# Assignment Procedure
### suid programs

> The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.


<img width="591" height="644" alt="image" src="https://github.com/user-attachments/assets/318b4833-217d-464c-8a98-a7dbf87f0e67" />

***
Using the above code, I created a file called effective_user.c and compiled and executed the file as both a normal user and as a sudo user:


<img width="609" height="453" alt="image" src="https://github.com/user-attachments/assets/e26abcf5-6691-476e-8263-f598fb1a369e" />

***
Looking into the octal (numeric) permissions of the effective_user program, I am able to see that the permissions are 0755. Looking into /usr/bin/passwdm I am able to see permissions of 4755.


<img width="604" height="393" alt="image" src="https://github.com/user-attachments/assets/8d300b51-c413-4235-9039-8befb5ba5775" />

<img width="588" height="168" alt="image" src="https://github.com/user-attachments/assets/8a8f5a35-aaf5-4de6-99fb-a18024c0f123" />

> The octal code is not intuitive.  The /usr/bin/passwd program has the suid bit set which means that the program runs with the owner's permissions (root).  This makes sense because when a normal user changes their password the /etc/passwd and /etc/shadow files must be changed.  Note the leading 4 in the octal code.  This indicates a suid executable (the 'x' is implied).

***
Now, I want to change the ownership of my c program executable so the file is owned by root:root. As well as this, I want to add the suid bit to the program. It can be seen that root is returned with program execution as a normal user:

<img width="560" height="249" alt="image" src="https://github.com/user-attachments/assets/4fbdf388-4bc7-4a0a-8a52-3b4c3decded8" />

***
Time to do some research. I found a way to search for suid programs across my kali system as a normal user:

<img width="380" height="589" alt="image" src="https://github.com/user-attachments/assets/0c9c4304-e9d9-4cca-a7ec-0101844960b6" />

***
Putting this new information to the test, I started an ssh session to rocky (10.0.17.200) and hunted down a hidden suid program.

<img width="817" height="611" alt="image" src="https://github.com/user-attachments/assets/b7f50788-2782-4ee0-acde-35aa9ded3726" />

***
### rwx errors
In the image below, the user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. 

<img width="975" height="315" alt="image" src="https://github.com/user-attachments/assets/857fccf5-8008-4bdb-ad42-03f2402f3561" />

I found how to find such a file in my own system (after creating it the same way):

<img width="470" height="76" alt="image" src="https://github.com/user-attachments/assets/9b53dc02-7463-4f77-abb0-c55a767400a3" />

***
I used a similar command to find a hidden world writable file on rocky:

<img width="822" height="100" alt="image" src="https://github.com/user-attachments/assets/ae7b332a-af82-432b-aab6-db8ff0cdcd42" />

> I filtered out /sys and /proc due to these directories giving a lot of false positives!

***

**this concludes my work for this lab!**