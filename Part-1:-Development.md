### Setup
__On first installation__
1. Clone the repository: `git clone https://github.com/a-shine/dockerised-django-template.git`
1. Enter into the repository: `cd dockerised-django-template`
1. The following files need to be modified before the Docker development image can be built
    1. In [`/webapp/webapp/settings/base.py`](https://github.com/a-shine/dockerised-django-template/blob/master/webapp/webapp/settings/base.py)
        1. Set the `CELERY_TIMEZONE` appropriately (if not the Celery-Beat scheduling may not behave as intended)
    1. In [`/webapp/webapp/settings/dev.py`](https://github.com/a-shine/dockerised-django-template/blob/master/webapp/webapp/settings/dev.py)
        1. Assign a `SECRET_KEY` (you can generate one [here](https://www.miniwebtool.com/django-secret-key-generator/))
1. Build the Docker development image: `docker-compose -f dev.yml build`
1. Initialise the database: `docker-compose -f dev.yml up db_main`, wait till you see "mysqld: ready for connections" in the output and then `Ctrl+c` to "gracefully stop" the container

__Once installed__
* Intialise all the containers: `docker-compose -f dev.yml up`, `Ctrl+c` to "gracefully stop" the containers, `docker-compose -f dev.yml down` to turn off all the containers
* Initialise a specefic container (and all the containers it depends on): `docker-compose -f dev.yml up [service]`
* Initialise an interactive shell (where you can interact with the Django manage.py): `docker-compose -f dev.yml run --rm webapp bash`, to exit the shell type: `exit`

__If the installation is successful, when all the containers are "up" and you navigate to http://127.0.0.1:8000 in your browser the default Django page should load.__

If you want to clear and reset your databases run: `docker-compose -f dev.yml down -v`. However, this means you need to re-initialise your database before "upping" everything. Repeat this stage of the first time installation:
* Initialise the database: `docker-compose -f dev.yml up db_main`, wait till you see "mysqld: ready for connections" in the output and then `Ctrl+c` to "gracefully stop" the container

### Pre-configured parameters

To simplify initial setup there are pre-configured parameters such as usernames and passwords in this template. This is fine on your local machine, while developing, __BUT SHOULD NOT BE USED IN PRODUCTION__. Take a look at the production page of the wiki to configure your production-ready parameters.

|  Container   |     |
| --- | --- |
| Webapp User | dev_user |

This pre-configuration is set in the [`/docker/dev/webapp/Dockerfile`](https://github.com/a-shine/dockerised-django-template/blob/master/docker/dev/webapp/Dockerfile) file.

|  Database |     |
| --- | --- |
| Name          | dev_db      |
| User          | dev_db_user |
| Password      | devpasswd   |
| Root Password | rootpasswd  |

These pre-configurations are set in the [`/dev.yml`](https://github.com/a-shine/dockerised-django-template/blob/master/dev.yml) file.

### Getting started with Django
1. Initialise an interactive shell (where you can interact with the Django manage.py): `docker-compose -f dev.yml run --rm webapp bash`
1. Generate default tables in the database: `python manage.py makemigrations` & `python manage.py migrate` 
1. Create an admin user: `python manage.py createsuperuser`
1. Create an app: `python manage.py startapp [APP NAME]`