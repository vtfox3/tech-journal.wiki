Start by setting up root named users on the two ansible machines and the controller machine with proper IP addresses, DNS records on the mgmt machine. Reminder: ansible machines are centos 7 and the controller is ubuntu. Use _nmtui_ on centos7 machines, and _cd etc/netplan_ and _vi 50-cloud-init.yml_  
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