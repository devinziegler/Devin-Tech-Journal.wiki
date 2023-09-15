Assignment: MAC OUI and MAC Spoofing Lab

Objective: Understand the Organization Unit Identifier in the MAC address and observer the potential of MAC address spoofing.

Goals:

 * Identify and decode the MAC address OUI
 * Use a MAC changing tool to spoof a MAC address

 ### About MAC:
The first 24 bits of a MAC address for a network-connected device identify the specific vendor for that device.

<img src="https://wintelguy.com/img/mac-address-format.png" width="400" height="400" />

 * OUI lookup site: [Wireshark](https://www.wireshark.org/tools/oui-lookup.html)

 #### Spoofing MAC in Kali:
Mac changer command:
```
macchanger -m <OUI_NUMBER><MAC_REMAINDER> <INTERFACE>
```



