Follow this: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7  

Then this: https://www.digitalocean.com/community/tutorials/how-to-install-mediawiki-on-centos-7


## installing sql 
1) dhclient to get ip
2)install apache + firewall settings (sudo firewall-cmd --permanent --add-port=80/tcp  
sudo firewall-cmd --permanent --add-port=443/tcp  
sudo firewall-cmd --reload)
3) install wget
4) install mysql (wget https://dev.mysql.com/get/mysql80-community-release-el8-1.noarch.rpm)
5) verify md5 hash (md5sum mysql80-community-release-el8-1.noarch.rpm) this hash should match that of the one on the site
6) now install the rpm server using _yum install mysql-server_ (if there are issues initially installing add --skip-broken

# starting sql
1) systemctl start mysqld
2) sudo systemctl status mysqld
3) 


useradd james  
passwd james -- edit passwd  
edit user privileges usermod -aG wheel james  
nmtui to connect to domain