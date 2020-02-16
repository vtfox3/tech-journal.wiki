## Project overview

_I went with drupal, which is an open-source content management framework written in PHP, for my docker project._  

## Getting Started

To start off, use the _docker run_ command to get the newest image for drupal: _docker run --name some-drupal -p 8080:80 -d drupal_

1. From the home directory (~), create a directory titled "drupal" _mkdir drupal_  
2. Inside your new directory, create a .yml file for the docker-compose config: _touch drupal.yml_
3. Inside the new drupal.yml container, copy the following code.
```
$ docker run -d --name some-mysql --network some-network \
    -e MYSQL_DATABASE=drupal \
    -e MYSQL_USER=user \
    -e MYSQL_PASSWORD=password \
    -e MYSQL_ROOT_PASSWORD=password \
mysql:5.7
```


Connect to drupal on a machine on the same domain http://docker01-james:8080  
From here, enter the same user and password from the config above, then click "install site".  
