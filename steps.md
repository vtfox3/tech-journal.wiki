* If there is no netplan in your /etc directory, create one using _netplan generate_
* To edit this netplan file, use _sudo vim /etc/netplan/[filename].yaml_
* Make changes to the ethernet section necessary:  
  [ethernet name]:  
                 dhcp4: no  
                 dhcp6: no  
                 addresses: [ip address of your choosing]  
                 gateway4: _gateway address_  
                 nameservers:  
                         addresses: [8.8.8.8, 8.8.4.4]
* Once this is done, _sudo netplan apply_, and _ip a_ -- your new ip should be here