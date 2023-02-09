Assignment: Build and observe communication in a simple network with two networks.

## Helpful Steps:

 ### Use of "Simulation Mode"
 * Simulation Mode is a good way to visualize how packets move in a network. When clicking the simulation tab at the bottom right, and make devices communicate you can pause the packets on every hop. Clicking the packets reveals routing information as well as an OSI summary.

 ### How to save router configs:

 * Click your router, under Global, click settings, in the NVRAM row, click the save button. This can also be done in the cli by copying your running config to the startup config.


 ### Tips and Tricks:

```
no shutdown
```
 * This command brings specified interface back up after issuing changes

```
copy running-config startup-config
```
 * This command copys your current router config the startup config overriding the previous startup with your current. 
