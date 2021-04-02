# Docker

## Bash

`docker exec -it ckan bash`  
`docker exec -u 0 -it ckan bash # as root`


## Remove containers and volumes

`docker-compose down -v`

https://docs.docker.com/compose/reference/down/


# File locations

* ckan container: `/usr/lib/ckan/venv/src/ckan`
* ckan container: `/usr/lib/ckan/venv/src/ckan/ckan/public/base`