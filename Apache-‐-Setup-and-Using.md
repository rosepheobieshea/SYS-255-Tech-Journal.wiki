**Install and Setup**
1. Install Apache
> dnf install httpd

2. Enable httpd daemon to boot on startup
> systemctl enable httpd

3. Start service
> systemctl start httpd

4. Check httpd status
> systemctl status httpd | grep -i "active"

5. Allow httpd through the firewall
> firewall-cmd --permanent --add-port=80/tcp

6. Reload firewall config
> firewall-cmd --reload

To check error log:
> journalctl -u httpd

Root webserver directory:
> /var/www/html