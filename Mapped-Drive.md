Creating a group policy to a mapped drive:  
1) On the ad01 go to the 'server manager'
2) With the Active Directory role installed --> open 'Group Policy Management' under the tools tab
3) Open 'forest' --> 'Domains' --> till your domain 'amber.local'
4) Right-click and open 'create a GPO in this domain etc'
5) Give it a name 'Sales Mapped Drive'
6) Right-click on the GPO just created
7) click 'Edit'
8) Go through 'User Configuration' --> 'Preferences' --> 'Windows Settings' --> 'Drive Maps'
9) Right-click on 'Drive Maps' --> 'new' --> 'Mapped Drive'  

In the general properties
* location: input the path of the folder you want to put in the drive
* Select the Drive letter
* check off reconnect
* leave everything else the same