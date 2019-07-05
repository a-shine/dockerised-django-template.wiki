# Docker
List all containers:

`docker ps -aq`

Stop running containers:

`docker stop $(docker ps -aq)`

Remove containers:

`docker rm $(docker ps -aq)`

Remove images:

`docker rmi $(docker images -q)`
# Docker-Compose
To build an __image__:

`docker-compose -f [PARAMETERS.yml] build`

To start all __containers__ listed in __services__:

`docker-compose -f [PARAMETERS.yml] up`

To start specific __container__ listed in __services__:

`docker-compose -f [PARAMETERS.yml] up [SERVICE]` - will only show the command line output of this service BUT will load all of the `depend_on` services in the background

To stop running __containers__:

`docker-compose -f [PARAMETERS.yml] down`

To remove linked __volumes__ (WARNING: this will delete all stored data e.g. database information):

`docker-compose -f [PARAMETERS.yml] down -v`

To run an __interactive bash__ of a __service__:

`docker-compose -f [PARAMETERS.yml] run --rm [SERVICE] bash` - type `exit` to quit the bash

To "gracefully stop" an "upped" container:

`Ctrl+c`
