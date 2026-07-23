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










