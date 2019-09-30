# SERVER 2019

* Find and edit virtual machine properties for ad01
* adjust network adapter to sys255-lan-james.fox
* use default settings except: 
* product key -> later
* Admin password -- use xxCroxxxTTxxxxAxx (this will be the domain admin's password in the future)
* from start menu type **server manager** 
* go to local server
* in **ethernet properties** set the following: 
* IP address: **10.0.5.5**
* Netmask: **255.255.255.0**
* DNS: **10.0.5.2**
* if discoverable option shows up select Yes for those systems on your LAN
* time should be set to UTC-5:00 Eastern Time
* computer name: **ad01-james**
* **reboot vm**
* in powershell: _whoami_, and ping _google.com_ to make sure everything works

# ADDS **if it isn't installed**

* open server manager from the start menu, in manage menu --> select **add roles and features**
