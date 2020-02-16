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
4. make a  file titled docker-compose.yml
copy the following code into the file:
```
# Drupal with PostgreSQL
#
# Access via "http://localhost:8080"
#   (or "http://$(docker-machine ip):8080" if using docker-machine)
#
# During initial Drupal setup,
# Database type: PostgreSQL
# Database name: postgres
# Database username: postgres
# Database password: example
# ADVANCED OPTIONS; Database host: postgres

version: '3.1'

services:

  drupal:
    image: drupal:8-apache
    ports:
      - 8080:80
    volumes:
      - /var/www/html/modules
      - /var/www/html/profiles
      - /var/www/html/themes
      # this takes advantage of the feature in Docker that a new anonymous
      # volume (which is what we're creating here) will be initialized with the
      # existing content of the image at the same location
      - /var/www/html/sites
    restart: always

  postgres:
    image: postgres:10
    environment:
      POSTGRES_PASSWORD: example
    restart: always
```
Run using _docker-compose up -d --force-recreate_ and restart docker using _systemctl restart docker_

Connect to drupal on a machine on the same domain http://docker01-james:8080  
From here, enter the same user and password from the config above, then click "install site".  
