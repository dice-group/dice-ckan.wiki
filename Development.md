# Docker

## Bash

`docker exec -it ckan bash`  
`docker exec -u 0 -it ckan bash # as root`

## Remove containers and volumes

`docker-compose down -v`  
https://docs.docker.com/compose/reference/down/

`docker stop ckan db solr redis datapusher ; docker rm ckan db solr redis datapusher ; docker volume rm docker_ckan_config docker_ckan_home docker_ckan_storage docker_pg_data`

The created CKAN datasets were not removed. Try:

* `docker volume prune`
* `docker-compose down -v --rmi all --remove-orphans` ([src](https://vsupalov.com/cleaning-up-after-docker/))


# File locations

* ckan container: `/usr/lib/ckan/venv/src/ckan`
* ckan container: `/usr/lib/ckan/venv/src/ckan/ckan/public/base`