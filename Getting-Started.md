__You are going to need__
* Docker (Linux) or Docker Desktop (Windows/MacOS) : https://docs.docker.com/install/
* A Docker Hub account : https://hub.docker.com/
* Git

__For the first installation on your development machine__
1. Clone the repository : `git pull https://github.com/a-shine/dockerised-django-template.git`
1. Enter into the repository : `cd dockerised-django-template`
1. The following files need to be modified before the Docker development image can be built
    1. In `/webapp/webapp/settings/base.py`
        1. Set the `CELERY_TIMEZONE` appropriately (if not the Celery-Beat scheduling may not behave as intended)
    1. In `/webapp/webapp/settings/dev.py`
        1. Assign a `SECRET_KEY`
1. Build the Docker development image : `docker-compose -f dev.yml build`
1. Initialise the database : `docker-compose -f dev.yml up db_main`, the `Ctrl+c` to "gracefully stop" the container
1. docker-compose -f dev.yml down db_main
1. docker-compose -f dev.yml up

The pre-configured parameters
* webapp container user : dev_user
* database name : dev_db
* database user : dev_db_user
* database password : devpass
* database root pass : rootpass
