### Commands Used
* ip route 0.0.0.0 0.0.0.0 192.168.2.1
* default-information originate
* redistribute ospf 1
* router bgp (AS_Number_for_Router)
* (config-router) neighbor (ip_of_peer) remote-as (as-number_of_peer)
* sh ip route
* network (Network address) mask (Subnet mask for Network)
### This Lab
In this lab, we had to finish configuring a network through BGP. We had last left on creating an OSPF portion in packet tracer but now we needed to finish it by configuring multiple networks with BGP.