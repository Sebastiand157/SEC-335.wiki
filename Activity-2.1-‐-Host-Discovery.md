# Activity 2.1 - Host Discovery
*Disclaimer - The following information was taking from champlain college course SEC-335*


## Activity 2.1 Host Discovery 

In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.  You may work with your teammates to come up with the solution but you will execute the solution in your own environment and submit your own results as deliverables.

* There are live systems on 10.0.5.2,21,22,23 (there may be some more as well).
* Use Wireshark on Kali to begin capture on the eth0 Go ahead and manually ping 10.0.5.21 and make sure to capture the ICMP echo request and reply.

## Ping

### Deliverable 1.  

Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.

![one](https://github.com/user-attachments/assets/467aee6e-b6a0-4517-a1b5-644af18aafb6)

### Deliverable 2.

Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.

### Hints

* 1 Ping
* Set timeout to something low
* Look for unique text in a positive response
* Pull the IP out of that response (grep, cut and or awk might be useful)
* Append the IP to sweep.txt

![two](https://github.com/user-attachments/assets/3802527b-89d8-40fe-8780-7a8695c0019d)

The following below is the script I came up with in order to get the results above:


![Three](https://github.com/user-attachments/assets/d6c316a9-e9c4-4c9f-8897-1e9cb1ab96df)


### Upgrades:

I then updated the code to get a more clear result. Below is the updated script with the updated results!

Updated Script

![four](https://github.com/user-attachments/assets/4a59c058-aba8-4332-9d9d-8f3743bb9765)


Updated Results

![five](https://github.com/user-attachments/assets/eab62f92-ffb4-4ffc-99ec-edbf95afcd47)

### Deliverable 3.

Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages. (I decided the keep the error messages)

Below is the script running

![six](https://github.com/user-attachments/assets/e26062d8-e78f-420d-a5cb-58dd2269bdd5)

Below is what is inside the script

![seven](https://github.com/user-attachments/assets/ea6a5222-708b-4efb-bb27-a49e7abdbe20)

## NMAP

* refer to https://nmap.org/book/man-host-discovery.html

### Deliverable 4.

Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your wireshark output. (I ran the script twice which is why there are two lines instead of one)

![eight](https://github.com/user-attachments/assets/484fc88a-2e65-467b-9cd6-10ab36cc5255)


### Deliverable 5.

Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?

When comparing ping and fping, fping provides the hosts that have errors by providing error messages. It will show the hosts that are “up/alive” where as ping is just testing for the connection itself. I enjoy having more results so using the f ping was more satisfying, and since both ping and fping are similar in functionality they ended up with similar results.

### Notes

Nmap sometimes behaves differently when running as a non privileged user.  Be very careful.  In the case of scans you should preface them with sudo because many operations and options run by nmap will need elevated privileges.  If you use output files, they will be written and owned by root so you may need to tweak permissions in order to edit.

### Deliverable 6.

Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.

![nine](https://github.com/user-attachments/assets/a9682f0f-a472-4121-b84b-ecf9c4bc3232)

Below is the script used:

![ten](https://github.com/user-attachments/assets/7e489115-0c4d-42af-b965-436d5c37c275)

### Scripts

Using this link: https://github.com/Sebastiand157/SEC-335/tree/main/week2
Or by clicking [here](https://github.com/Sebastiand157/SEC-335/tree/main/week2) it will take you to the three scripts I used
### Reflection

Overall this Activity was super straightforward and wasn't to difficult. I did want to remove that "is up" part for deliverable 2 so I did change that script. For deliverable 3 I should have also shown results of running the scripts without any error messages. I just really liked having them there, so I didn't consider to try and change that code. Coming up with the first script was the hardest part because I needed a refresher for scripting, but once I got that down the rest just came along.





