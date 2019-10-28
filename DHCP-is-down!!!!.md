1) In server manager, click manage --> Add Roles and Features located in the top right hand corner
2) Select FS01-James.james.local under the Server Selection tab
3) Under Server Roles, select DHCP Server and click next until install
4) Once installed, open DHCP manager by right clicking on FS01-JAMES under the DHCP tab
5) Under the IPv4 tab, right click and choose New Scope - name this anything, I went with Scope as my title
6) Insert start IP address of 10.0.5.150 and end IP address of 10.0.5.200 with a subnet mask of 255.255.255.0
7) Follow this through until finish
8) Under Scope Options tab, right click 003 Router and select properties, make sure IP address is set to 10.0.5.2
9) In Powershell, type ipconfig/release and ipconfig/renew, then check to make sure everything is in order with ipconfig/all. This should display james.local DNS suffix and the correct dhcp server and gateway should appear.