On Docker01, from the home directory, clone git repository by inputting the command _git clone https://github.com/user/tech-journal-name_  
  
This will prompt you for the username and password for this account. 
Create the directory structure /home/james/tech-journal/sys265/docker01 and add it to the github repository.  
  
Before we go on, make sure you configure the username and email properly, using _git config user.email useremail@emailplace.com_ and _git config user.name username_.  
  
Use the _git add ._ command, check the git status using _git status_. If there are changes ready to be committed, use _git commit -m "change notes go here"_ and _git push_.
  
We also used Git on windows, which you can download here https://git-scm.com/downloads . Whenever any major changes are made make sure to commit and push said changes to the repo. When transferring to the windows machine make sure to clone the repo from github.com ^ and _git pull_ when necessary.  
  
RSA keypair: on web01 machine, create a public key pair using _ssh-keygen -t rsa -C "sys265"_ then commit and push to repo. 
On docker01 machine, pull newest repository version which will contain the keypair.  
  
Now traverse to /tech-journal/sys265/linux/centos7/ and create a new text document titled "secure-ssh.sh" using  vi. 
This is what the code should look like. [[https://github.com/vtfox3/tech-journal/blob/master/sys265/linux/centos7/secure-ssh.sh]] Make sure you have rwx permissions on this file, check using _ls -l secure-ssh.sh_ If permissions are screwed, use _chmod +rwx secure-ssh.sh_
  
Make a new user using the secure-ssh script: _./secure-ssh.sh newuser1_ which will show up in the home directory.  
  
PuTTy into web01 and ssh into docker01's new user _ssh newuser1@docker01-james_. If done correctly, this will not require a password to do. 
