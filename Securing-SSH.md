Log into root using sudo -i  
vi /etc/ssh/sshd_config  
edit line #permitRootLogin yes ||| change this to no  
systemctl restart sshd  