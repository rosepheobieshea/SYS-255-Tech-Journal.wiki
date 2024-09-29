**fw01 Firewall/Router Configuration**

Verify MAC addresses match from vSphere to PFSense \
Select option (1) Assign Interfaces \
(n) for setup vlans \
WAN interface = em0 \
LAN interface = em1 \

```Select 2
Pick the WAN interface
Do not use DHCP for the WAN IPv4 address
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
When asked about HTTP for the GUI, respond no (we want to use secure https)
```

```Select 2
Pick the LAN interface
We are not using DHCP
Your LAN IP Address is 10.0.5.2.  This is the same for every student.
You are using a 24 bit subnet mask
You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCP
Press <ENTER> to bypass IPv6 configuration
Do not enable a LAN DHCP Server
Do not revert to HTTP
```

**now setup wks01** \
Do this now so you can access the webconfig for pfsense \

Change computer name \
```Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.
```

Setup *local* admin account \
```
open lusrmgr.msc

Create new user
right click on users folder and select new user
username: rose.davis-loc
fullname: rose.davis-loc
Desc: New Local Admin Acct
Enter password (duh)
Check password never expires.

Add user to admin group
right click on rose.davis-local, then click properties
goto Member Of then click add
Enter "WKS01-ROSE\Administrators"
Click okay (obvioulsy)
Logout and login again
```

Configure wks01 network settings \
```
IP: 10.0.5.100
Subnet: 255.255.255.0
Default Gateway: 10.0.5.2
DNS: 10.0.5.2
```

**finish config of fw01** \
```
from wks01's webbrowser open fw01's ip address (10.0.5.2)
login with the credentials: 
usr name: admin
password: pfsense
```