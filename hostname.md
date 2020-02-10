* Use _hostnamectl_ to view hostname related settings, and the stock hostname. 
* _sudo hostnamectl set-hostname [desired hostname]_ to change your machine's hostname  
* Open /etc/hosts and change the old hostname to the new one  
* Check to make sure cloud.cfg is installed, it should be by default. To check this use _ls -l /etc/cloud/cloud.cfg_  
  1. If the output of this operation is "ls: cannot access 'etc/cloud/could.cfg': no such file or directory" then no further action is required
  2. If the output of this operation is "-rw-r--r-- 1 root root 3169 [date] /etc/cloud/cloud.cfg" then you'll need to change the could.cfg file. Use _sudo nano /etc/cloud/cloud.cfg_, and find "preserve_hostname" and change value from false to true
  3.  To verify the change has been made, use _hostnamectl_ again. 