 ## Ubuntu Network Configuration

Ubuntu is a Debian based distribution of Linux. Setting a static IP can be done though netplan. This will outline a basic netplan condfig for a static IP, as well as hostname configuration. I will also outline some basic user and group commands that I found were different from Centos. 

The first command I will go over is changing the hostname. This can be done through the hostname ctl command which I think is also a command on Centos.
```
hostnamectl set-hostname <new_host_name>
```

To set a static IP we will need to edit the netplan config file here:
```
/etc/neplan/00-installer.yaml
```
Here is a resource to a good config that worked for me: [linuxconfig.org](https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux) I will also provide my example config in a snip below:
![tech_journal_example](https://github.com/deivnziegler/Devin-Tech-Journal/assets/113952618/9fe324dc-eaf9-480f-97d7-76aed3346e6e)
