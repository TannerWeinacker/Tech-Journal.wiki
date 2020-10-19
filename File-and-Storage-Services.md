
* Add Roles and Features to FS01
* Add File Server Resource Manager
* Run the Following Command in FS01 "netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes"

## Back to AD
* Go to File and Storage Services and click Shares
* Select New Share
* Choose the SMB Quick Share Option
* Choose the FS01 server and leave the select by volume options alone.
* Take note of the paths
* Assign Sales-Users group and Remove everyone else