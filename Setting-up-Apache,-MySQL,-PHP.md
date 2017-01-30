For this application, we'll use this server to host websites for a variety of domains.

Further reading: https://www.linode.com/docs/websites/lamp/lamp-on-centos-7

##Install the Basic Web Server group

`$ sudo yum groupinstall "Basic Web Server"`

###Open up HTTP and HTTPS ports in FirewallD
```
$ sudo firewall-cmd --add-service={http,https} --permanent
$ sudo firewall-cmd --reload
$ sudo firewall-cmd --list-all
```

###Startup Apache
`$ sudo systemctl start httpd.service`

Locate your public ip address:

`$ ip addr`

Test for access to the Apache default page with:

`http://ip-address` in your web browser.

If all looks good, set Apache to automatically startup on boot:

`$ sudo systemctl enable httpd`

##Install MySQL/MariaDB
Further reading: https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7

```
$ sudo yum install mariadb-server
$ sudo systemctl start mariadb
$ sudo systemctl status mariadb
$ sudo systemctl enable mariadb
```

MariaDB includes a security script to change some of the less secure default options for things like remote root logins and sample users. Use this command to run the security script:

`$ sudo mysql_secure_installation`

Test the server:

`$ mysqladmin -u root -p version`


##Install PHP

`$ sudo yum install php php-pear php-mysql`
