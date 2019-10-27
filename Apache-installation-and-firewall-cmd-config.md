## To install httpd
* _sudo yum install httpd_
* _systemctl start httpd_ 

# Firewall configuration 
* _firewall-cmd --permanant --add-port=80/tcp_ -> for http
* _firewall-cmd --permanant --add-port=443/tcp_ -> for https
* to check firewall and make sure everything added correctly, use _firewall-cmd --list-all_