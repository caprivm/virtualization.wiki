The orchestrator is a cloud service that provides a simple and consistent way to configure and monitor the network. The orchestrator (_orc8r_) can be hosted on a public/provate cloud or in a single machine using [Docker](https://www.docker.com/). With the _orc8r_ it's possible acquired metrics through the AGW for see the analytics and traffic flows of the LTE users.

In any case, the basic hardware requirements for the orc8r depoly in a single virtual machine are:
* OS Used: Ubuntu 20.04 LTS.
* 2 vCPU.
* 4 GB RAM.
* 50 GB SSD or HDD storage (minimum).

# Install prerequesites

This part is taken from the section with the same name in the page [installation using Vagrant](https://github.com/caprivm/EVERIS_MAGMA/wiki/Installation-using-Vagrant). The difference is in Docker installation. Build the _orc8r_ only needs python, essential packages and Docker at prerequisites.

## Install Python
``` bash
# Install Python 3.7.3 and Essential Packages
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install -y git-all
cd && git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
exec "$SHELL"
sudo apt-get update
# Install essential packages
sudo apt-get install --no-install-recommends make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
# Install python 3.7.3
pyenv install 3.7.3
pyenv global 3.7.3
pip3 install ansible fabric3 jsonpickle requests PyYAML
```
## Install Docker

In this section is important considerate that the OS used for deploy the _orc8r_ is **Ubuntu 18.04 LTS** or later. The reason is that the key for add repository consider this OS in the `add-apt-repository`command. Change this line according to your OS.
``` bash
# Install Docker essentials.
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common && sudo apt install net-tools
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
# sudo apt-key fingerprint 0EBFCD88 # Uncomment if you want validate the key
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
Next, install `docker-compose`.
``` bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

## Clone and Install Magma AGW
In this case, the last stable version of Magma is 1.1. For this reason, is recommended to checkout this branch.
``` bash
# Clone Magma repository.
cd && sudo apt-get update
git clone https://github.com/facebookincubator/magma.git
cd ~/magma && git checkout v1.1
# git branch # Uncomment if you want to validate that branch "v1.1" is selected.
```

## Build Orchestrator
With the repository cloned in the `home/$USER` folder, the next step is build the orchestrator. Execute the next commands.
``` bash
cd ~/magma/orc8r/cloud/docker
```
For execute the docker commands with your current user, add `docker` to `usermod`.
``` bash
sudo groupadd docker
sudo usermod -aG docker $(whoami)
sudo service docker restart
```
After run this commands, it's neccesary restart the current session for ensure the changes in groups (run `exit` and connect again to machine). Next, build the orchestrator.
``` bash
./build.py -a
# Wait 45 to 60 minutes for build. The time it takens depends mainly on your internet plan connection.
./run.sh -all
```

## Validate Orchestrator Deployment
After the `./run.sh -all` finish, you can execute the next command for validate the state of the containers.
``` bash
sudo docker ps -a
```
In CLI appears a text similar to the next screenshot.
![docker ps -a result](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/dockerpsa.PNG)