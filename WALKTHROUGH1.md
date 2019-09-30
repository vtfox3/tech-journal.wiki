#OpnSense fw01
* On Vshpere, **right click** on _fw01-sys255-james.fox_ and select **settings**  
* First network adapter needs to be **WAN** and second needs to be **LAN-james.fox**  
* Boot fw01  
* username == root
* password == Ch@mpl@1n!19
* Select **1** -- assign interfaces
* **DO NOT** configure VLANS now
* Change WAN name to **em0**
* Change LAN name to **em1**
* When prompted for additional interfaces, just press **Enter**
* When prmpted to proceed, do so
* Select **2** -- set interface IP address
* Select **2** -- select WAN interface
* **DO NOT** use DHCP to configure WAN IPv4 address
* Enter address of **10.10.17.138**
* 24 bit subnet mask
* For WAN, upstream gateway is **10.0.17.2**
* Use **10.0.17.2** as IP name server 
* When asked about DHCP respond **no**
* Press **Enter** to bypsss IPv6 configuration
* When asked about HTTP for the GUI, respond **no**
* Select **2** -- Set Interface IP address
* Select **1** to select LAN interface
* Still not using DHCP 
* LAN address is **10.0.5.2**
* Using a 24 bit subnet mask
* No upstream gateway, so press **ENTER** to skip
* No DHCP
* Press **ENTER** to bypass IPv6 config
* **DO NOT** enable LAN DHCP server
* **DO NOT** revert to HTTP

# Windows 10 wks01
* Set network adapter to **LAN-james.fox**
* Turn on wks01
* **MAKE AN ADMIN USER**
* In windows search bar, type account -- choose **Manage your account**
* Choose sign-in options and add a password -- make it (xxCroxxxTTxxxxAxx)
* Choose **Other people** and create a new user
* Username == **james.fox-loc**  
Full name == james fox  
Description == james.fox Local account  
Password == (xxJaxxxFxxxxxx) **uncheck user must change password box**


