Hack the box's Trick is a short exploration of how different enumeration techniques must be combined to achieve exploitation. 

To start with we scan the box with nmap, my current preferred methods are -sC -sV -O. I usually start by scanning the default 1000 ports to get started relatively quickly, though you can use -F if you'd like to go faster. Once I've got a few options to work with freely I start a full scan to account for the ports I've missed. 

The raw results of the initial scan are as follows:
![image](https://user-images.githubusercontent.com/22461604/196046132-6bca90b4-67bc-40f1-8c9e-72a915b91984.png)

Always be sure to save your nmap results to a file. 

In our scan we see several ports of interest. SMTP, DNS, and of course, HTTP. Nmap has already done some of the enumeration for us thanks to the -sC(defualt scripts command. Let's go through the ports in order. 

![image](https://user-images.githubusercontent.com/22461604/196046247-c9bc7f77-5f6b-481b-ad31-f06b38a0ffe4.png)
SMTP (mail service) has had several commands enumerated. The most interesting command here is the VRFY command, which can be used to enumerate users on a service using automated scripts. Unfortunately I did not end up using any of them in this test. 

![image](https://user-images.githubusercontent.com/22461604/196046310-b15c74fa-e67b-4c68-b9f1-709f66994366.png)

Public facing TCP DNS ports are always a red flag. Usually this indicates a misconfiguration that might allow for a DNS Zone transfer from a remote host. A service that should normally only be allowable internally. 

Finally we have our web server

![image](https://user-images.githubusercontent.com/22461604/196046367-7456c144-ac97-435a-9fab-27a4622a604e.png)

The nginx version number is not immediately vulnerable to any known exploits, however a web server often has far more to offer than just the services running on it. 
