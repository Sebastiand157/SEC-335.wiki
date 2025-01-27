# Activity 2.1 - Host Discovery
*Disclaimer - The following information was taking from champlain college course SEC-335*


## Activity 2.1 Host Discovery 

In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.  You may work with your teammates to come up with the solution but you will execute the solution in your own environment and submit your own results as deliverables.

* There are live systems on 10.0.5.2,21,22,23 (there may be some more as well).
* Use Wireshark on Kali to begin capture on the eth0 Go ahead and manually ping 10.0.5.21 and make sure to capture the ICMP echo request and reply.

## Ping

### Deliverable 1.  

Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.

![image](https://github.com/user-attachments/assets/aea975cc-2455-4632-8783-3aa8e3c1e5f1)

### Deliverable 2.

Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.

### Hints

* 1 Ping
* Set timeout to something low
* Look for unique text in a positive response
* Pull the IP out of that response (grep, cut and or awk might be useful)
* Append the IP to sweep.txt

![image](https://github.com/user-attachments/assets/875c1367-d6eb-4816-8e66-dd4c703cddfd)

The following below is the script I came up with in order to get the results above:

![image](https://github.com/user-attachments/assets/987163e9-daac-4764-b58e-cc1408059aae)

### Upgrades:

I then updated the code to get a more clear result. Below is the updated script with the updated results!

Updated Script

![image](https://github.com/user-attachments/assets/b994f503-203c-480a-83dc-a2af23cb246e)

Updated Results

![image](https://github.com/user-attachments/assets/0036068f-818c-428e-8558-bc55c627b19f)

### Deliverable 3.

Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages. (I decided the keep the error messages)

Below is the script running

![image](https://github.com/user-attachments/assets/00aa52a9-dbe9-42ec-9a59-f151878a82c1)

Below is what is inside the script

![image](https://github.com/user-attachments/assets/c4da18f0-9893-4a76-bb10-e98c27bc95de)

## NMAP

* refer to https://nmap.org/book/man-host-discovery.html

### Deliverable 4.

Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your wireshark output. (I ran the script twice which is why there are two lines instead of one)

![image](https://github.com/user-attachments/assets/17ae2dbe-aea0-4a70-a73d-88459a6b0a45)

### Deliverable 5.

Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?

When comparing ping and fping, fping provides the hosts that have errors by providing error messages. It will show the hosts that are “up/alive” where as ping is just testing for the connection itself. I enjoy having more results so using the f ping was more satisfying, and since both ping and fping are similar in functionality they ended up with similar results.

### Notes

Nmap sometimes behaves differently when running as a non privileged user.  Be very careful.  In the case of scans you should preface them with sudo because many operations and options run by nmap will need elevated privileges.  If you use output files, they will be written and owned by root so you may need to tweak permissions in order to edit.

### Deliverable 6.

Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.

![image](https://github.com/user-attachments/assets/20071cad-7c17-4515-8458-1d7f2b1e90d0)

Below is the script used:

![image](https://github.com/user-attachments/assets/f83618e3-1c80-4785-9074-ec74cdafc738)

### Scripts

Using this link: https://github.com/Sebastiand157/SEC-335/tree/main/week2
Or by clicking [here](https://github.com/Sebastiand157/SEC-335/tree/main/week2) it will take you to the three scripts I used
### Reflection

Overall this Activity was super straightforward and wasn't to difficult. I did want to remove that "is up" part for deliverable 2 so I did change that script. For deliverable 3 I should have also shown results of running the scripts without any error messages. I just really liked having them there, so I didn't consider to try and change that code. Coming up with the first script was the hardest part because I needed a refresher for scripting, but once I got that down the rest just came along.





