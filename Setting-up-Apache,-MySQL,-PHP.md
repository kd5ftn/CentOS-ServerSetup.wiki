For this application, we'll use this server to host websites for a variety of domains.

##Install the Basic Web Server group

`sudo yum groupinstall "Basic Web Server"`

###Open up HTTP and HTTPS ports in FirewallD
```
sudo firewall-cmd --add-service=http  --add-service=https --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

###Startup Apache
`sudo systemctl start httpd.service`

Locate your public ip address:

`ip addr`

Test for access to the Apache default page with:

`http://ip-address` in your web browser.

If all looks good, set Apache to automatically startup on boot:

`sudo systemctl enable httpd`


##Install MySQL