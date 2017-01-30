Following excellent guide from Digital Ocean: https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-centos-7

###Setup Debian style virtual host folders

```
sudo mkdir /etc/httpd/sites-available
sudo mkdir /etc/httpd/sites-enabled
```

Edit **`/etc/httpd/conf/httpd.conf`**

To disable requests directly to this IP, add these lines to the end of the file:
```
<VirtualHost *:80>
    <Location />
        Deny from all
       	Options None
        ErrorDocument 403 Forbidden.
    </Location>
</VirtualHost>
```

Then, to make use of the new config files, add this line to the end of the file:
`IncludeOptional sites-enabled/*.conf`

Store your virtual hosts in **`/etc/httpd/sites-available/`**:

`sudo nano /etc/httpd/sites-available/example.com.conf`

A sample configuration that includes per host logging is:
```
<VirtualHost *:80>

    ServerName www.example.com
    ServerAlias example.com
    DocumentRoot /var/www/example.com/public_html
    ErrorLog /var/www/example.com/error.log
    CustomLog /var/www/example.com/requests.log combined
</VirtualHost>
```

Enable the site with a symbolic link:

`sudo ln -s /etc/httpd/sites-available/example.com.conf /etc/httpd/sites-enabled/example.com.conf`

Reload Apache:

`systemctl reload httpd`
