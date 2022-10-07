### Commands to create a pool
* conf t
* ip dhcp pool vlan100-Facstaff
* network 10.19.11.0 255.255.255.0
* dns-server 0.0.0.0
* default-router 10.19.11.1
* lease 200
### Commands
* interface vlan 100
* ip helper-address 10.19.10.2

Ran into no issues while doing this lab

