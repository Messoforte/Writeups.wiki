Hack the box's Trick is a short exploration of how different enumeration techniques must be combined to achieve exploitation. 

To start with we scan the box with nmap, my current preferred methods are -sC -sV -O. I usually start by scanning the default 1000 ports to get started relatively quickly, though you can use -F if you'd like to go faster. Once I've got a few options to work with freely I start a full scan to account for the ports I've missed. 

The raw results of the initial scan are as follows:
![image](https://user-images.githubusercontent.com/22461604/196046132-6bca90b4-67bc-40f1-8c9e-72a915b91984.png)

Always be sure to save your nmap results to a file. 


