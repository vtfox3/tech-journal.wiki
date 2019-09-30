## PuTTy

* on ad01 machine, navigate to server manager --> local server 
* find ie enhanced security configuration
* disable ie enhanced security config for admins
* install puTTy - choose 64 bit
* connect using PuTTy - 
* hostname: **dhcp01-james**
* port: 22
* open and log in
* _sudo yum install dhcp_
* sudo -i
* vi/etc/dhcp/dhcpd.conf
* _subnet 10.0.5.0 netmask 255.255.255.0 {_
* INDENT _option routers 10.0.5.2;_
* INDENT _option subnet-mask 255.255.255.0;_
* INDENT _option domain-name "james.local";_
* INDENT _option domain-name-servers 10.0.5.5;_
* INDENT _range 10.0.5.100 10.0.5.150;_
*}
* `IN CASE THIS BREAKS` --- Amber
* save file
* systemctl start dhcpd
* systemctl status dhcpd
* systemctl enable dhcpd
* firewall-cmd --list-all 
* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* firewall-cmd --list-all -> should see ssh dhcpv6-client dhcp
* exit until out of putty

## Windows 10 client
* ethernet0 status --> eth0 properties --> ipv4 properties
* set wks01 to auto for ip and dns in ipv4 properties
* cmd --> ipconfig /all
* dhcp server as 10.0.5.3 should display
* domain: james.local
* netmask: 255.255.255.0
* gateway: 10.0.5.2
* dns: 10.0.5.5

## back to PuTTy
* sudo cat /var/log/messages | grep wks01-james 

## wireshark
* to release current dhcp use _ipconfig /release_

[[WALKTHROUGH5]]