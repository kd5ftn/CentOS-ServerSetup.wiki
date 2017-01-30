#There's a few things I like to do when configuring SSH:

* Change the default port.
* Disable protocol 1 
* Disable root login
* Disable password login
* Confirm public key authentication config
* Setup two-factor authentication

###Other options 
* Explicitly specify users and groups to have SSH access
* Use Fail2Ban to temporarily ban repeat offenders
* Use Port knocking to add another "Security through obscurity layer", causing the port to show closed until a pre-specified series of ports are "knocked" in the right order with the right timing.

More details on SSH configuration from the CentOS Wiki: https://wiki.centos.org/HowTos/Network/SecuringSSH

#To start, Edit the sshd config file:

`$ sudo vi /etc/ssh/sshd_config`

##Change the default port
I know there's a lot of different views on security through obscurity, but from my experience, a SSH server on a non-standard port is going to get a lot less unauthorized traffic. Changing the port doesn't increase security, but it should keep my log files shorter.

`Port XX` Replace 'xx' with your favorite number. Keep it below 1024 to confirm the service is running as root.

**If using SELinux or FirewallD, follow the instructions to configure them for the new port after editing**

###Disable Protocol 1
Uncomment this line:
`Protocol 2`

##Disable Root Login
`PermitRootLogin no` 

##Confirm Public Key Authentication
Make sure sshd_config has both of these lines:
```
PubkeyAuthentication yes
AuthorizedKeysFile     %h/.ssh/authorized_keys
```

##Enable two-factor authentication
```
ChallengeResponseAuthentication yes
UsePAM yes
AuthenticationMethods publickey,keyboard-interactive
PasswordAuthentication no
```

###Setup Two-Factor Authentication
Using Google Authenticator's PAM Module here: https://github.com/google/google-authenticator-libpam

More details on setup here: https://arfore.wordpress.com/2016/08/28/configure-google-authenticator-on-centos-7/

If binary is available: `$ yum install google-authenticator`

It doesn't seem to be included in CentOS7 or EPEL, so we can build it from the source:

Dependencies:
* autoconf
* automake
* bind-utils
* gcc
* libtool
* make
* nmap-netcat
* ntp
* pam-devel
* unzip
* git

Install them with:
`$ sudo yum install autoconf automake bind-utils gcc libtool make nmap-netcat ntp pam-devel unzip git`


```bash
cd
git clone https://github.com/google/google-authenticator-libpam.git
cd google-authenticator-libpam
./bootstrap.sh
./configure
make
sudo make install
sudo ln -s /usr/local/lib/security/pam_google_authenticator.so /usr/lib64/security/pam_google_authenticator.so
sudo ln -s /usr/local/lib/security/pam_google_authenticator.la /usr/lib64/security/pam_google_authenticator.la
```

Change the contents of /etc/pam.d/sshd
```
auth    required        pam_google_authenticator.so echo_verification_code
account required        pam_unix.so
account required        pam_nologin.so
session required        pam_unix.so
```

> **Optional - Bypass 2FA for certain IPs**
>
> Add to top of  /etc/pam.d/sshd:
>
> `auth [success=done default=ignore] pam_access.so        accessfile=/etc/security/access-local.conf'
>
> Create  /etc/security/access-local.conf:
> 
> ```
+ : ALL : LOCAL
+ : ALL : allowed-ip-address or allowed-ip-range #EG: 10.0.1.1/24
- : ALL : ALL
```


Run google-authenticator as your login user
`google-authenticator`

###Reload SSHD with new settings

###If changed from the default port
####SELinux
If you're unsure if SELinux is being used, run:

`$ getenforce`

If you want to change the port on a SELinux system, you have to tell SELinux about this change.

`$ sudo semanage port -a -t ssh_port_t -p tcp #PORTNUMBER`


####FirewallD
If you're unsure if FirwallD is being used, run:

```
$ sudo su
$ firewall-cmd --state
```

Add a new service to FirewallD, that way we don't forget why this seemingly random port is open when we list the config.

`$ sudo nano /etc/firewalld/services/ssh426.xml` (Use your port number or other descriptor in the name

```
<?xml version="1.0" encoding="utf-8"?>
<service>
 <short>ssh426</short>
 <description>SSH on Custom Port</description>
 <port protocol="tcp" port="426"/>
</service>
```

Add the new port to FirewallD permanently, then restart the service, and confirm that it's been added:

```
$ sudo firewall-cmd --add-service=ssh426 --permanent
$ sudo firewall-cmd --remove-service=ssh --permanent
$ firewall-cmd --reload
$ firewall-cmd --list-all
```

###Restart SSHD

`$ sudo systemctl restart sshd && systemctl status sshd`
After running this, keep this SSH session active, and open a new shell to test logging in with the new settings.