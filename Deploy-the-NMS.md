The Network Management System (NMS), at the user point of view, is a user interface that provide a easy way to manage the network and the administrative multi-tenancy organizations. Each organization owns a subset of the networks provisioned on orchestrator.

## Install Prerequesites
First, install all Python dependecies for the correct operation of the NMS. Execute the next commands without `sudo` user.
``` bash
# Use pyenv for the installation.
sudo apt-get install -y git-all
cd && git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
exec "$SHELL"
sudo apt-get update
sudo apt-get install -y --no-install-recommends make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
# Install python 3.7.3
pyenv install 3.7.3
pyenv global 3.7.3
pip3 install ansible fabric3 jsonpickle requests PyYAML
```

Next, install Docker and docker-compose. Take in account that this documentation is for an installation in a **Ubuntu 18.04 LTS** or later OS.
``` bash
# Install Docker
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common && sudo apt install net-tools
# The next lines request the keys for Ubuntu OS.
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
Install docker-compose:
``` bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```
## Building NMS
Supose that the magma repository it's already clone and branched, fo to the next folder and build the NMS.
``` bash
cd ~/magma/symphony
```
In this point, is neccesary to create a folder that contain the SSL certificates for communicate to _orc8r_.
``` bash
sudo mkdir .cache/ && cd .cache/
sudo mkdir test_certs/ && cd test_certs/
sudo cp ~/magma/.cache/test_certs/* .
```
You need to put the certificates generate by orchestrator in this folder `~/magma/symphony/.cache/test_certs/`. After this, execute the next commands for build NMS.
``` bash
cd ~/magma/symphony/app/fbcnms-projects/magmalte
docker-compose build magmalte
# Wait 30 to 45 minutes for build.
docker-compose up -d
# Wait 10 minutes for up.
./scripts/dev_setup.sh
```
## Access to NMS UI
In the machine that you use to access to UI, put in yout `/etc/hosts` file the next lines:
```
<NMS_IP> magma-test
<NMS-IP> master
```
Now, go to your web browser (Google Chrome was tested) and access to https://magma-test/. If you want to go to the Swagger orchestrator documentation,  need the `admin_operator.pfx` certificate imported in your web browser. With this, you can access to https://magma-test:9443/apidocs/v1/ (select the `admin_operator.pfx` certificate) and get the Swagger documentation.