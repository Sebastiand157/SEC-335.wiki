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

*Not finished*