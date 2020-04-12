| Requirement/POC  | Test | Expected Results | Actual Results | Pass/Fail |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. |  |  |  |  |
| DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. |  |     |     |     |
| MGMT2 will be an Ansible controller system that can control your entire domain (including the firewall), with the exception of Windows workstations. You should be able to run interactive commands against all these systems. |   |  |  |