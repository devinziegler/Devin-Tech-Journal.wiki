```
  /$$$$$$  /$$$$$$$$  /$$$$$$                       /$$$$$$  /$$$$$$$   /$$$$$$ 
 /$$__  $$| $$_____/ /$$__  $$                     /$$__  $$| $$____/  /$$$_  $$
| $$  \__/| $$      | $$  \__/                    |__/  \ $$| $$      | $$$$\ $$
|  $$$$$$ | $$$$$   | $$             /$$$$$$         /$$$$$/| $$$$$$$ | $$ $$ $$
 \____  $$| $$__/   | $$            |______/        |___  $$|_____  $$| $$\ $$$$
 /$$  \ $$| $$      | $$    $$                     /$$  \ $$ /$$  \ $$| $$ \ $$$
|  $$$$$$/| $$$$$$$$|  $$$$$$/                    |  $$$$$$/|  $$$$$$/|  $$$$$$/
 \______/ |________/ \______/                      \______/  \______/  \______/ 
```

 # Table Of Contents:

 **See all relevant config files [here](https://github.com/devinziegler/Devin-Tech-Journal/tree/main/SEC-350)**
<details>
  <summary>All Journals for SEC - 350</summary>
* test
</details>
 * [vyOS Firewall](https://github.com/devinziegler/Devin-Tech-Journal/wiki/vyOS-Firewall-Setup-and-Commands)
 > Initial Firewall setup and useful commands

 * [Lab 1.1 Routing and DMZ](https://github.com/devinziegler/Devin-Tech-Journal/wiki/Lab-1.1-Routing-and-DMZ)
 > Journal for initial environment setup as well as `rsyslog` setup

 * [Lab 2.1](https://github.com/devinziegler/Devin-Tech-Journal/wiki/Lab-2.1-Standardizing-on-Time)
 > journal for standardizing time zone on systems

 * [Lab 2.2](https://github.com/devinziegler/Devin-Tech-Journal/wiki/Lab-2.2-%E2%80%90-Syslog-Organization)
 > journal for setting up mgmt01, ssh keys etc...

 * [Lab 3.2](https://github.com/devinziegler/Devin-Tech-Journal/wiki/Lab-3.2-Wazuh)
 > Journal for setting up wazuh (manager and agent)

 * [Lab 4.1](https://github.com/devinziegler/Devin-Tech-Journal/wiki/Vyos-Firewall-Rules-and-Troubleshooting)
 > Journal for configuring and toubleshooting firewalls, zones, and rules

 # IP Addresses Assignments:
 |            10 |         fw01,edge01        |             |              | web01,nginx |    log01    |     jump    |        rw01,traveler       |     wks01     |    fw-mgmt   |              | mgmt01(linux) |  wazuh(mgmt)  | mgmt02(windows) |       ca      |
|--------------:|:--------------------------:|:-----------:|:------------:|:-----------:|:-----------:|:-----------:|:--------------------------:|:-------------:|:------------:|:------------:|:-------------:|:-------------:|:---------------:|:-------------:|
| User          | WAN/24(Different for each) |    DMZ/29   |    LAN/24    |    DMZ/29   |    DMZ/29   |    DMZ/29   | WAN/24(Different for each) |     LAN/24    |    LAN/24    |    MGMT/28   |     LAN/24    |    MGMT/28    |     MGMT/28     |    MGMT/28    |
| devin.ziegler |         10.0.17.147        | 172.16.50.2 | 172.16.150.2 | 172.16.50.3 | 172.16.50.5 | 172.16.50.4 |         10.0.17.47         | 172.16.150.50 | 172.16.150.3 | 172.16.200.2 | 172.16.150.10 | 172.16.200.10 |  172.16.200.11  | 172.16.200.12 |
|               |                            |             |              |             |             |             |                            |               
                                                                                
                                                                                
