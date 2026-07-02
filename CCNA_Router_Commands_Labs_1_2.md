# CCNA Router Commands Cheat Sheet (Labs 1--2)

## 1. Enter Privileged Mode

``` bash
enable
```

## 2. Enter Global Configuration Mode

``` bash
configure terminal
# or
conf t
```

## 3. Change Router Name

``` bash
hostname R1
```

## 4. Configure an Interface

``` bash
interface gigabitEthernet0/0
# or
interface g0/0
```

## 5. Assign an IP Address

``` bash
ip address 10.2.2.1 255.255.255.0
```

General format:

``` bash
ip address <IP> <Subnet Mask>
```

## 6. Enable the Interface

``` bash
no shutdown
```

## 7. Disable the Interface

``` bash
shutdown
```

## 8. Exit Current Mode

``` bash
exit
```

## 9. Return to Privileged Mode

``` bash
end
```

Shortcut:

``` text
Ctrl + Z
```

## 10. Save the Configuration

``` bash
copy running-config startup-config

# Shortcut
write
# or
wr
```

## 11. View Running Configuration

``` bash
show running-config

# Shortcut
show run
```

## 12. View Startup Configuration

``` bash
show startup-config
```

## 13. Check Interface Status

``` bash
show ip interface brief
```

## 14. View Routing Table

``` bash
show ip route
```

## 15. Exclude DHCP Addresses

``` bash
ip dhcp excluded-address 10.2.2.1 10.2.2.9
```

## 16. Create a DHCP Pool

``` bash
ip dhcp pool OFFICE
```

## 17. Configure DHCP Network

``` bash
network 10.2.2.0 255.255.255.0
```

## 18. Configure Default Gateway

``` bash
default-router 10.2.2.1
```

## 19. Configure DNS Server

``` bash
dns-server 8.8.8.8
```

## 20. View DHCP Bindings

``` bash
show ip dhcp binding
```

## 21. View DHCP Pool Information

``` bash
show ip dhcp pool
```

## 22. Test Connectivity

``` bash
ping 10.2.2.10
```

## 23. Trace Packet Path

``` bash
traceroute 10.2.2.10
```

## 24. Display Command History

``` bash
show history
```

## 25. Display IOS Version

``` bash
show version
```

## 26. Display CDP Neighbors

``` bash
show cdp neighbors
```

## 27. Erase Startup Configuration

``` bash
erase startup-config
```

## 28. Reload the Router

``` bash
reload
```

------------------------------------------------------------------------

# Commands to Memorize

``` bash
enable
configure terminal
hostname
interface gigabitEthernet0/0
ip address
no shutdown
exit
end
show running-config
show ip interface brief
show ip route
copy running-config startup-config
ping
```
