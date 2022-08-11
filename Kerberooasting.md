Kerberoasting is a popular attack on the Kerberos authentication service that uses Kerberos's ticket system to gain access to the password hashes for the service accounts associated with said hashes. The reason we're allowed to send this request is because we are already authenticated as a valid domain user when we employ this attack type, therefore its most useful as a pivoting or privilege escalation tool. 

All examples provided where done on a machine that I had express permission to access via the tryHackMe website, do not attempt any attacks found on this blog on instruction which you do not have permission to use.

I used the tools in the impacket suit in order to execute a remote Kerberoasting attack. Specifically the GetUserSPNS script in the examples directory, which attempts to find service principle names associated with normal user accounts.  

![image](https://user-images.githubusercontent.com/22461604/184163713-df5878ab-79bc-4277-9eb6-fea6c2dd8f18.png)

Syntax - 
python GetUserSPNS.py machine.name/Machine1:Password1 -dc-ip dc.ip.address.here -request

Which will return the controller service name, as well as a password hash.
![image](https://user-images.githubusercontent.com/22461604/184163749-a474a4e3-35c0-498c-bd0e-389787599de5.png)
(the password hash is quite long, but it will be beneath this part)

A kerberos password hash can be cracked in hashcat by specifying 13100 as the hash type. Syntax as follows:

![image](https://user-images.githubusercontent.com/22461604/184163941-c7cb2308-00ae-400f-ae67-6499c334acf7.png)

hashcat -m 13100 -a 0 hasFile.txt passwordList.txt

-m for hash type
-a 0 for list based brute force
In this case rockyou.txt was used

Once you've cracked the password hash  you have access to the service account, which may allow you to exfiltrate data, pivot to other accounts, grow your credential list, or otherwise access that which you shouldn't be able to. If the account is a domain admin you can now control the Kerberos ticketing system as well. 