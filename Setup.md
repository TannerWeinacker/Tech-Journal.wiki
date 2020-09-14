* Make sure that the network adapter is setup correctly (Assigning it to LAN)
* Start Server Manager, go to local server and assign the Ip Address, netmask, gateway, and DNS. If prompted to be discoverable select yes.
* Change Computer name to ad01-tanner
* Next select the manage menu and select "Add Roles and Features"
* When prompted for server roles select "Active Directory Domain Services"
* When promoting this server to a domain controller add a new forest named "tanner.local"
* After reboot go to the DNS manager, go to tanner.local and create a "New Host(A or AAAA) enter "fw01.tanner" at 10.0.5.2
* Select Reverse Lookup Zones and create a new zone. Create it for 10.0.5
* To update the PTR go back to the host that was just made and uncheck and recheck update associated pointer. 
* Exit the DNS manager and go to the AD DS and select "Active Directory Users and Computers" 
* Create two users. The first should be tanner.weinacker-adm, once this is created right click and select "add to a group" and add it to "Domain Admins"
* For the second user just create tanner.weinacker
* After this is all done change the wks01 DNS to the correct DNS (In the case of the lab it was 10.0.5.5
* Go to system and security, then system, then select change for the domain or workgroup. enter wks01-tanner as a member of the "tanner" domain. Then log into the -adm account that was just created.
* To check that this was done correctly go back to the ad system go back to the AD users and computers and select computers, in there you should see the wks01 station.



