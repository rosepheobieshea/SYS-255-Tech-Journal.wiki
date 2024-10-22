1. Install Prerequisites \
```dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd```

2. Join to domain \
```realm join --user=rose.davis-adm@ROSE.LOCAL rose.local```
*Note:* realm will error out if domain after username is not in caps, no idea why

3. Login \
To login to an ad account use the following syntax: \
```ssh user@domain.local@hostname```
