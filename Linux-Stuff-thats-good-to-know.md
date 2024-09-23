**Add user and set password and then add them to wheel**
1. Add user: adduser <name>
2. Set password: passwd <password>
3. Add user to wheel: usermod -aG wheel <username>

**Setup netowrking**
1. Start nmtui application

Important note: subnet masks must be entered through cider notation along with the IP address. For example, 10.0.5.5/24.

**Disable SSH Root Login**
1. Open '/etc/ssh/sshd_config'
2. Uncomment or change '#PermitRootLogin yes' to 'PermitRootLogin no'