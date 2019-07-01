### Setup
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
    1. `sudo sed -i 's/Port 22/Port [PORT NUMBER]/g' /etc/ssh/sshd_config`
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
1. Docker setup 
    1. Install Docker: `sudo apt-get install docker`
    1. Add USER to docker group: `usermod -aG docker [USER]`
1. Clone Dockerised Django repository from github

Set production parameters

Create production ready Django settings file

lauch plateforme (in detached mode - daemonised)

`docke-compose -f prod.yml build`

`docker-compode -f prod.yml up -d`