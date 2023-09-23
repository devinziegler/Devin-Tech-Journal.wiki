Assignment: DHCP

Objectives: Install and configure DHCP service on CENTOS.

 ### Remoting into a system:

 #### SSH:
To use SSH open a terminal and type the following command:
```
ssh <user_name@hostname
```

 #### PUTTY:
PuTTY can be downloaded here: [chiark.greenend.org.uk](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

PuTTY is pretty straight forward and the setup is similar to the ssh command listed above. Instead of putting the username in, all you need is a the system hostname. 

 ### DHCP:

 #### Installing DHCP:
The following command will install the DHCP package:
```
yum install dhcpd -y
```
 #### Configuring DHCP:
Becoming the system user for a brief time using the following command:
```
sudo -i
```
This is helpful when you are doing work that requires elevated privileges for a long period of time. Don't forget to `exit` when finished.

 * This is the path to the target config:

```
/etc/dhcp/dhcpd.conf
```
 * The following information is required in dhcpd.conf
```
subnet <network_address> netmask <netmask> {
     option routers <default_gateway
     option subnet-mask <subnet_mask>
     option domain-name <domain_name>
     range <first_usable> <last_usable>
}
```
Lease time can be added to the config as well:
```
default-lease-time <timeinseconds>
max-lease-time <timeinseconds>
```
 #### Starting DHCP service:
Start the service:
```
systemctl start dhcpd
```
View DHCP service status:
```
systemctl status dhcpd
```
Start service on boot:
```
systemctl enable dhcpd
```
 #### Firewall Configuration to allow DHCP:
list default firewall rules:
```
firewall-cmd --list-all
```
Add DHCP service to the firewall rules:
```
fiewall-cmd --add-service-dhcp --permanent
```
command output should be success.

 * Configure workstation so it uses DHCP. 

 ### DHCP Options:
 * These options can be added to the dhcpd.conf file and allow for some cool features.
 ####


