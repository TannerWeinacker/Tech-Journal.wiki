## Setup on windows
* Go to the wks01 
* Go to network adapter settings and change the setting to obtain and IP address automatically and same for DNS
## Check
* Go to CMD and do an ipconfig /all
* You should see the DHCP server as the correct address that you set it to before
* Go back to PuTTY and enter this command
* sudo cat /var/log/messages | grep wks01-tanner
