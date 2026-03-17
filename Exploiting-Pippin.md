# Assignment Overview

For this assignment, we took a look at password guessing using tools such as hydra, cewl, dirb, and rsmangler!

# Assignment Procedure
10.0.5.21 has a listing of bios that can be used in information gathering. If successful, we can gain access to hidden resources and possibly a login or two!

> We can use nslookup to determine the actual hostname of 10.0.5.21 as provided by DNS!

<img width="392" height="60" alt="image" src="https://github.com/user-attachments/assets/aa8a69e6-522f-40fd-880b-879cb590c197" />

### Password Guessing
Let's run some quick tests to check for any accounts that may be using easy-to-guess passwords to provide a simple initial foothold. I am going to replicate some steps from the [Cupcake target](https://github.com/laurathomas-roy/SEC-335/wiki/Exploiting-Cupcake). 

<img width="612" height="200" alt="image" src="https://github.com/user-attachments/assets/65bd85b8-0291-4401-858b-6a8c53f09c73" />

<img width="607" height="215" alt="image" src="https://github.com/user-attachments/assets/a96ad83b-6c30-4aec-a54b-b7f40c322a43" />

Navigating to 10.0.5.21:80/ via web browser, I was met with a site of "SHIRE Staff Biographies." 

<img width="1137" height="407" alt="image" src="https://github.com/user-attachments/assets/096b07ab-3c5d-4575-a00d-8bb83c382474" />

### Wordlists and Dictionaries
Using this site, I can take key words and use them to create a word list for combinations of usernames and passwords. I can use the **Custom Wordlist Generator (cewl)** on kali to crawl the website and create a custom wordlist. I made a custom word list per bio on the website:

<img width="620" height="268" alt="image" src="https://github.com/user-attachments/assets/f5860bd0-4e1c-43ef-9146-1e4c1b601fdc" />

To trim it down to only proper nouns/capitalized words, I used `cat frodo.txt | grep -oP '^[A-Z][a-z]*$' > frodo.txt`

<img width="497" height="185" alt="image" src="https://github.com/user-attachments/assets/f68b184e-13d0-4d07-935d-3f934e1fc74b" />

### Mangling the Wordlist
Now, I want to make some variants of these words to make them possible passwords. I will be using `rsmangler` for this, which is a tool which takes wordlists and mangles them by adding leet-speak, numbers, years, mix case, special characters, and various other flags. I first chose 4-5 words from each of the target users and made another list. I then ran the following command to create my mangled lists:

<img width="594" height="317" alt="image" src="https://github.com/user-attachments/assets/0812f660-a1a1-4298-8484-f8798c8ab338" />

### Password Guessing
Now, we are going to do some more digging prior to password guessing. First, back to services and their versions, as I placed above:

<img width="617" height="219" alt="image" src="https://github.com/user-attachments/assets/64513fdc-60b0-45e5-838f-5e4ccc949812" />

Running dirb, I am able to find some hidden directories!

<img width="439" height="600" alt="image" src="https://github.com/user-attachments/assets/87c52c57-53bf-4556-817a-d07b2c650201" />

> -r turns off recursion

I am prompted with a login when I navigate to `/admin`:

<img width="569" height="397" alt="image" src="https://github.com/user-attachments/assets/5dda9fb3-43f3-4233-91d1-abd1fb792e8b" />

### Cracking the http password
Our usernames will be the first names of the characters. I started with one of the group member's output lists from rsmangler to try and guess passwords on the target server via hydra. I was able to find passwords for all users and log into the site!

<img width="609" height="242" alt="image" src="https://github.com/user-attachments/assets/4493be7c-52c3-4142-924f-bea0f1e04d16" />

<img width="609" height="296" alt="image" src="https://github.com/user-attachments/assets/1a441c79-b69a-4858-b979-41d3ced77519" />

<img width="609" height="250" alt="image" src="https://github.com/user-attachments/assets/7800b2d8-f6ae-4f1b-855f-5dd951a7f7d6" />

<img width="608" height="261" alt="image" src="https://github.com/user-attachments/assets/ee56c012-8e1f-4a78-88c8-6cedd797f1f1" />

<img width="375" height="196" alt="image" src="https://github.com/user-attachments/assets/250a1cdf-91e6-49e8-975a-09fe9bf105c3" />

### Brute Forcing System Accounts
Now, we are going to try brute forcing SSH logins using first.last for the staff members.

<img width="607" height="305" alt="image" src="https://github.com/user-attachments/assets/243e3c69-da27-4f65-8afa-2526cdb6a602" />

<img width="602" height="312" alt="image" src="https://github.com/user-attachments/assets/c5e5dcfb-65d9-46de-b53b-62bc261e2e77" />

<img width="614" height="332" alt="image" src="https://github.com/user-attachments/assets/03080460-d07f-45ee-8927-c7c1a2f3e140" />

<img width="607" height="293" alt="image" src="https://github.com/user-attachments/assets/c5c75e9d-cc4c-4fb3-9c1b-d5bb1a94478a" />

Lastly, I can successfully ssh using my found credentials! I'm in!!

<img width="607" height="264" alt="image" src="https://github.com/user-attachments/assets/b1a495c9-ab28-4b15-a2cd-c11a8f253023" />

**this concludes my work for this lab!**

### Troubleshooting/Notes
* I had a lot of fun with this lab! I didn't have too much trouble, but here were some hurdles and how I got over them:
    * I had a hard time figuring out how to take out commonly used words that would likely not be a password. I tried a lot of methods, such as grep, sed, and cut, but I ended up using the built-in minimum length setter from cewl! I also pulled only proper nouns/capitalized words using grep.
    * Password guessing was hard, especially choosing which passwords to parse for with hydra. After scouring their personal bios (and maybe asking for some hints), I was able to efficiently crack the passwords!