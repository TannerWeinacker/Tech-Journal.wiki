## Enter this command
* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
### Join the domain
* realm join --user=tanner.weinacker-adm@tanner.local tanner.local
### To check
* realm list
* Also check Active Directory Users and Computers 