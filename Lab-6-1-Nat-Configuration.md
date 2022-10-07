### Commands Used
* Enable
* Conf T (Get into Config Mode)
* Hostname (Change the Hostname)
* Interface Fastethernet 0/0 (Get into config for fastethernet)
* ip address 0.0.0.0 0.0.0.0 (Set the IP for fastethernet)
* no shutdown (Change the state to up)
* exit (Exit out of config-if)
* Clock rate 64000 (Change the clock rate of serial interface)
* bandwidth 64 (Change the bandwidth)
* ip route 30.0.0.0 255.0.0.0 20.0.0.1 (Configure routing)
* ip nat inside (Defining inside nat)
* ip nat outside (Defining outside nat)
* ip nat inside source static 10.0.0.2 50.0.0.1 (Creating a static rule)

### Summary
We were tasked to set up NAT configurations on a network and I did it successfully