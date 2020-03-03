**Pre-Flight Setup**  
  
Make sure all machines are on the proper Network Adapter.  
Start by setting up root named users on the two ansible machines and the controller machine with proper IP addresses, DNS records on the mgmt machine. Reminder: ansible machines are centos 7 and the controller is ubuntu. Use _nmtui_ on centos7 machines, the IP for ansible01 should be 10.0.5.91 and ansible02 should be 10.0.5.92. To change the networking info on controller use _cd etc/netplan_ and _vi 50-cloud-init.yml_  
Enter the following text into the yml file.
```
network:  
   ethernets:
      ens160:
         dhcp4: no
         dhcp6: no
         addresses: [10.0.5.90/24]
         gateway4: 10.0.5.2
         nameservers:
            search: [james.local]
            addresses: [10.0.5.5]
```
Make a sudo user named deployer on all three machines.  
Centos 7: _useradd deployer_, _passwd deployer_, usermod -a -G wheel deployer_  
Ubuntu: _adduser deployer_ and add password as prompted, usermod -a -G sudo deployer_    
**Install ansible:**  
  
```
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install sshpass ansible -y
sudo apt-get install python-pip python-setuptools -y
sudo pip install wheel pywinrm pywinrm[kerberos]
```
on both ansible machines, as root, got to /etc and vi into sudoers. At the bottom, enter a new line with the text:
```
deployer ALL=(ALL) NOPASSWD:ALL
```
Now create a new ssh keypair on controller using _ssh-keygen_  
Copy the key onto ansible02: _ssh-copy-id deployer@ansible02-james_
from controller, _ssh deployer02@ansible01-james_ and do the same for ansible02  
  
  
**TROUBLESHOOTING**  
If for some reason you get "permission denied" when trying to either ssh-copy-id or ssh into either of these machines check /home/deployer/.ssh

Install ansible-galaxy:  
_ansible-galaxy install semuadmin.webmin -p roles/_  
Make a new playbook titled [[webmin.yml]]  
Execute the playbook: _ansible-playbook -i inventory.txt roles/webmin.yml_  
Access this on the web client via _https://ansible02-james.james.local:10000_ and log in as root  
  
  
Using cockpit on ansible:  
Install cockpit using _ansible-galaxy install oasis_roles.cockpit_ and _ansible-galaxy install oasis_roles.firewalld_  
  
_vi inventory.txt_ -- add the following code  

```
[cockpit]
ansible01-james
[webmin]
ansible02-james
```
  
Make a playbook under /ansible/roles/  
_vi cockpit.yml_
```
- hosts: cockpit
  become: true
  roles:
          - oasis_roles.cockpit
          - oasis_roles.firewalld

  vars:
          firewalld_zone: public
          firewalld_ports_open:
                  - proto: tcp
                    port: 9090
```
Now execute your playbook using _ansible-playbook -i inventory.txt roles/cockpit.yml_  
And access the web client via chrome on the mgmt machine _https://ansible01-james:9090_ and log in as root  

Using Ansible on Windows - Setup:  
open powershell as admin   
wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scrips/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1  
ls .\ansible.ps1  
Unblock-File .\ansible.ps1  
.\ansible.ps1 -Verbose
  
Add the following to the inventory.txt file on controller machine:
```
[windows]
mgmt01-james
[windows:vars]
ansible_user=james.fox-adm@james.local
ansible_connection=winrm
ansible_winrm_server_cert_validation=ignore
ansible_winrm_transport=ntlm
ansible_winrm_port=5986
```

Software deployment using win_chocolatey
using vi, create a new playbook using under /roles/ called _windows_software.yml_
Insert the following code into this new playbook:
```
---
  - name: Install Windows Applications
    hosts: windows
    tasks:
        - name: Install Firefox and 7zip
          win_chocolatey:
              name:
              - firefox
              - 7zip
              state: present
```
Install this playbook on the windows machine from controller: _ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass_  
Once this is complete, change the STATE in that file from "present" to "absent" and rerun the playbook  

Now we're going to add notepad++ to the playbook directly under -7zip, _- notepadplusplus_ and change state back to present.

Final step is to check if these packages installed on the mgmt machine, so with powershell enter  
_C:\ProgramData\chocolatey\bin\choco.exe list --local-only_ -- should output firefox, notepad++ and chocolatey