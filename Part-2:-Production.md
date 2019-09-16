### Initial Server Setup
On a clean Ubuntu server installation as root.
1. Make sure everything is up to date: `apt-get update && apt-get upgrade`
1. User setup
    1. Create user: `adduser [USER]`
    1. Add USER to sudo group: `adduser [USER] sudo`
    1. Login as user: `su [USER]`
1. Deactivate remote root access via SSH
    1. `sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/g' /etc/ssh/sshd_config`
    1. `sudo systemctl restart sshd`
1. Change the default SSH port (ie. port 22) to another __unused__ one
    1. `sudo sed -i 's/#Port 22/Port [PORT NUMBER]/g' /etc/ssh/sshd_config`
    1. `sudo /etc/init.d/ssh restart`
    1. Restart SSH session with appropriate port
1. Firewall setup
    1. `sudo apt-get install ufw`
    1. `sudo ufw default allow outgoing`
    1. `sudo ufw default deny incoming`
    1. `sudo ufw allow [SSH PORT]`
    1. `sudo ufw allow 80`
    1. `sudo ufw allow 443`
    1. `sudo ufw enable`
### Docker Setup
1. Install dependencies `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
1. Ddd the GPG key for the official Docker repository to your system: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
1. Add Docker install url to package manager: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`
1. Update package manager list: `sudo apt update`
1. Install Docker: `sudo apt install docker-ce`
1. Check if Docker is running: `sudo systemctl status docker`, `Ctrl+c` to exit
1. Add USER to docker group: `sudo usermod -aG docker [USER]`
1. Reinitialize login session (for group change to take effect): `su - [USER]`
1. Check whether USER was added to group: `id -nG`
    ```bash
    output:
    [USER] sudo docker
    ```
### Docker-Compose Setup
1. Install/Update Docker-Compose: ```sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose```
1. Set permissions: `sudo chmod +x /usr/local/bin/docker-compose`
1. Verify installation: `docker-compose --version`
    ```bash
    output:
    docker-compose version [VERSION NUMBER], build [BUILD NUMBER]
    ```
### Implementing Continuous Integration
* On the production server in the home dir
    1. `cd && mkdir prod`
    1. `cd prod`
    1. `git init --bare plateforme.git`
    1. `cd plateforme.git`
    1. `cd hooks && nano post-receive`
    1. Copy the following script into the `post-receive` file replacing [USER] by the production server user : 
        ```bash
        #!/bin/sh
        git --work-tree=/home/[USER]/prod --git-dir=/home/[USER]/prod/plateforme.git checkout -f
        ```
    1. Make the `post-receive` file executable : `chmod +x post-receive`
* On the dev computer
    1. On first installation 
        1. `git remote add production ssh://[USER]@[SERVER IP]:[SSH PORT]/home/[USER]/prod/plateforme.git`
        1. `git push production master`
    1. Every time you want to post an update
        1. `git push production master`

### Dockerised Django Setup
1. The following files need to be modified before the Docker image can be put into production, these changes can be made from the dev computer and pushed to the Github origin/production remotes.
    1. In [`/docker/prod/webapp/Dockerfile`](https://github.com/a-shine/dockerised-django-template/blob/master/docker/prod/webapp/Dockerfile)
        1. Change the `[USER]` to your preference
    1. In [`/prod.yml`](https://github.com/a-shine/dockerised-django-template/blob/master/prod.yml)
        1. Set the `MYSQL_ROOT_PASSWORD`
        1. Set the `MYSQL_DATABASE`
        1. Set the `MYSQL_USER`
        1. Set the `MYSQL_PASSWORD`
        1. Modify the `[USER]` in the `volumes` parameter within the `webapp` service
    1. In [`/webapp/webapp/settings/base.py`](https://github.com/a-shine/dockerised-django-template/blob/master/webapp/webapp/settings/base.py)
        1. Set the `CELERY_TIMEZONE` appropriately
1. Create production ready Django settings file, this has to be done directly on the server as the production settings should not be uploaded to Github (it is in the .gitignore)
    1. Create a prod.py fine in [`/webapp/webapp/settings/`](https://github.com/a-shine/dockerised-django-template/tree/master/webapp/webapp/settings)
    1. Use this as a template for the prod.py file
        ```python
        from webapp.settings.base import *

        # SECURITY WARNING: keep the secret key used in production secret!
        SECRET_KEY = '[SECRET KEY]'

        # SECURITY WARNING: don't run with debug turned on in production!
        DEBUG = False

        ALLOWED_HOSTS = [
        	'[SERVER IP//SERVER DOMAIN]'
        ]

        DATABASES = {
            'default': {
                'ENGINE': 'django.db.backends.mysql',
                'NAME': '[DATABASE NAME]',
                'USER': '[DATABASE USERNAME]',
                'PASSWORD': '[DATABASE PASSWORD]',
                'HOST': 'db_main',
                'PORT': '3306',
                'OPTIONS': {'charset': 'utf8mb4'},
            },
        }

        STATIC_URL='/static/'
        STATIC_ROOT=os.path.join(BASE_DIR, 'static/')
        ```
    1. Set the `SECRET_KEY`
    1. Fill in the `ALLOWED_HOSTS`
    1. Fill in the database name, username and password according to what you set in the /prod.yml file
1. Test the platform (in detached mode - daemonised)
    1. `cd && cd github/[PLATFORM NAME]`
    1. `docker-compose -f prod.yml build`
    1. `docker-compose -f prod.yml up db_main`, wait till output: `mysqld: ready for connection`, `Ctrl+c` to "gracefully stop"
    1. Generate a static file with the correct permissions before launching platform
        1. `docker-compose -f prod.yml run --rm webapp bash`
        1. In the bash: `python manage.py collectstatic`
        1. Type `exit` to leave the bash
    1. `docker-compose -f prod.yml up`, `Ctrl+c` to "gracefully stop", `docker-compose -f prod.yml down` to take the platform "down"
    1. BEWARE, when `Debug = False` the default Django "Hello World" page is not loaded. Hence, it is normal to have a page not found error
1. To launch the platform with continuous integration
    1. Add the following lines to the bottom of the production post-receive file: `nano prod/[PLATFORM NAME]/hooks/post-receive`
        ```bash
        docker-compose -f /home/[USER]/github/[PLATFORM NAME]/prod.yml down
        docker-compose -f /home/[USER]/github/[PLATFORM NAME]/prod.yml build
        docker-compose -f /home/[USER]/github/[PLATFORM NAME]/prod.yml up -d
        ```