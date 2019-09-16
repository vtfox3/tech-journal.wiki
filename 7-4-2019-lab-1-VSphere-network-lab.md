_This Lab focused on creating a private LAN using the [[OpnSense]] firewall, which allowed a connection between the Local Area Network and the Wide Area Network via [[VSphere]]. When starting this lab, we began by editing our VM settings through OpnSense, changing our first network adapter to be assigned to WAN (the class network), and the second to be assigned to the LAN (the private network). Next, the Interface IP address was set for WAN and LAN. Using the Internet Protocol Version 4 [[TCP/IPv4]] panel on the Windows 10 machine, we inserted the class default gateway for the LAN 17(10.0.5.2), and the IP address for the WAN (10.0.17.xxx). Next, we navigated to the Windows 10 VM's LAN IP, bypassing any certificate warnings, and logged into OpnSense. We changed hostname and domain name within the system wizard, and configured the WAN interface. We finished this lab off by pinging champlain college's website using the firewall and the Win10 workstation._  
End of Lab1


# Research Topics
* [[OpnSense]]  
* [[VSphere]]  
* [[DHCP]]
* [[TCP/IPv4]]

## Steps to complete for assessment
* [[WALKTHROUGH1]]