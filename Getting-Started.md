__You are going to need__
* Docker (Linux) or Docker Desktop (Windows/MacOS) : https://docs.docker.com/install/
* A Docker Hub account : https://hub.docker.com/
* Git

__For the first installation on your development machine__
1. Clone the repository : `git pull https://github.com/a-shine/dockerised-django-template.git`
1. Enter into the repository : `cd dockerised-django-template`
1. The following files need to be modified before the Docker image can be built :
    1. In [`/docker/dev/webapp/Dockerfile`](https://github.com/a-shine/dockerised-django-template/blob/master/.gitignore)
        1. Change the `[USER]` to your preference
    1. In `/docker/prod/webapp/Dockerfile`
        1. Change the `[USER]` to your preference
    1. In `/dev.yml`
        1. Set the `MYSQL_ROOT_PASSWORD`
        1. Set the `MYSQL_DATABASE`
        1. Set the `MYSQL_USER`
        1. Set the `MYSQL_PASSWORD`
        1. Modify the `[USER]` in the `volumes` parameter within the `webapp` service
    1. In `/webapp/webapp/settings/base.py`
        1. Add the database parameters as set above in the `/dev.yml` file
        1. Set the `CELERY_TIMEZONE` appropriately
    1. In `/webapp/webapp/settings/dev.py`
        1. Assign a `SECRET_KEY`
1. Build the Docker development image : `docker-compose -f dev.yml build`
