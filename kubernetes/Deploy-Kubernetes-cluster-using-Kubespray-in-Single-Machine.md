**caprivm** (jcaviedesv@unal.edu.co)

**_Updated:_** _January 25, 2023_

# Description
This page explains how to deploy a Kubernetes Cluster on a single server using [Kubespray](https://kubespray.io/#/). It is important to note that the same server will serve as control-plane, master and worker (this is the reason why is a single server deployment). The server used for the deployment has the following sizing:

| Feature                   | Value                        |
|---------------------------|------------------------------|
| OS Used                   | Ubuntu 22.04 LTS             |
| vCPU                      | 8                            |
| RAM (GB)                  | 16                           |
| Disk (GB)                 | 140                          |
| Home user                 | ubuntu                       |
| Number of NICs            | 2 (ens160, ens192)           |
| Kubespray Version         | v2.19.1                      |

The contents of the page are:
- [Description](#description)
- [Prerequisites](#prerequisites)
  - [Environment Variables](#environment-variables)
- [Deploy the Kubernetes Cluster on Single Server](#deploy-the-kubernetes-cluster-on-single-server)
  - [Config the server](#config-the-server)
  - [Deploy the cluster](#deploy-the-cluster)
  - [Verify the deployment](#verify-the-deployment)
- [Troubleshooting](#troubleshooting)
  - [Missing sudo password](#missing-sudo-password)

# Prerequisites
Before executing the step-by-step of this guide, it is important that in the server that you have to install the cluster, you have the cluster management tools installed.
- [Intall `kubectl`](Install-Kubernetes-Control-Client)
- [Install `helm`](Install-Helm-Client)

## Environment Variables
The list of environment variables used for this implementation are summarized in the following table.

| **Variable**            | **Value**           |
|-------------------------|---------------------|
| `NODE_USER`             | `ubuntu`            |
| `NODE_HOSTNAME_PREFIX`  | `kubernetes`        |
| `NODE_IP`               | `10.1.3.152`        |
| `KUBESPRAY_TAG`         | `v2.19.1`           |
| `CLUSTER_NAME`          | `myk8s-cluster`     |

> **NOTE:** Replace or configure each of the variables according to your environment.

# Deploy the Kubernetes Cluster on Single Server
This section shows how to deploy a Kubernetes cluster using open source tools such as [Kubespray](https://kubespray.io/#/).

## Config the server
On each of the nodes arranged for the Kubernetes deployment:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install vim
sudo visudo
```
Add the next line:
```diff
# User privilege specification
root    ALL=(ALL:ALL) ALL
+ $NODE_USER  ALL=(ALL) NOPASSWD:ALL

# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL
```
> **NOTE:** All of the next steps are performed using the `root` user. Please execute `sudo su` on the server, for accessing as `root`.

Create a key to auto-access the server without using a username or password:
```bash
ssh-keygen
# Generating public/private rsa key pair.
# Enter file in which to save the key (/root/.ssh/id_rsa):
# Enter passphrase (empty for no passphrase):
# Enter same passphrase again:
# Your identification has been saved in /root/.ssh/id_rsa.
# Your public key has been saved in /root/.ssh/id_rsa.pub.
# The key fingerprint is:
# SHA256:t0qr5YF1pg9GqE2MvwVkjzamiNYUIvLUsc/KX47znis root@kubernetes
# The key's randomart image is:
# +---[RSA 2048]----+
# |    .            |
# |   . o           |
# |o...o o          |
# |oo. .B +         |
# |  ... % S +      |
# | .oo X * = .     |
# |....= + X .      |
# |.    .E@ B       |
# |      =*X..      |
# +----[SHA256]-----+
ssh-copy-id -i ~/.ssh/id_rsa $NODE_USER@$NODE_IP
# /usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/root/.ssh/id_rsa.pub"
# /usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
# /usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
# ubuntu@10.1.3.152's password:
# Number of key(s) added: 1
# 
# Now try logging into the machine, with:   "ssh 'ubuntu@10.1.3.152'"
# and check to make sure that only the key(s) you wanted were added.
```
> NOTE: If you are on your `localhost` and the command `ssh-copy-id -i ~/.ssh/id_rsa $NODE_USER@$localhost` results in a `$NODE_USER@localhost: Permission denied (publickey)` to get around this error run: `cat ~/.ssh/id_rsa.pub >> /home/$NODE_USER/.ssh/authorized_keys` and continue with the validation.

Confirm target doesn't need password to access to the `ubuntu` session in server:
```bash
ssh $NODE_USER@$NODE_IP
```
Install the Python prerequisites on this machine:
```bash
sudo apt install python3-pip
sudo pip3 install --upgrade pip
```
Clone and configure the Kubespray repository:
```bash
# Clone Kubespray repository
cd && git clone https://github.com/kubernetes-sigs/kubespray.git ~/kubespray
cd ~/kubespray && git checkout tags/$KUBESPRAY_TAG -b $KUBESPRAY_TAG
# Install dependencies from requirements.txt
pip3 install -r requirements.txt
# Copy inventory/sample as inventory/$CLUSTER_NAME
cp -rfp inventory/sample inventory/$CLUSTER_NAME
# declare IPs of the ubuntu nodes
declare -a IPS=($NODE_IP)
# Update the ansible inventory with the variables related to the nodes
HOST_PREFIX=$NODE_HOSTNAME_PREFIX CONFIG_FILE=inventory/$CLUSTER_NAME/hosts.yml python3 contrib/inventory_builder/inventory.py ${IPS[@]}
```
Now, to deploy a full cluster, some additional variables may be needed. The configuration file is usually delivered as an external variable to the `ansible-playbook` used for cluster deployment. Create a `deploy_ansible_vars.yaml` file:
```bash
sudo vim ~/kubespray/inventory/$CLUSTER_NAME/deploy_ansible_vars.yaml
```
Add the next lines:
```yaml
# Ansible variables
ansible_user: $NODE_USER
bootstrap_os: $NODE_USER

# App variables
helm_enabled: true
kubevirt_enabled: false
local_volume_provisioner_enabled: true

# Networking configuration
kube_network_plugin: calico
kube_network_plugin_multus: true
multus_version: stable
kube_pods_subnet: 10.233.64.0/18
kube_apiserver_port: 6443
kube_network_node_prefix: 24
kube_service_addresses: 10.233.0.0/18
kube_proxy_mode: ipvs
kube_apiserver_node_port_range: 30000-36767

# Kubernetes configuration
kubeadm_control_plane: true
etcd_kubeadm_enabled: true
kube_config_dir: /etc/kubernetes
kube_version: v1.23.7
dashboard_enabled: true

# cGroup configuration
docker_cgroup_driver: systemd
kubelet_cgroup_driver: systemd

# DNS configuration
dns_mode: coredns
resolvconf_mode: host_resolvconf
dns_domain: cluster.local
enable_nodelocaldns: true
nameservers:
  - 8.8.8.8
  - 8.8.4.4
upstream_dns_servers:
  - 8.8.8.8
  - 8.8.4.4

# Swap configuration
disable_swap: true
```
Just to verify, you can check what the configuration file looks like using `cat ~/kubespray/inventory/$CLUSTER_NAME/hosts.yml`:
```yaml
all:
  hosts:
    kubernetes1:
      ansible_host: 10.1.3.152
      ip: 10.1.3.152
      access_ip: 10.1.3.152
  children:
    kube_control_plane:
      hosts:
        kubernetes1:
    kube_node:
      hosts:
        kubernetes1:
    etcd:
      hosts:
        kubernetes1:
    k8s_cluster:
      children:
        kube_control_plane:
        kube_node:
    calico_rr:
      hosts: {}
```

## Deploy the cluster
Now deploy the Kubernetes cluster using:
```bash
cd ~/kubespray
ansible-playbook -b -i inventory/$CLUSTER_NAME/hosts.yml cluster.yml --user $NODE_USER -e @inventory/$CLUSTER_NAME/deploy_ansible_vars.yaml
```
Wait until the kubernetes cluster is deployed.

> **NOTE:** You can exit from the  `root` user. Please execute `exit` in `root` session and be sure that you are now in the `$NODE_USER` session.

## Verify the deployment
Configure the `kubeconfig` file in your server:
```bash
# In the server:
mkdir -p ~/.kube
sudo cat /root/.kube/config > ~/.kube/config
sudo chown $NODE_USER:$NODE_USER ~/.kube/config
sudo chmod go-r ~/.kube/config
```
Verify the status of cluster using `kubectl` commands:
```bash
kubectl get pods -n kube-system
# NAME                                          READY   STATUS    RESTARTS       AGE
# calico-kube-controllers-bd5fc6b6-vlcxs        1/1     Running   1 (6d4h ago)   6d4h
# calico-node-mlb6h                             1/1     Running   1 (6d4h ago)   6d4h
# coredns-5c5b9c5cb-s8jhh                       1/1     Running   1 (6d4h ago)   6d4h
# dns-autoscaler-7874cf6bcf-7thct               1/1     Running   1 (6d4h ago)   6d4h
# etcd-kubernetes1                              1/1     Running   1 (6d4h ago)   6d4h
# kube-apiserver-kubernetes1                    1/1     Running   2 (6d4h ago)   6d4h
# kube-controller-manager-kubernetes1           1/1     Running   2 (6d4h ago)   6d4h
# kube-multus-ds-amd64-8j5xm                    1/1     Running   1 (6d4h ago)   6d4h
# kube-proxy-2tkcb                              1/1     Running   1 (6d4h ago)   6d4h
# kube-scheduler-kubernetes1                    1/1     Running   2 (6d4h ago)   6d4h
# kubernetes-dashboard-6b49db6997-w6bx5         1/1     Running   1 (6d4h ago)   6d4h
# kubernetes-metrics-scraper-5dc755864d-qs8kp   1/1     Running   1 (6d4h ago)   6d4h
# local-volume-provisioner-gzfh9                1/1     Running   1 (6d4h ago)   6d4h
# nodelocaldns-kpl9d                            1/1     Running   1 (6d4h ago)   6d4h
```
Finally, you should be able to see the Kubernetes version in client and server using:
```bash
kubectl version --short
# Client Version: v1.23.7
# Server Version: v1.23.7
```
Enjoy Kubernetes!

# Troubleshooting
This section provides some known bugs in the tool that have been covered before.

## Missing sudo password
When you execute the next commands, it is possible that you will be facing with this issue: `Missing sudo password`.
```bash
# Commands that you should have executed
cd ~/kubespray
ansible-playbook -b -i inventory/$CLUSTER_NAME/hosts.yml cluster.yml --user $NODE_USER -e @inventory/$CLUSTER_NAME/deploy_ansible_vars.yaml
```
If yes, install the `sshpass` package and retry the `ansible-playbook` command with the `-kK` flag.
```bash
# Solution
sudo apt update
sudo apt install sshpass
ansible-playbook -b -i inventory/$CLUSTER_NAME/hosts.yml cluster.yml -kK --user $NODE_USER -e @inventory/$CLUSTER_NAME/deploy_ansible_vars.yaml
```