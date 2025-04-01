# Class Activity 10.1 - Linux - Permission Vulnerabilities

*Disclaimer - The following information is provided from the class SEC-335 from Champlain college*

Linux - Permission Vulnerabilities

suid programs

💡The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root.

![sd1](https://github.com/user-attachments/assets/d56e8b00-8756-4a53-9338-d78a03e6e441)

### Deliverable 1

Using the code above, create a file called effective_user.c and compile and execute the file as a normal user and using sudo. Provide a screenshot similar to the one below.

![ss2](https://github.com/user-attachments/assets/06986c7e-f829-42e2-8e1a-53171e5284a8)

Above is the provided one, below is the proof I completed it.

![ss3](https://github.com/user-attachments/assets/69746367-209a-40e1-9296-244e9036119c)

### Deliverable 2

What are the octal (numeric) permissions of the effective_user program? Using ls -l you should be able to calculate these permissions, you can also use the "stat" program as a shortcut. Remember r=4,w=2, x=1, and "-" is a 0

![ss4](https://github.com/user-attachments/assets/bf6fa5cb-ce26-4d43-b8dd-e9c0b5bcbc58)

The octal code is not intuitive.  The /usr/bin/passwd program has the suid bit set which means that the program runs with the owner's permissions (root).  This makes sense because when a normal user changes their password the /etc/passwd and /etc/shadow files must be changed.  Note the leading 4 in the octal code.  This indicates a suid executable (the 'x' is implied).

Below is my deliverable 2:

![ss5](https://github.com/user-attachments/assets/ed0050b1-9c9b-4c99-8f25-675e67368931)

### Deliverable 3

Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user. Provide a screenshot similar to the one below:

![ss6](https://github.com/user-attachments/assets/06e3fca3-697c-4454-9b2b-6824b1ebeebe)

The way I completed this deliverable was by running the two commands that were in comments in the very first screenshot.

These are the two commands:

![ss7](https://github.com/user-attachments/assets/a0cd1b1e-5638-44ca-8f0d-769d99d159db)

Lastly here is my proof I completed it:

![ss9](https://github.com/user-attachments/assets/7aa4aaa6-2c5d-4b4c-bc16-2a820ec2cbd7)


### Deliverable 4

Hit the internet and find a means to search for suid programs across your kali system. Do so as a normal user as this is a privilege escalation technique you might use. Make sure to document this. You will need to deal with permissions errors by piping those to /dev/null. Provide a screenshot showing your command and listing similar to that below. Your own sudo program should be in the list.

![ss8](https://github.com/user-attachments/assets/1801d035-ff0a-4d9b-b8ae-ce3395426813)

When I went online to try and figure out this command the only parts I knew were find /, and the end being null. After some research I was able to get to the command: "find / -perm -400 -type f 2>/dev/null" I was super close and I forgot that I had to change octal permission number from -400 to -4755 because that is what I had from the previous deliverable. With that change I was able to get this deliverable.

![ss10](https://github.com/user-attachments/assets/64451fab-233d-4418-a23f-f1915ada46ba)

### Deliverable 5

 A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.


The screenshot below is a reminder of how to get onto another system via SSH. This suid is not on our system so this is what you have to do:

![ss11](https://github.com/user-attachments/assets/c60b53c1-0bda-49e5-b251-ecb55e000d91)

Then I did the same thing I did for 4, but I put a filter of B since it states that it starts with B. I used grep in order to get this

![ss13](https://github.com/user-attachments/assets/e56b64dd-89fa-4668-82f1-e2637b462b28)

### Deliverable 6

 Consider the following screenshot. This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command.

![ss14](https://github.com/user-attachments/assets/25ca1b94-ae8a-40f8-87e9-9519a03223db)

The way I got this screenshot was by playing around with the format of the find command. I only knew that it started with find /etc. After roughly ten minutes of trial and error and I was able to figure out the following command below. (Note: The stat command helped me find that octal permission number which got me closer to finding the answer)

![image](https://github.com/user-attachments/assets/e49c5a40-997b-46a7-b60d-f27982fca908)

### Deliverable 7

 A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)

For this deliverable I did the same thing as 5 but changed the B to an S. I did get a ton of false positives, but after looking through the entire list carefully I found the answer.

![ss16](https://github.com/user-attachments/assets/2cad1599-c110-4e4f-ac4e-424505807bb3)

Deliverable 8

 Document your suid and world writable hunting techniques in your tech journal. You may have a need for them later. Provide a link to this technical article. No reflection is required.

Notes:

The Octal Permission Number can help you find a specific file.
stat is a command that can help you find it. It was used here in this lab and can be reference on how to use it above
Using grep along with the find / command can help you filter things much easier



