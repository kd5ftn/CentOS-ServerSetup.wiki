##There's a few things I like to do when configuring SSH:

* Change the default port.
* Disable protocol 1 
* Disable root login
* Disable password login
* Confirm public key authentication config
* Enable two-factor authentication

###Other options 
* Explicitly specify users and groups to have SSH access
* Use Fail2Ban to temporarily ban repeat offenders
* Use Port knocking to add another "Security through obscurity layer", causing the port to show closed until a pre-specified series of ports are "knocked" in the right order with the right timing.

More details on SSH configuration from the CentOS Wiki: https://wiki.centos.org/HowTos/Network/SecuringSSH

##To start, Edit the sshd config file:

`sudo vi /etc/ssh/sshd_config`

###Change the default port
I know there's a lot of different views on security through obscurity, but from my experience, a SSH server on a non-standard port is going to get a lot less unauthorized traffic. Changing the port doesn't increase security, but it should keep my log files shorter.

####Set new port number
`Port XX` Replace 'xx' with your favorite number. Keep it below 1024 to confirm the service is running as root.

####Tell SELinux about the new port
If you want to change the port on a SELinux system, you have to tell SELinux about this change.
`> semanage port -a -t ssh_port_t -p tcp #PORTNUMBER`

####Tell FirewallD about the new port
`> firewall-cmd --add-port 2345/tcp --permanent`

###Disable Protocol 1
`Protocol 2`, add or uncomment this line.

###Disable Root Login
`PermitRootLogin no`

## After editing sshd_config