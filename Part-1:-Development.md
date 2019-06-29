### Initial installation
1. Clone the repository: `git pull https://github.com/a-shine/dockerised-django-template.git`
1. Enter into the repository: `cd dockerised-django-template`
1. The following files need to be modified before the Docker development image can be built
    1. In `/webapp/webapp/settings/base.py`
        1. Set the `CELERY_TIMEZONE` appropriately (if not the Celery-Beat scheduling may not behave as intended)
    1. In `/webapp/webapp/settings/dev.py`
        1. Assign a `SECRET_KEY`
1. Build the Docker development image: `docker-compose -f dev.yml build`
1. Initialise the database: `docker-compose -f dev.yml up db_main`, `Ctrl+c` to "gracefully stop" the container
1. Turn off the database container: `docker-compose -f dev.yml down db_main`
1. Intialise all the containers: `docker-compose -f dev.yml up`, `Ctrl+c` to "gracefully stop" the container, `docker-compose -f dev.yml down` to turn off all the container

__If the installation is successful, when all the containers are `up` and you navigate to http://127.0.0.1:8000 in your browser the default Django page should load.__

To simplify initial installation there are pre-configured parameters such as usernames and passwords in this template. This is fine on your local machine while developing __BUT SHOULD NOT BE USED IN PRODUCTION__. Take a look at the production page to configure your parameters.

__Pre-configured parameters__
* Container (Dockerfile)

|     |     |
| --- | --- |
| webapp container user | dev_user |

* MySQL (Docker-Compose dev.yml)

|     |     |
| --- | --- |
| database name          | dev_db      |
| database user          | dev_db_user |
| database password      | devpasswd   |
| database root password | rootpasswd  |

### Once installed (or you executed `down -v` - which removes volumes)
1. Enter into the repository: `cd dockerised-django-template`
* Intialise all the containers: `docker-compose -f dev.yml up`, `Ctrl+c` to "gracefully stop" the container, `docker-compose -f dev.yml down` to turn off all the container
* Initialise a specefic container (and all the containers it depends on): `docker-compose -f dev.yml up [service]`
* Initialise an interactive shell (where you can interact with the Django manage.py e.g. `python manage.py createsuperuser`...): `docker-compose -f dev.yml run --rm [SERVICE] bash`