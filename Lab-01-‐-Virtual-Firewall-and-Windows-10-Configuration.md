Assignment: Lab 01 - Virtual Firewall and Windows 10 Configuration

This lab goes over how to set up a simple network, configure are pfsense firewall, and configure a windows 10 system. 

 ## Helpful steps (VMconfig):
 * Keep track of what networks you assign to your network adapters. Cross cabling is possible in a virtual environment. 
 
 ### Firewall Setup:
 #### Renaming interfaces and assigning MAC:
 * Select option one from the firewall terminal
 * Confirm the MAC addresses shown match the adapters they were assigned to.
 #### Setting up IP addresses for WAN Interface: 
 * For static address make sure to type address and subnet ex, `<yourip/24>`
 * Assign upstream gateway the same way. 
 #### Setting up IP addresses for LAN Interface: 
 * Process is the same just change IP

 ### Setting up IPv4 in Windows 10:
 * Make sure IP is compatible with the LAN subnet and isn't taken.
 * Assign proper subnet
 * Make default gateway firewall LAN IP.
 * Make DNS firewall LAN IP.



