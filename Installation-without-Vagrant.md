Access gateway (AGW) can be deployed on to any AMD64 architecture machine ehich can support a Debian Linux installation. The minimum system requirement for the AGW hardware (if you want to install in production) are:
1. 2+ physical ethernet interfaces.
2. AMD64 dual-core processor (2 vCPU).
3. 4 GB RAM.
4. 128 GB - 256 GB SSD or HDD storage.

**Note:** The installation process has been tested in **Debian 9.9** or **Debian 9.13**.

## OS Preparation Process
First, you must to download the `.iso` image from [Debian mirror](http://cdimage.debian.org/mirror/cdimage/archive/9.9.0/amd64/iso-cd/debian-9.9.0-amd64-netinst.iso). Next, create a bootable USB or prepare your virtual machine with the minimum system requeriments. The steps for installation are:
1. Select "install" option.
2. Network missing firmware: "No".
3. Primary network intarface: "enp1s0" or "enp3s0" as appropriate.
4. Hostname: "magma"
5. Domain name: ""
6. Root password: "magma"
7. Username: "magma"
8. Password: "magma"
9. Partition disk: "Use entire disk"
10. Select disk to partition: "sda" or any as appropriate.
11. Partitioning scheme: "All files in one partition"
12. Only tick `ssh` server and utilities (untick every other)
13. Connect the SGi interface (primary network interface) to the internet and select this port during the installation process to get an IP using DHCP.

## Install Prerequisites
Execute the next commands as `root` user (for access: `sudo -i` in Debian). 
``` bash
# Use pyenv for the installation.
sudo apt-get install -y git fakeroot
cd && git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
exec "$SHELL"
sudo apt-get update
sudo apt-get install -y --no-install-recommends make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
# Install python 3.8.4
pyenv install 3.8.4
pyenv global 3.8.4
sudo pip3 install ansible fabric3 jsonpickle requests PyYAML
```

## Deploy Magma on the Host
Once into machine, run the next scripts for deploy Magma. Consider that all scripts are running with the `root` user (`sudo -i` in Debian).

### Initial checking procedures
First, access with `root`user and install `sudo` for Debian.
``` bash
sudo -i
cd && apt install -y sudo
sudo apt update && sudo apt -y upgrade
```

Next, check if the scripts are running by `root` user, Debian is installed and `$MAGMA_USER`("magma") user is sudoers. Keep in mind that the next commands must be copy into a `.sh` file using some file editor (`nano`,`vi`, etc.). Then, execute the `.sh` file.
``` bash
# Open a blank file
cd && nano first_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
MAGMA_USER="magma"
WHOAMI=$(whoami)

echo "Checking if the script has been executed by root user"
if [ "$WHOAMI" != "root" ]; then
  echo "You're executing the script as $WHOAMI instead of root.. exiting"
  exit 1
fi

echo "Checking if Debian is installed"
if ! grep -q 'Debian' /etc/issue; then
  echo "Debian is not installed"
  exit 1
fi

echo "Making sure $MAGMA_USER user is sudoers"
if ! grep -q "$MAGMA_USER ALL=(ALL) NOPASSWD:ALL" /etc/sudoers; then
  sudo apt install -y sudo
  adduser $MAGMA_USER sudo
  echo "$MAGMA_USER ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers
fi

# Save typing CTRL+O, select Yes, and next CTRL+X for exit.
```

So, execute the `.sh` file with:
``` bash
cd && sh first_validation.sh
```

When finished, if you maintain the `root` user in CLI, the inital checking is successful. Else, some validation was fail and need a troubleshooting for fixed.

### Checking the network interfaces nomenclature
``` bash
sudo -i
cd && sudo apt update && sudo apt upgrade
sudo apt install net-tools
ip -br a # Check the name of network interfaces
```
If the interfaces has a different name from eth0 and eth1, continue with the process; else, jump to the next section.
``` bash
# If the interfaces not named eth0 and eth1
sed -i 's/GRUB_CMDLINE_LINUX=""/GRUB_CMDLINE_LINUX="net.ifnames=0 biosdevname=0"/g' /etc/default/grub
grub-mkconfig -o /boot/grub/grub.cfg

# Validate the name in /etc/network/interfaces
nano /etc/network/interfaces # Change the names (if exists) for eth0 (first enpXs0) and eth1 (second enpXs0) appropriate.
reboot # Reboot the machine for apply changes.
```
When the VM start again, ping through the eth0 interface to `www.google.com` for validate the internet connection.
``` bash
ping -c 4 -W 1 -I eth0 google.com
```
If the internet connection fail, you need to perform a troubleshooting for fix the issue.

### Checking kernel version
``` bash
# Open a blank file
cd && nano second_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
KVERS=$(uname -r)

echo "Checking if the right kernel version is installed (4.9.0-9-amd64)"
if [ "$KVERS" != "4.9.0-9-amd64" ]; then
  # Adding the snapshot to retrieve 4.9.0-9-amd64
  if ! grep -q "deb http://snapshot.debian.org/archive/debian/20190801T025637Z" /etc/apt/sources.list; then
    echo "deb http://snapshot.debian.org/archive/debian/20190801T025637Z stretch main non-free contrib" >> /etc/apt/sources.list
  fi
  sudo apt update
  # Installing prerequesites, Kvers, headers
  sudo apt install -y python-minimal aptitude linux-image-4.9.0-9-amd64 linux-headers-4.9.0-9-amd64
  # Removing dev repository snapshot from source.list
  sed -i '/20190801T025637Z/d' /etc/apt/sources.list
  # Removing incompatible Kernel version
  DEBIAN_FRONTEND=noninteractive apt remove -y linux-image-"$KVERS"
fi

# Save typing CTRL+O, select Yes, and next CTRL+X for exit.
```

So, execute the `.sh` file and reboot the VM with:
``` bash
cd && sh second_validation.sh
reboot
```

### Modify the AGW Install Config
``` bash
# Open a blank file
cd && nano third_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
AGW_INSTALL_CONFIG="/etc/systemd/system/multi-user.target.wants/agw_installation.service"
AGW_SCRIPT_PATH="/root/agw_install.sh"

wget --no-cache -O $AGW_SCRIPT_PATH https://raw.githubusercontent.com/facebookincubator/magma/master/lte/gateway/deploy/agw_install.sh

echo "[Unit]
Description=AGW Installation
After=network-online.target
Wants=network-online.target
[Service]
Type=oneshot
ExecStart=/bin/sh /root/agw_install.sh
TimeoutStartSec=3800
TimeoutSec=3600
User=root
Group=root
[Install]
WantedBy=multi-user.target" > $AGW_INSTALL_CONFIG
chmod 777 $AGW_INSTALL_CONFIG
reboot
```
Execute the `.sh` file with `sh third_validation.sh`. Wait while machine restart and continue to the next section.
**Note:** It is important to ensure that the file `/etc/systemd/system/multi-user.target.wants/agw_installation.service` has no spaces in the beginning of any line.

### Install AGW
``` bash
# Open a blank file
cd && nano fourth_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
MAGMA_USER="magma"
DEPLOY_PATH="/home/$MAGMA_USER/magma/lte/gateway/deploy"

sudo apt-get update && sudo apt-get -y upgrade
cd && git clone https://github.com/facebookincubator/magma.git /home/$MAGMA_USER/magma
cd /home/$MAGMA_USER/magma
git checkout v1.2

echo "Generating localhost hostfile for Ansible"
echo "[ovs_build]
127.0.0.1 ansible_connection=local
[ovs_deploy]
127.0.0.1 ansible_connection=local" > $DEPLOY_PATH/agw_hosts
```
**Note:** It is important to ensure that the file `$DEPLOY_PATH/agw_hosts` has no spaces in the beginning of any line.
Execute the `.sh` file with `sh fourth_validation.sh`. Next, run the ansible-playbooks:
``` bash
# Open a blank file
cd && nano fifth_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
MAGMA_USER="magma"
DEPLOY_PATH="/home/$MAGMA_USER/magma/lte/gateway/deploy"

echo "Triggering ovs_build playbook"
su - $MAGMA_USER -c "ansible-playbook -e \"MAGMA_ROOT='/home/$MAGMA_USER/magma' OUTPUT_DIR='/tmp'\" -i $DEPLOY_PATH/agw_hosts $DEPLOY_PATH/ovs_build.yml"
```
After running this with `sh fifth_validation.sh`, it's possible that you have the next message in CLI:

![ansible_playbook_error](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/ansible_playbook_error.PNG)

For fix it, you must to edit the file `/home/magma/magma/lte/gateway/deploy/agw_hosts` deleting all spaces in the beginning of all lines. The expected result is show in the next figure.

![ansible_playbook_solution](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/ansible_playbook_solution.PNG)

Then, you can execute again the `fifth_validation.sh` file. **It is recommended to run the file twice** before performing any troubleshooting. After the twice execution, CLI shows the next expected result:

![ovs_build_result](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/ovs_build_result.PNG)

Next, deploy OVS + Magma:
``` bash
# Open a blank file
cd && nano sixth_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
MAGMA_USER="magma"
DEPLOY_PATH="/home/$MAGMA_USER/magma/lte/gateway/deploy"

echo "Triggering ovs_deploy playbook"
su - $MAGMA_USER -c "ansible-playbook -e \"PACKAGE_LOCATION='/tmp'\" -i $DEPLOY_PATH/agw_hosts $DEPLOY_PATH/ovs_deploy.yml --skip-tags \"skipfirstinstall\""
```

Execute this file with `sh sixth_validation.sh`. When the `ansible-playbook` is in `ovs_deploy : Installing magma.` task, it's possible that the CLI shows the next error.

![install_magma_task_error](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/installing_magma_task1.PNG)

If yes, for solving this problem execute `apt --fix-broken install -y` in `root` user and next, execute `sudo dpkg -i --force-overwrite <filename>` which `<filename>`refers to the name of `.deb` package that the `--fix-broken install` command report as an error (execute the command for each packet with error). For instance, when run this commands, CLI shows the next broken packages:

![broken_packages_install_magma_ansible](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/broken_packages.PNG)

Then, for fixing these packages run first `sudo dpkg -i --force-overwrite /var/cache/apt/archives/oai-nettle_2.5-1_amd64.deb`, next execute again `apt --fix-broken install -y` (yes for all questions if any is made during upgrade). Then execute `sudo dpkg -i --force-overwrite /var/cache/apt/archives/oai-gnutls_3.1.23-1_amd64.deb` for the other package and run again `apt --fix-broken install -y`. Note that the commands are executed in any order that packages broken was reported. **If necessary**, before run again the `ovs_deploy`, edit the file `/home/magma/magma/lte/gateway/deploy/roles/ovs_deploy/tasks/main.yml` adding a line in the task _Installing magma_ with `force: yes` in the `apt` options as shows the next figure:

![force_yes_ansible](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/force_yes.PNG)

With this, try again to deploy OVS runnning `sh sixth_validation.sh`, wait for deploy and the expected result is in the next figure:

![ovs_deply_result](https://github.com/caprivm/EVERIS_MAGMA/blob/master/docs/images/ovs_deploy_result.PNG)

## Finish the installation process
Finally, it's important delete unnecessary files and restart all Magma services. For this, execute the next commands as `root` user:
``` bash
sudo -i
rm -rf /etc/systemd/system/multi-user.target.wants/agw_installation.service
```
Next, restart the machine:
``` bash
# Last machine restart
reboot
```
After restart the machine, execute the next commands for show the health of Magma services:
``` bash
sudo service magma@* stop
sudo service magma@magmad restart
# Wait 10 seconds
sudo service magma@* status
```

**Note:** Some errors like HTTPv2 503 in status may appear due to missing connection to the orchestrator. Some of them prints messages like `Streaming from the cloud failed!. See this [section](https://github.com/caprivm/EVERIS_MAGMA/wiki/Connect-the-AGW-with-the-Orchestrator) for connect your AGW with the orchestrator.

For all the rest, enjoy!