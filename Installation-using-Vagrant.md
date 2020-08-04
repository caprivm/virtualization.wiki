This page show how to install the AGW using Vagrant and Virtualbox. Summary, the AGW is deployed in a single VM into the host. Consider that the network interfaces configuration is designed for communicate internally the host with the orchestrator and S1ap testing virtual machines.

# Prerequisites

These are prerequesites to setting up a quick start AGW deployment. This installation was testing in the next OS:
* **Debian 9** (recommended).
* Ubuntu 16.04, 18.04 and 20.04 LTS.
* CentOS 7 and 8.

In any case, the basic system requirements for the AGW production hardware are:
* AMD64 dual-core processor around 2GHz clock speed or faster.
* 2 vCPU.
* 4 GB RAM.
* 15 GB - 20 GB SSD or HDD storage (minimum).

## Install Python
``` bash
# ====================
# Install Python 3.7.3
# ====================
# Use pyenv for the installation.
sudo apt-get install -y git-all
cd && git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
exec "$SHELL"
sudo apt-get update
sudo apt-get install --no-install-recommends make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
# Install python 3.7.3
pyenv install 3.7.3
pyenv global 3.7.3
pip3 install ansible fabric3 jsonpickle requests PyYAML
```

## Install Vagrant
``` bash
# ================
# Install Vagrant
# ================
cd && wget https://releases.hashicorp.com/vagrant/2.2.9/vagrant_2.2.9_x86_64.deb
sudo dpkg -i vagrant_2.2.9_x86_64.deb
vagrant --version # Validate
vagrant plugin install vagrant-vbguest
```

## Install Virtualbox
``` bash
# ==================
# Install Virtualbox
# ==================
# Add repository.
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
```

In the next line conisder the OS that you use for the installation and change the key. In this case, Debian is used.
``` bash
# Install virtualbox 6.1.
echo "deb [arch=amd64] http://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" | sudo tee -a /etc/apt/sources.list.d/virtualbox.list
sudo apt-get update
sudo apt-get install virtualbox-6.1
```

## Clone and install Magma AGW
In this case, the last stable version of Magma is 1.1. For this reason, is recommended to checkout this branch.
``` bash
# ============
# Clone Magma
# ============
# Clone repository.
cd && sudo apt-get update
git clone https://github.com/facebookincubator/magma.git
cd ~/magma && git checkout v1.1
```

Next, the AGW must to be provisioned. Execute the next commands as `sudo` user.
``` bash
# Provisioning the AGW.
sudo -i
cd /home/$USER/magma/lte/gateway # Go to the user folder where cloned Magma.
vagrant up magma
# Wait between 5 to 10 minutes for provision the AGW.
vagrant ssh magma
```

In this part, you must be in the AGW VM installed using Vagrant and Virtualbox. For finish the installation process, in magma-dev machine execute the next commands:
``` bash
# Compile AGW.
vagrant@magma-dev$ cd ~/magma/lte/gateway
vagrant@magma-dev$ make run
# Wait between 1 to 2 hours for compile all AGW.
```

Last, get the Hardware-UUID and Challenge-Key for register AGW in Orchestrator.
``` bash
# Get keys for register AGW.
cd && magtivate
show_gateway_info.py
```