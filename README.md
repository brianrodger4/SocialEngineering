<h1>Social Engineering</h1>

In this lab I investigated a fictitious company, Corporation Tech, with an exploit in their system, which gave competitors access to 
privileged information of both structural and economic importance. By identifying employers and obtaining their social 
media profiles, I was able to examine potential methods for an attacker to obtain access to Corporation Tech's accounts. 
This also allowed for me to identify how much information personnel were providing readily available online, and providing 
them with a risk assessment. <br />
<br />
The first step in this process is to identify how phishing works, as that is the sole reason for the majority of security breaches 
today. Based on the logs, I was able to determine that Corporation Tech was not a victim of malware or phishing. Due to a failed 
login attempt from an external IP address located in China, found by using IPNetInfo, and the absence of any compromised integrity. 
I also used Nmap to scan for open ports the company may have failed to secure, knowing that port 80 must be open in order for their 
website to send and receive traffic from other servers. <br />
<br />
Continuing the investigation, I looked at the HTML code, under the debugging tab, to identify possible exploits within the website's structure, 
uncovering two shortcuts to the company's price sheet. The shortcuts serve as a backdoor, known only to those who intended to access the information, 
and rarely stumbled upon by accident. <br />
<br />
Finally, I was able to uncover a pdf suggesting that an employee was bribed to create the backdoor for competitors, allowing them to obtain bids from 
Corporation Tech.
