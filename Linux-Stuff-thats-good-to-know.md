**Add user and set password and then add them to wheel**
Add user: adduser <name>
Set password: passwd <password>
Add user to wheel: usermod -aG wheel <username>

**Setup netowrking**
Start nmtui application
Important note: subnet masks must be entered through cider notation along with the IP address. For example, 10.0.5.5/24.

**Disable SSH Root Login**
Open '/etc/ssh/sshd_config'
Uncomment or change '#PermitRootLogin yes' to 'PermitRootLogin no'