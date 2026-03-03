# pw cracking guide

### Grabbing Password Hashes
`sudo cat /etc/shadow | grep '\$'`

<img width="464" height="99" alt="image" src="https://github.com/user-attachments/assets/ba5ed422-4b4e-4ed7-9018-e4325175350d" />

> I can then carrot into a file called `etc_shadow.txt`!

### /etc/shadow format
<img width="1158" height="125" alt="image" src="https://github.com/user-attachments/assets/ecdc1edc-e916-4533-89f0-18ed38e5e2c9" />

    Red = Username
    Orange = Algorithm
    Yellow = Salt
    Green = Hash

### Cracking with john

<img width="825" height="244" alt="image" src="https://github.com/user-attachments/assets/7aaadc12-9582-4600-b4c9-9b0b96e457f2" />

I saved the unshadow results to a file (made a smaller file of just names to make much faster) and ran it through john:

<img width="1715" height="478" alt="image" src="https://github.com/user-attachments/assets/e0af726c-ff86-49e2-8154-54d7fd9db01c" />

### Cracking with hashcat
<img width="829" height="228" alt="image" src="https://github.com/user-attachments/assets/7294b3b3-38bf-41a5-a9c5-044d1e21f1e5" />

> -m indicates the method or algorithm that produced the hash! in this case, 1800 is sha512crypt.