# Lab 5.1: Password-Guessing

_Disclaimer - The following information was taking from Champlain college course SEC-335_

💡Last week, during an exploit demonstration, we performed a hydra attack against the samwise account on cupcake.  This week, we will extend this sort of informed guessing attack against another target.  Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.  This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results.  

Scenario
10.0.5.21 has a listing of bios that can in turn be used in information gathering.  If successful you can gain access to hidden resources and possibly a login or two.

NSLookup
Remember, that trick of using a specific DNS server (the one on shire), to lookup a hostname or reverse lookup an IP address?  The host we are interested in has the IP of 10.0.5.21.  Use nslookup or another comment to determine the actual hostname of the system as provided by DNS.

Deliverable 1. Provide a screenshot that shows the lookup and reported hostname.

![ssd1](https://github.com/user-attachments/assets/253653a4-753e-4155-959e-e8d5ec13135c)

Password Guessing
Running some quicker tests to try and uncover a few accounts that may be using easy-to-guess passwords may provide a simple initial foothold.  We will come back to other password-cracking techniques later in the exploit stage - as many of them are more beneficial once you have some access to the systems.

 

Hacking the Shire Staff

Wordlists and Dictionaries

Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization.

cewl
The Custom Wordlist Generator(cewl) included in Kali, crawls websites and creates a custom wordlist.  Spend some time reading the man page.  You will need to play with the depth flag to single out a member's biography.  Cewl has some issues and we will work through them as they appear.

Use cewl to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo and Samwise from [http://10.0.5.21/biosLinks to an external site.](http://10.0.5.21/bios) .Make sure you crawl the full page as opposed to the shortened version.

In the interest of time, we will be making a small list.  To do so:

Pay attention to unique/interesting words
Passwords will come from Proper Nouns on the bio pages
Create a separate wordlist for each staff member member
Create a smaller variant of the original where you've trimmed out words that will not likely be a password. (The, and, is, from….)
Mangling the Wordlist
Making variants of your list of plaintext words is useful.  Cagey users want an easy to remember password but they also want to obfuscate it just a bit to feel secure.

rsmangler
rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags.

Read the man page for rsmangler: Note that switches disable certain "mangles"
Select the 4-5 most unique words for each of the target users (so, create 4 lists total)
Run rsmangler on each list - in the interest of time

password sizes will range from 9-12 characters (use min/max)
Ideally, you should have a list under 1,500 entries
The linux "wc" command (aka word count) can show you how many lines are in a file
Record the command you used
Here's an example source and mangled wordlist counts, you want to keep yours of similar size or smaller.

![ssd2](https://github.com/user-attachments/assets/86e188fe-01eb-4a6e-8a1b-b860ab6d01e9)


Note:  the list to be mangled needs to have a newline at the bottom of it.  When you look at it in nano, make sure there is a line after the last word.


Password Guessing

Target Server: 10.0.5.21

Deliverable 2. Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. Provide a screenshot of both your command and results.

![ssd3](https://github.com/user-attachments/assets/9a86af5e-c959-4925-8c67-894f4a51a0cf)

Deliverable 3. Let's see if we can get a little more information on your website such as hidden directories. Research the dirb command and run it against the webserver.  Turn off recursion.   Provide a screenshot of anything secret you've found.

Part 1:

![ssd4](https://github.com/user-attachments/assets/b6acd886-b75e-412a-838e-7f01e44411d0)

Part 2:

![ssd5](https://github.com/user-attachments/assets/e0244eeb-09cd-401a-80ea-65343e12d8fe)

Deliverable 4. Provide a screenshot that displays a prompt when attempting to access a protected directory.

💡 Kali has multiple tools to script password guessing logins. Medusa, ncrack and hydra are all options. Take a few minutes to assess all three tools and pick one.  Feel free to try another tool, though hydra should work for this lab (tested and verified).

![ssd6](https://github.com/user-attachments/assets/249502df-e50b-497b-b525-bbf014a64e98)

Deliverable 5:

For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)


Brute Forcing System Accounts

Brute-forcing web logins can be much faster than some other services.  SSH, for example, will often tear-down sessions after 3 failed logins which can slow down password guessing attacks.

The target server also has SSH login accounts for the same staff members though their names are formatted first.lastname. (pippin is a nickname (not a first name) and wouldn't be used) 

### Frodo Word List:

* Brandywine
* Bildo
* Pippin
* Strider

### Pippin Word List:

* Fellowship
* Pelennor
* Hobbiton
* Pippin

### Bildo Word List:

* Bilbo
* Sting
* Rivendell
* Shire

### Results


![de1](https://github.com/user-attachments/assets/337249ef-47cc-4116-9c0e-c27c00ebd25c)

![de2](https://github.com/user-attachments/assets/177e3e20-4fff-405d-a606-ec6f2712339a)

![de3](https://github.com/user-attachments/assets/71684f3e-03e1-43b3-b56e-fb6e4ec08237)



