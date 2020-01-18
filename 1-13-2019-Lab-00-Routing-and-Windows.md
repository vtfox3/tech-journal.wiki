We started off this lab by setting up pfSense, which seemed to work much better than Opnsense, in that mine didn't break in the first 5 minutes. We then proceeded to set up WKS-01 in basically the same way we set it up last semester. Using the pfsense FW wizard we set up the domain and connected to it on wks01.  
Set up for AD01 was a little different as it's now no longer a windows machine and instead is a windows server core machine. We installed Active Directory and Forest onto this machine. On the MGMT machine, we set up ADDS and DNS, along with 2 new domain users, one being an admin and the other being a normal user. We also created a reverse lookup zone for the 10.0.5 network and an A record along with a PTR record for fw01-james, ad01, and mgmt01.  

Terms and topics:  
1. [[What is server core?]]
2. [[Containerization]]
3. [[DNS resource record]]