
## Setting up Static IP address on Linux
_First, view your current IP info using ifconfig  
To edit interface specific settings, use command ls to travel to /etc/sysconfig/network-scripts  
Edit these settings using nano or vim under the file name ens192 (vim ens192)  
To add a static IP, follow [[these steps]]  
Using cat ifcfg-ens192 brings up network stats to make sure what you did was entered correctly  
Don't forget to restart the network!! (systemctl restart network)_






## Things to remember
* [[powershell]]