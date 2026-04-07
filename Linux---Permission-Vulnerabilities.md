# Assignment Overview

For this assignment, we 

# Assignment Procedure
### suid programs

> The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.

***
<img width="591" height="644" alt="image" src="https://github.com/user-attachments/assets/318b4833-217d-464c-8a98-a7dbf87f0e67" />

***
Using the above code, I created a file called effective_user.c and compiled and executed the file as both a normal user and as a sudo user:

***
<img width="609" height="453" alt="image" src="https://github.com/user-attachments/assets/e26abcf5-6691-476e-8263-f598fb1a369e" />

***

**this concludes my work for this lab!**

### Resources
* 