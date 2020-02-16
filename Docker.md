# Ubuntu + Docker tips and tricks
1. _[[Adding users and changing privileges]]_ differs from CentOS in that the CentOS syntax is _technically_ correct, but it doesn't save the user information properly, so in order to save user credentials correctly a few changes need to be made.  

2. Changing _[[hostname]]_ is fairly easy, however nmtui isn't compatable on these ubuntu machines, so it's done a little differently.  

3. Changing IP settings, again, isn't as easy as using nmtui, but can be done with a few simple [[steps]]

4. Make sure to add A and PTR records to DNS on server manager

5. [[Install Docker]] on docker01  

6. Now that docker is installed, make sure to run _newgrp docker_ before running the _hello-world_ installation  

7. Run _sudo apt install docker-compose -y_ to be able to run _docker-compose version_

8. To install the latest version of archlinux use _docker run --rm /bin/echo "HELLO SYS265"_, and to see the current kernel of linux type _echo "current kernel is:$(uname -a)"_ and _docker run -it archlinux /bin/uname -a_

9. Make sure to install firewall with _sudo apt install firewalld_ and start it. Add port 32768/tcp permanently and allow port 5000 to listen on mgmt01 machine. Now restart firewall and try connecting on mgmt01 http://docker01-james:32768/

10. Run _docker run -d -P training/webapp python app.py_ -d means run the container in the background, and -P flag means publish network ports that the container exposes.

11. Installing wordpress, run through these steps https://docs.docker.com/compose/wordpress/ and make sure to restart docker after creating the docker-compose.yml file.