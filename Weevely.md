# Assignment Overview

For this assignment, 

# Sites Used
* 

# Assignment Procedure
Webshells like `simple-backdoor.php` are effective but not terribly stealthy. Basic IDS/IPS systems will be able to detect "shell-like" behavior by seeing content that looks like commands, prompts and sensitive files like /etc/passwd. Let's figure out some ways around this.

## Wireshark Capture of traditional webshell
I targeted pippin with a traditional webshell (no encryption or obfuscation). I created a dump of /etc/passwd using Wireshark on my interface:

<img width="1033" height="615" alt="image" src="https://github.com/user-attachments/assets/d74925b9-60b0-4974-9f3b-fc6e53e4c2be" />

> I had to upload my webshell to pippin via ftp prior to the capture!

<img width="814" height="224" alt="image" src="https://github.com/user-attachments/assets/47da967c-1002-4f56-b40e-e6c4aff9f7ee" />

## Weevely
Now, time to look at a tool in kali called weevely! I created a php agent that is uniquely named:

<img width="837" height="337" alt="image" src="https://github.com/user-attachments/assets/c6352cf9-add5-4c57-b0d3-c1cc6fc5250f" />

And I uploaded it to pippin via ftp:

<img width="816" height="178" alt="image" src="https://github.com/user-attachments/assets/8a50363e-b19d-40dc-9c2b-3182a1f79e6e" />

To continue, I had to fix python with weevely. I used the [following commands](https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d):

    sudo mkdir /opt/weevely
    sudo chown champuser:champuser /opt/weevely
    cp -r /usr/share/weevely /opt/weevely/weevely-src
    cd /opt/weevely
    python3 -m venv .venv
    source .venv/bin/activate
    pip install mako pyyaml PySocks python-dateutil telnetlib3 setuptools prettytable
    echo "import telnetlib3 as telnetlib" > .venv/lib/python3.13/site-packages/telnetlib.py
    python /opt/weevely/weevely-src/weevely.py <URL> <password>
    sudo nano /usr/local/bin/weevely-fixed
    `#!/bin/bash`
    `source /opt/weevely/.venv/bin/activate`
    `python -W ignore /opt/weevely/weevely-src/weevely.py "$@"`
    sudo chmod +x /usr/local/bin/weevely-fixed
    weevely-fixed <URL> <password>

...And carried on a session!

<img width="771" height="271" alt="image" src="https://github.com/user-attachments/assets/183a9724-70bb-4e10-8876-8cd03011303f" />



**this concludes my work for this lab!**

### Reflection
* 