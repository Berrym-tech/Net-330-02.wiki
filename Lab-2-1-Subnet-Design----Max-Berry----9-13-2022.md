# Commands
Enable
conf t
### All
vlan 100
name FacStaff
vlan 110
name Student
### East-Edge-02 Only
vlan 130
name StuLab1
### West-Edge-02 Only
vlan 140
name StuLab2
### Routing
ip routing
interface vlan 100
ip address 10.19.11.1 255.255.255.0

ip routing
interface vlan 110
ip address 10.19.8.1 255.255.254.0

ip routing
interface vlan 130
ip address 10.19.12.1 255.255.255.192

ip routing
interface vlan 140
ip address 10.19.12.65 255.255.255.192

# Description

In this lab, we had to use our knowledge of packet tracer, computers, and switches to create a complex network with vlans on it. We had to configure the entire network by only using the CLI or the Terminal. This allowed us to gain a better understanding of how to set up a network in the real world.