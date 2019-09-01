_OpnSense is an open source, free, firewall and remote routing software_
1. Select 2 to Set interface IP Address
* Select 2 again to pick the WAN interface
* Do not use DHCP to configure the WAN IPv4 address
* Enter your address of 10.0.17.x, where X is your assigned /24 octet
* You are using a 24 bit subnet mask
* For the WAN, your upstream gateway is 10.0.17.2
* Use the gateway as your IPv4 name server as well
* We will not be using IPv6, respond no when asked about DHCP.
* Press <ENTER> to bypass IPv6 configuration
* When asked about HTTP for the GUI, respond no (we want to use secure https)
2. Select 2 again to configure the other Interface's IP Address
* Select 1 to pick the LAN interface
* We are not using DHCP
* Your LAN IP Address is 10.0.5.2.  This is the same for every student.
* You are using a 24 bit subnet mask
* You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
* No DHCP
* Press <ENTER> to bypass IPv6 configuration
* Do not enable a LAN DHCP Server
* Do not revert to H
