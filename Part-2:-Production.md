### Initial Setup
__on server first installation__

update/upgrade

`apt-get update && apt-get upgrade`

install docker

`apt-get install docker`

ufw configuration

`apt-get install ufw`

create user

`useradd [USER]`

add user to docker group

`usermod -aG docker [USER]`

disable root

pull dockerised project from github

Set production parameters

Create production ready Django settings file

lauch plateforme (in detached mode - daemonised)

`docke-compose -f prod.yml build`

`docker-compode -f prod.yml up -d`