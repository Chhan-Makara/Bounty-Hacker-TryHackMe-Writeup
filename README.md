# Bounty-Hacker-TryHackMe-Writeup
Bounty Hacker TryHackMe Writeup
<br>
<img width="1200" height="680" alt="image" src="https://github.com/user-attachments/assets/7fe6524f-fcdc-47d5-aa34-7dbc38f4f558" />
<br>
You talked a big game about being the most elite hacker in the solar system. Prove it and claim your right to the status of Elite Bounty Hacker!
<br>
[Task 1] Living up to the title.
<br>
ou were boasting on and on about your elite hacker skills in the bar and a few Bounty Hunters decided they'd take you up on claims! Prove your status is more than just a few glasses at the bar. I sense bell peppers & beef in your future! 
<br>
Answer the questions below
<br>
Question 1-Deploy the machine.<br>
question 2-Find open ports on the machine <br>
<br>
<img width="332" height="302" alt="image" src="https://github.com/user-attachments/assets/8ca07a57-ef95-4cf5-9c33-277ae323835d" />
<br>

question 3-Who wrote the task list? <br>
Firstly, we need to use command nmap -sV {Ip_address} <br>
we see have 3 ports open <br>
<img width="813" height="389" alt="image" src="https://github.com/user-attachments/assets/51fcd54a-8872-425c-a217-2f8da20fecff" /> <br>
Then I use command ftp {ip_address} and then type Name: anonymous, Password click Enter <br>
<img width="423" height="167" alt="image" src="https://github.com/user-attachments/assets/d75610ce-e090-4a18-bc87-2067b7818eb0" /> <br>
After then, type ls to show all <br>
<img width="661" height="321" alt="image" src="https://github.com/user-attachments/assets/3c1e130e-00a6-4cd0-b162-fa805e6eb7aa" /> <br>

<img width="798" height="506" alt="image" src="https://github.com/user-attachments/assets/2f84b7a7-7bcd-4719-857a-61f83d932271" /> <br>
Then type exit
<br>
<img width="811" height="506" alt="image" src="https://github.com/user-attachments/assets/e99a2ca7-f4a2-44bc-a0fb-653ed17cf724" /> <br>
Type ls <br>
<img width="726" height="223" alt="image" src="https://github.com/user-attachments/assets/ae0be8d5-2b54-477d-89eb-eb5ea5329822" /> <br>
Type cat task.txt
<br>
<img width="422" height="144" alt="image" src="https://github.com/user-attachments/assets/9da953cb-3453-443d-986b-6c234f9478a3" /> <br>
So the answer is Lin <br>
<img width="320" height="161" alt="image" src="https://github.com/user-attachments/assets/f9879650-35e3-4354-921e-34e638804885" /> <br>
Question 3-What service can you bruteforce with the text file found? <br>
The answer is ssh. <br>
<img width="409" height="155" alt="image" src="https://github.com/user-attachments/assets/64c06f56-e6b9-4743-8f45-5b7a12f296a7" /> <br>
Question 4-What is the users password? <br>
To solve this question , we need to use a tool called Hydra to brute-force the SSH service using the text file (wordlist) we downloaded from the FTP server.

Here is how we can do it step-by-step:

Step 1: Identify the Username and Wordlist
Username: Found in the task.txt file (from the previous question).

Wordlist: The text file containing passwords downloaded from FTP (e.g., locks.txt).

Step 2: Use Hydra to Brute-Force SSH
Run the following Hydra command in your terminal to crack the password:
<br>
hydra -l <username> -P <path-to-locks.txt> ssh://<target-ip> <br>

-l <username> : Specifies the target username found in the task list.

-P <path-to-locks.txt> : Specifies the wordlist file containing potential passwords.

ssh://<target-ip> : Specifies the service and the target machine's IP address.

Step 3: Retrieve the Password
Once Hydra runs through the list, it will successfully test and output the correct password on your screen. You can then use that exact password to answer the question.<br>
<img width="801" height="454" alt="image" src="https://github.com/user-attachments/assets/44082a28-0a0b-4bfe-976e-bcb666029332" /> <br>

The answer is RedDr4gonSynd1cat3
<br>
<img width="312" height="153" alt="image" src="https://github.com/user-attachments/assets/876ac9c2-b65f-498e-9b20-28c5565ec429" /> <br>

Question 5-user.txt
<br>
Now we use ssh lin@{ip_address} <br>
<img width="969" height="629" alt="image" src="https://github.com/user-attachments/assets/8601cfde-f634-4b21-a8da-3861d089d4f8" /> <br>
then list all <br>
<img width="519" height="120" alt="image" src="https://github.com/user-attachments/assets/d3873279-e2ca-4cee-91b7-305a525d76d6" /> <br>
so the answer is THM{CR1M3_SyNd1C4T3}. <br>
<img width="353" height="161" alt="image" src="https://github.com/user-attachments/assets/64f66e77-bb7a-4f3d-b8ae-68d198b15e6c" /> <br>
 Question 6-root.txt <br>
 To answer this question, we use command sudo tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh <br>
 <img width="807" height="281" alt="image" src="https://github.com/user-attachments/assets/2bb49f34-db40-4ab2-a030-d032f7acd169" /> <br>
 The answer is THM{80UN7Y_h4cK3r}.
 <br>
 <img width="327" height="152" alt="image" src="https://github.com/user-attachments/assets/d3baa57f-a7ce-4094-8298-90b0c6adf536" />




















