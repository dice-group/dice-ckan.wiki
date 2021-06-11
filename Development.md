# Docker

## Execute bash

* `docker exec -it ckan bash`
* `docker exec -u 0 -it ckan bash # as root`


## Remove containers and volumes

* `docker-compose down -v` (https://docs.docker.com/compose/reference/down/)
* `docker ps -a`  
  `docker volume ls`  
  `docker images`  
  `docker rm ckan redis solr db datapusher`  
  `docker volume rm docker_ckan_config docker_ckan_home docker_ckan_storage docker_pg_data`  
  `docker image rm docker_ckan:latest docker_db postgis/postgis docker_solr redis`  
  `docker image prune`

## Edit config locally

* `docker volume inspect docker_ckan_config`  
  `sudo nano /var/lib/docker/volumes/docker_ckan_config/_data/production.ini`


## File locations in ckan container

* `/usr/lib/ckan/venv/src/ckan`
* `/usr/lib/ckan/venv/src/ckan/ckan/public/base`