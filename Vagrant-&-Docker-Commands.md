###Purpose
This page contains useful commands for working with Vagrant and Docker

#####Build Vagrant machine
	vagrant up
	
#####Connect to vagrant machine
	vagrant ssh

#####Vagrant dir:
	cd /vagrant/

#####Check which containers are running:
	sudo docker ps

#####Build all containers
	sudo docker-compose build

#####Build specific container
	sudo docker-compose build web

#####Launch all containers
	sudo docker-compose up -d

#####Build and launch
	sudo docker-compose build && sudo docker-compose up -d
	
#####Docker compose help
	sudo docker-compose --help

#####Access log
	sudo docker-compose logs web

#####Execute a command on a container
	sudo docker exec web echo 'hellO'

#####Connect to the shell of a container
	sudo docker exec -it web /bin/bash

#####Shutdown docker compose
	sudo docker-compose stop