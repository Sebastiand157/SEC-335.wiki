# Assignment 2.1 - Port Scanning 1

_Disclaimer - The following information was taking from Champlain college course SEC-335_

_I will also provide all my deliverables at the bottom_

With bash - single host single port

💡You will not always have tools on target, so a few other methods using native commands will also be introduced.


Try the following

* Open up wireshark with a display filter on tcp port 80
* Execute the echo shown in 2
* Capture the TCP handshake, push and then tear down as shown in 3

![E1](https://github.com/user-attachments/assets/fc42a3fe-ab61-4931-823a-6ba7171fbc39)

### Deliverable 1

Provide a screenshot similar to the one above, make sure to take a look at the interplay of TCP flags during setup and teardown of the tcp connection.

Hint: If your device is having too much unrelated communication in the network, you can filter the IP address to the one we are establishing communication with.

With bash - single host single port

Let's extend the example above by

* Creating a list of targets (you can use sweep.txt should you wish) shown in 1.
* Create a short  list of popular tcp ports (exhaustive scans do take time)
* Recreate the script shown in 3.  Collaborate with your teammates and add enhancements such as error checking, parameter and option checking and output enhancement (in its current state it provides csv output).  Make sure to give credits in your code with a few comments.

![E2](https://github.com/user-attachments/assets/d566c925-74a5-4ddc-82ff-92dc88cd9e67)

### Deliverable 2

Execute your script (demo your enhancements as well), provide a source code listing (also upload this to your technical journal).  Capture a screenshot of your program run similar to the one below. (Note, the ports may be different at the time of this lab).

![E3](https://github.com/user-attachments/assets/eb0b666e-6f27-4d56-8936-04c72bf42563)

### TroubleShooting:

![E3 4](https://github.com/user-attachments/assets/c348e29f-7b41-491b-a471-09b786026c03)

### Deliverable 3

So, you notice we target the file /dev/tcp/thehostip/thetcpport. Can you find this file in kali? Break out our friend google and see if you can find out what is going on. Briefly explain what you discover.

_This file is not a regular file. It is a feature implemented with bash that allows us to mess with the TCP connections directly from shell._

### NMAP

Nmap default scan:
Begin a new wireshark session.  Run a default scan against 10.0.5.31

-> sudo nmap 10.0.5.31

### Deliverable 4. 

Provide a screenshot showing your nmap output

You will notice right away that the default nmap scan begins by an ICMP echo request, a SYN to 80 and 443 and an ICMP timestamp request.  It then SYN scans 1000 popular ports.  To see how it behaves against a given port, find one reported to be open (different from the example and observe the TCP FLAGS being invoked by client and server.  The following image shows the server responding with a SYN/ACK (meaning the port is open) similar to the one below.

![ss1](https://github.com/user-attachments/assets/4737eb99-911f-4200-9bdf-b400e222777f)


### Deliverable 5. 

find another open port, create the appropriate display filter and submit a screenshot similar to the example (but with another port).

 
Nmap single port:
Restart a new wireshark capture and clear any display filters.  Run the following command:

-> sudo nmap 10.0.5.31 -p 3389

Look for traffic to and from port 3389.  Anything else is part of the default host discovery process.
Run the same command without sudo

Below is with sudo (sudo nmap 10.0.5.31 -p 445)

![ss2](https://github.com/user-attachments/assets/98f06009-c00e-4e54-8c3e-c4cd89e54c49)

Below is without Sudo (nmap 10.0.5.31 -p 445)

![ss3](https://github.com/user-attachments/assets/f85ce4e0-411f-4f4a-9e72-0ae31ddaa561)

### Deliverable 6

Describe the differences:

* One major difference between the two is that there is no RED TCP packet.
* I do not see an ICMP packet when I run the command without sudo

### Deliverable 7

 Add the -Pn flag and provide a wireshark display.  You should have a total of 3 packets and evidence of a simple SYN scan similar to the one below.

It is apparently supposed to have 3 packets but it only has 2

![ss4](https://github.com/user-attachments/assets/b1e5456f-2e42-4aeb-8605-0ad5f87884ed)

I decided to change the port I picked, and that different port (445 to 443) gave me 3 packets:

![ss5](https://github.com/user-attachments/assets/43f7eea1-e115-4335-8c99-196abcff9766)

### Deliverable 8

Scripts/Code provided in a different section in my github :) 
or [click here](https://github.com/Sebastiand157/SEC-335/blob/main/week2/portscanner.sh)