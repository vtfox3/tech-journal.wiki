## SERVER 2019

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

## ADDS if it isn't installed

* open server manager from the start menu, under manage menu --> select **add roles and features**  
**Next steps apply for only those screens where non-default configuration is required**
* Within Server Roles, select Active Directory Domain Services -> add features and **check off** active directory domain services
* choose restart destination server option, and select yes on confirmation dialogue
* click red flag with ! and click **promote this server to a domain controller**
* maneuver to deploy configuration on the left hand side and select **add new forest**
* enter root domain name as james.local
* DSRM password set as xxJaxxxFxxxxxx
* installation happens w/ a reboot, sit back and relax for a sec
* once reboot is done, log back in as **domain admin** (JAMES\Administrator) as opposed to local admin
* server manager --> dns --> ad01 context menu, select dns manager
* find and expand forward lookup zone
* select james.local
* select new host (A or AAAA)
* name: **fw01-james**
* ip address: **10.0.5.2**
* check off create associated pointer record
* select add host + ignore error
* select reverse lookup zones, right click on this, and select new zone
* click next until network id --> 10.0.5
* follow instructions until finished
* click fw01-james
* select box for update associated pointer record
* choose apply and ok
* do the above 2 steps for ad01-james
* check that they're both in the reverse lookup zones
* server manager --> AD DNS --> select AD01-JAMES --> active directory users and computers
* james.local --> users --> new --> user
* create admin account 
* first name: James
* last name: Fox
* full name: James Fox (ADM)
* user logon name: james.fox-adm
* to finish making user, right click --> add to group
* object: **Domain Admins**
* repeat last 6 steps but make james.fox account w/o admin privileges

## wks01 joining james.local

*  set wks01's dns to 10.0.5.5 (ad01's address) ...
* to do so, go to Ethernet0 status --> ethernet0 properties --> IPv4 properties
* preferred dns server: 10.0.5.5
* ping fw01-james.james.local
* ping james.local
* control panel --> system and security --> system --> computer name/domain changes --> domain: james
* sign in with james.fox-adm
* restart wks01 ---- should welcome to the james domain

[[WALKTHROUGH3]]