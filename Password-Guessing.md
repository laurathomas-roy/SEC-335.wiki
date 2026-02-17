# Assignment Overview

For this assignment, we 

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

<img width="604" height="251" alt="image" src="https://github.com/user-attachments/assets/71c05fc9-8bd9-4872-9707-e4c80ca53c19" />



**this concludes my work for this lab!**

### Troubleshooting/Notes
* 