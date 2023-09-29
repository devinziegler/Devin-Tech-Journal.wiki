Detailed layout of how I am going to complete the assessment and get a 100 super easy. 

### Configure Firewall:
Firewall configuration can be found here:

[Virtual Firewall Configuration](https://github.com/deivnziegler/Devin-Tech-Journal/wiki/Lab-01-%E2%80%90-Virtual-Firewall-and-Windows-10-Configuration)

#### General Guide:
 * Firewall needs two interfaces
 * WAN and LAN interfaces must match their given hardware addresses
 * Assign IP addresses and subnets to matching interfaces
 * Assign Default Gateway
 * Assign DNS

### Configure Windows 10 System:
For now I will set everything manually. Make sure the workstations interface is set to LAN 

#### Windows 10 config:
 * Set Hostname
 * Set IP and Subnet
 * Set default Gateway
 * Set DNS

 ### Configure Windows server:
For now I will configure everything manually like wks. Make sure the servers interface is set to LAN
 
#### Windows Server Config:
 * Set Hostname
 * Set IP and Subnet
 * Set Default Gateway
 * Set DNS

 ### Configure Linux:
This is the last system that I need on the network. Make sure interface is set to LAN.

 #### Linux config:
Detailed guide on how to set up Centos in terminal here: [Linux](https://github.com/deivnziegler/Devin-Tech-Journal/wiki/Lab-03-%E2%80%90-Linux)
 * Remember to make new user - DONT USE ROOT FOR EVERYTHING

 ### Configure services:
The order of service configuration will go as follows:
 * DNS + ADDS
 * DHCP
 * Group Policy

#### DNS + ADDS:
 Lab Documentation for ADDS can be found here: [Lab Documentation](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit#heading=h.2ijma45asmp2)
 For condensed general info tech [DSS ADDS Role](https://github.com/deivnziegler/Devin-Tech-Journal/wiki/Lab-02-%7C-DNS---ADDS-Role) Tech Journal




