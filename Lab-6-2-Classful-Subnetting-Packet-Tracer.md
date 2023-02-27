Assignment: Split a network into three, and connect the systems accordingly.
 
## Problems Encountered:
### Subnet IP calculations were off:
 * This was solved by going back to the google sheet and re-formatting the document

##Enabling RIP routing:
### RIP allows routers to advertise the systems in that subnet.
```
router rip
```
This command puts you into the rip router config mode.

```
network <networkIP>
```
This command sets the network to your network address for the router.
