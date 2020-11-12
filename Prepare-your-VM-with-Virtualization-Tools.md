# Introduction
> Propósito de esta instalación
> This is an adaptation of an script using in the deployment of [AMCOP Tool](https://www.aarnanetworks.com/amcop).

## Hardware Requeriments

## Install the Virtualization Tools
First, you need to install the virtualization tools in your VM. Remember that the goal is to create VMs inside VMs, thus you add a new virtualization level what can cause problems at the moment of tests. You must be sure that you are at an appropriate virtualization level or layer before proceeding because, although things seem to be fine as internet connection or connectivity test, adding more virtualization layers brings instability issues in downloads or connections to remote repositories.

```bash
# Install virtualization tools
sudo apt-get update -y
sudo apt-get install git python3 -y
sudo apt-get update -y
sudo apt-get install qemu-kvm libvirt-bin bridge-utils virtinst libguestfs-tools virt-top -y
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
sudo apt-get install cpu-checker -y
```

Now, going to `setup` libvirt default network and storage pool.
```bash
sudo virsh pool-define-as --name default --type dir --target /var/lib/libvirt/images/
sudo virsh pool-autostart default
sudo virsh pool-start default
sudo virsh pool-list --all
sudo virsh net-autostart default
sudo virsh net-list --all
```

Install `python3 pip` and next install `ansible`.
```bash
sudo apt-get install jq sed curl python3-pip -y
sudo pip3 install ansible
sudo pip3 install ruamel.yaml
sudo pip3 install netaddr
```

Install and setup docker container.
```bash
