# Assignment Overview

For this assignment, we played around a bit more with webshells within our own Kali VM!

# Assignment Procedure
When exploiting pippin, we made use of a webshell to get access to /etc/passwd on the target. We are going to dive a little deeper on how this actually works!

## Preparation
On kali, I created a directory called webshell. In the directory, I created a file with html content called `index.html` and I copied `/usr/share/webshells/php/simple-backdoor.php` to the directory. My structure looks like this:

<img width="515" height="160" alt="image" src="https://github.com/user-attachments/assets/96b001c6-777a-4027-87e4-73b570df3b20" />

## PHP Web Server
Just as we did with python's HTTP Server Module, we can invoke a simple web server with PHP. By using a high port (>1024) I do not need to be root. I also want to listen on 127.0.0.1 to not expose the webshell to remote parties. Below is the command used to invoke a web server:

`php -S 127.0.0.1:8090 -t .`

<img width="817" height="115" alt="image" src="https://github.com/user-attachments/assets/91a3dd83-1c10-4766-a6f0-a85b435d4c68" />

Opening another termiinal, I examined the contents of my php file. This simple file has been a tool used in many exploits.

> The Get Request Paramater 'cmd' contains the string to be executed. To use it properly, spaces need to be replaced with '+'. Not all webshells have this issue!

<img width="708" height="420" alt="image" src="https://github.com/user-attachments/assets/8513e706-feb0-42b4-9ab0-6a0a3ed7090c" />

I am able to utilize this webshell to dump /etc/passwd:

<img width="769" height="415" alt="image" src="https://github.com/user-attachments/assets/331ddf99-d009-48dc-ad79-29f89c2d0bf2" />

I am able to get other information as well! Below shows a few commands run to retrieve information:

### IP Address Information
<img width="756" height="481" alt="image" src="https://github.com/user-attachments/assets/1e6220a0-0742-48cf-9f5c-9f252a371585" />

### Current User
<img width="671" height="141" alt="image" src="https://github.com/user-attachments/assets/fff8994e-4211-4498-86ad-d7c1e847bfaf" />

### Creation of script.sh file
<img width="840" height="137" alt="image" src="https://github.com/user-attachments/assets/df933ec3-9b45-40c0-bbda-48e9e3de0e22" />

### Change Script File to Executable
<img width="753" height="182" alt="image" src="https://github.com/user-attachments/assets/6f73bf95-0a2a-4bfc-85e6-020a2627a744" />

Nice! It works!

For fun: I looked on the side which has my open web server and I am able to see all of the traffic! Cool!

<img width="826" height="527" alt="image" src="https://github.com/user-attachments/assets/4a7ee1ce-b39a-4ee9-92cb-4a021dd5e06f" />

**this concludes my work for this lab!**