# Docker

## Execute bash

* `docker exec -it ckan bash`
* `docker exec -u 0 -it ckan bash # as root`


## Remove containers and volumes

* `docker-compose down -v` (https://docs.docker.com/compose/reference/down/)


## Edit config locally

* `docker volume inspect docker_ckan_config`  
  `sudo nano /var/lib/docker/volumes/docker_ckan_config/_data/production.ini`


## File locations in ckan container

* `/usr/lib/ckan/venv/src/ckan`
* `/usr/lib/ckan/venv/src/ckan/ckan/public/base`