* for dhcp01, set network so lan segment is using sys255-b-lan-james.fox
* default root password for ceontOS is Ch@mpl@1n!19
* same username and password as fw01
* check if ip is already set --> ifconfig
* type nmtui
* select _edit a connection_
* select **ens192**
* change ipv4 to _manual_
* address: 10.0.5.3/24
* gateway: 10.0.5.2
* dns server: 10.0.5.5
* search domain: james.local
* check _automatically connect_
* system host name: dhcp01-james
* quit
* systemctl restart network
* exit
* log back in as root
* useradd james
* passwd james xxCroxxxTTxxxxAxx
* usermod -aG wheel james
* exit
* log in as james
* test network --> ping google.com, ad01-james, fw01-james
* wks01 --> ping dhcp01-james

## ssh remote access from ad01
* ssh james@dhcp01-james
* yes
* log in as james


[[WALKTHROUGH4]]