
 # Assessment Walkthrough


 ## 📖 Table of contents:
 
<details> 
   <summary>Systems and quick links</summary>

* [rw01/traveler](#Traveler)
* [fw01/edge01](#Edge01)
* [web01/nginx01](#Nginx01)
* [dhcp01](#DHCP01)

</details>

 # Traveler

<details>
   <summary>View Network Table</summary>

| Hostname | IP Address    | Default GW | Network |
| -------- | ------------- | ---------- | ------- |
| traveler | 10.0.17.47/24 | 10.0.17.2  | WAN     |

</details>


Traveler is a windows system now, not much configuration aside from networking is required.

**Original Lab Documentation can be found here:**
 * [Lab 1.1 Routing and DMZ](https://docs.google.com/document/d/1WGN_jorgIEbbGOlfimsTrTtkYE4enBA5tMgk8S6DCyk/edit?tab=t.0)

 # Edge01

🔥**In VCenter, Map all interfaces before configuring the system**

<details> 
   <summary> View Network Mapping Table</summary>

| Interface | IP Address     | Network    |
| --------- | -------------- | ---------- |
| eth1      | 172.16.50.2/29 | SEC350-DMZ |
| eth2      | 172.16.150.2   | SEC350-LAN |
| eth0      | 10.0.17.147/24 | SEC350-WAN |

</details>

All firewall configurations can be found here:
 * [Fw01 Config Files](https://github.com/devinziegler/Devin-Tech-Journal/tree/main/SEC-350/fw01)

General VyOS information can be found here:
 * [VyOS Firewall](https://github.com/devinziegler/Devin-Tech-Journal/wiki/vyOS-Firewall-Setup-and-Commands)

 # Nginx01
<details>
   <summary> Networking Table </summary>

| Hostname | IP Address     | Network |
| -------- | -------------- | ------- |
| nginx01  | 172.16.50.3/29 | DMZ     |

</details

🕸️**Installing NGINX**
1. Create firewall rule to allow temporary DMZ routing
```
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3y
```
> Make sure this rule is deleted when complete

2. 


 # DHCP01




 