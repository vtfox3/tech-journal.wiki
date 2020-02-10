* Update existing packages using _sudo apt update_
* Install prerequisite packages that let apt use packages over https using _sudo apt install apt-transport-https ca-certificates curl software-properties-common_
* Add GPG key for docker repo: _curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -_
* Add docker ropo to apt sources - _sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"_
* Update package database with docker packages from newly added repo, use _sudo apt update (again)_
* Make sure it's docker repo and not default ubuntu repo, type _apt-cache policy docker-ce_
 The output of this should be as follows:  (due to formatting, anything with a line through it is surrounded by tildes)  
  > docker-ce:  
  Installed: (none)  
  Candidate: 18.03.1~ce~3-0~ubuntu  
  Version table:  
     18.03.1~ce~3-0~ubuntu 500  
        500 https://download.docker.com/linux/ubuntu bionic/stable amd64 Packages>   
* Now you can actually install docker -- _sudo apt install docker-ce_
* Make sure docker is running successfully -- _sudo systemctl status docker_