* Begin by opening Active Directory Users and Computers, and right clicking on james.local, selecting New -- Organizational Unit.  
* Name this "SYS-255". Within the SYS-255 organizational unit, create three new OU's titled "Accounts" "Computers" and "Groups". These are all controlled by what is called [[Schema]].  
* Under Accounts, create three new users and assign them passwords.  
* From the james.local directory, under Computers, drag WKS01-JAMES Computer into the SYS-255 Computers OU.  
* Within the SYS-255 Groups OU, create a new group (titled custom-desktop) with the bubbles Global and Security filled in, allowing only two of the three users to access this. To do this, double click on the new group titled custom-desktop, and click on the members tab.  
* From here you can Add the two members to this.  
* In the windows search bar, open Group Policy Management. Under james.local, find the SYS-255 OU, right click on it and select "Create a GPO in this domain, and link it here". Title this sys255-desktop. Double click on this, under the name tab at the bottom, add custom-desktop in with Authenticated Users.  
* Now, remove Authenticated Users. Add Domain Computers in place of Authenticated Users. At the top of this tab select Delegation -> advanced -> select deny for Apply Group Policy, and allow for Read.  
* Now, right-click on sys255-desktop and select edit. Open Server Manager, under Local Server turn off IE Enhanced Security Configuration.  
* Create a new folder of the C drive on the ad01 server titled Wallpapers and save an image in it. Once this is done, right click on wallpapers folder and under sharing tab and select share. Type Everyone and allow them to read.  
* Back in Group Policy Management EDITOR, under User Configuration -> Policies -> administrative templates -> desktop -> desktop (again), find the Desktop Wallpaper policy. Double click on this. Select Enabled and insert file path of Wallpapers folder (\\AD01-JAMESFOX\Wallpapers)  
* Now on wks01f-sys255 login as bob@james.local. The Background should be visible now
* Log out of this and go back on to the ad01 machine under the Group Policy Management tab.
* Under SYS-255 -> Computers, right-click on Computers and create a new GPO called DiableLastLogin
* Right-click on this policy and click edit
* Follow this path: Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options, and find the one titled "Interactive Logon, don't display last signed-in properties", double click to open, select Define this policy setting, select Enabled
* Log into wks01 as james.fox-adm@james.local and open powershell (RUN AS ADMINISTRATOR)
* use commands _gpupdate /force_ and _gpresult /scope computer /r_
*Log out and see that there is no evidence of last login




#STEPS FOR ASSESSMENT
* [[WALKTHROUGH 5]]