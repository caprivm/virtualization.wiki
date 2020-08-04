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

## Deploy Magma on the Host
Once into machine, run the next scripts for deploy Magma. Consider that all scripts are running with the `root` user (`sudo -i` in Debian).

### Initial checking procedures
First, access with `root`user and install `sudo`for Debian.
``` bash
sudo -i
cd && apt install -y sudo
sudo apt update && sudo apt upgrade
```

Next, check if the scripts are running by root user, Debian is installed and `$MAGMA_USER`("magma") user is sudoers. Keep in mind that the next commands must be copy into a `.sh` file using some file editor (`nano`,`vi`, etc.). Then, execute the `.sh` file.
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
  apt install -y sudo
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
If the internet connection fail, you need to do a troubleshooting for fix the issue.

### Checking kernel version
``` bash
# Open a blank file
cd && nano second_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
KVERS=$(uname -r)

echo "Checking if the righ kernel version is installed (4.9.0-9-amd64)"
if [ "$KVERS" != "4.9.0-9-amd64" ]; then
  # Adding the snapshot to retrieve 4.9.0-9-amd64
  if ! grep -q "deb http://snapshot.debian.org/archive/debian/20190801T025637Z" /etc/apt/sources.list; then
    echo "deb http://snapshot.debian.org/archive/debian/20190801T025637Z stretch main non-free contrib" >> /etc/apt/sources.list
  fi
  apt update
  # Installing prerequesites, Kvers, headers
  apt install -y python-minimal aptitude linux-image-4.9.0-9-amd64 linux-headers-4.9.0-9-amd64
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
User=root
Group=root
[Install]
WantedBy=multi-user.target" > $AGW_INSTALL_CONFIG
chmod 644 $AGW_INSTALL_CONFIG
reboot
```
Execute the `.sh` file with `sh third_validation.sh`. Wait while machine restart and continue to the next section.

### Install AGW
``` bash
# Open a blank file
cd && nano fourth_validation.sh

# Copy the next text into file

#!/bin/bash
# Setting up env variable, user and project path
MAGMA_USER="magma"
DEPLOY_PATH="/home/$MAGMA_USER/magma/lte/gateway/deploy"

sudo apt-get update && sudo apt-get upgrade
cd && git clone https://github.com/facebookincubator/magma.git /home/$MAGMA_USER/magma
cd /home/$MAGMA_USER/magma
git checkout v1.1

echo "Generating localhost hostfile for Ansible"
echo "[ovs_build]
127.0.0.1 ansible_connection=local
[ovs_deploy]
127.0.0.1 ansible_connection=local" > $DEPLOY_PATH/agw_hosts
```
Execute the `.sh` file with `sh fourth_validation.sh`. Next, run the ansible-playbooks:
``` bash
# Build OVS for Magma
echo "Triggering ovs_build playbook"
su - $MAGMA_USER -c "ansible-playbook -e \"MAGMA_ROOT='/home/$MAGMA_USER/magma' OUTPUT_DIR='/tmp'\" -i $DEPLOY_PATH/agw_hosts $DEPLOY_PATH/ovs_build.yml"
```
After running this command, securely you have the next message in CLI:

TODO: IMAGE

For solve this problem execute `sudo apt-get update` and next, execute `sudo dpkg -i --force-overwrite <filename>` which `<filename>`refers to the name of `.deb` package that the `update` command report as an error (execute the command for each packet with error). With this, try again to build OVS, wait for build and the expected result is in the next figure:

TODO: IMAGE for expected result.

Next, deploy OVS + Magma:
``` bash
