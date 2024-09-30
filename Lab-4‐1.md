
# 1. MLS Switch Config
### Configuring hostname
```
hostname <name>
```
>Sets the hostname of the system in our case West-MLS

### Enable Routing
```
ip route
```
> Enables routing on a layer 3 switch

### Define Vlans
```
vlan 200
```

```
name Central Clinic
```
> In this example, vlan 200 will be the `Central Clinic`

 ```
 vlan 210
```

```
name Central Admin
```
> In this example, vlan 210 will the `Central Admin`

### Assign Ports
Go into the interface for port to configure. In this case, both ports are going to be trunked.
```
switchport trunk encapsulation dot1q
```
 * Switch the port to trunk
 ```
 switchport mode trunk
```

### Assign Gateway IPs
To edit vlan ips run the following:
```
interface vlan 200
```
> Goes into the interface to edit, in this case vlan 200

### Assing IP
To assing a gateway ip to a vlan, run the following:
```
ip address 192.168.20.1 255.255.255.0
```
> In this example, the gateway ip is `192.168.20.1` and netmask `/24`

