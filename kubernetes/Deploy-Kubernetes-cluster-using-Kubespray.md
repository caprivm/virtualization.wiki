<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="https://kubespray.io/#/">
         <img src="../images/kubespray-logo.png" alt="" border=3 height=40 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "8">Install Kubernetes cluster with Kubespray</font></b>
    </td>
  </tr>
</table>

# Author
**caprivm** (jcaviede@nttdata.com)

# Description
This page shows how to install a Kubernetes Cluster, using the open source tool [Kubespray](https://kubespray.io/#/). The purpose is to deploy, from a `deployment-machine`, a Kubernetes cluster on `n` nodes created as virtual machines. The sizing used for the `deployment-machine` is:

| Feature                   | Value                        |
|---------------------------|------------------------------|
| OS Used                   | Ubuntu 18.04 LTS             |
| vCPU                      | 2                            |
| RAM (GB)                  | 4                            |
| Disk (GB)                 | 50                           |
| Home user                 | ubuntu                       |

For practical purposes, in this guide, **3 nodes are configured**. The nodes configured for the Kubernetes cluster have the following dimensioning. It is important to mention that this dimensioning is hardly sufficient. Any added value can improve cluster performance:

| Feature                   | Value                        |
|---------------------------|------------------------------|
| OS Used                   | Ubuntu 18.04 LTS             |
| vCPU                      | 4                            |
| RAM (GB)                  | 8                            |
| Disk (GB)                 | 80                           |
| Home user                 | ubuntu                       |

The contents of the page are:

[[_TOC_]]

# Prerequisites
Before executing the step-by-step of this guide, it is important that in the `deployment-machine` that you have to install the cluster, you have the cluster management tools installed:
1. [Intall `kubectl`](gettingStarted/Install-kubernetes-commands-and-Helm)
2. [Install `helm`](gettingStarted/Install-kubernetes-commands-and-Helm)

## Environment Variables
The list of environment variables used for this implementation are summarized in the following `exports`:
```bash
export NODE_USER="ubuntu"
export KUBESPRAY_TAG="v2.17.0"
export CLUSTER_NAME="myk8s_cluster"
export NODES_HOSTNAME_PREFIX="compute"
```
To make this guide more practical, three nodes are deployed in virtual machines with the following IPs:

| Node                   | IP                       |
|------------------------|--------------------------|
| <node-1>               | 192.168.1.10             |
| <node-2>               | 192.168.1.20             |
| <node-3>               | 192.168.1.30             |

**NOTE:** Replace or configure each of the variables according to your environment.

# Deploy a Kubernetes Cluster
This section shows how to deploy a Kubernetes cluster using open source tools such as [Kubespray](https://kubespray.io/#/).

## Config your `Kubernetes nodes`
On each of the nodes arranged for the Kubernetes deployment:
```bash
# Add user to root privileges
sudo vi /etc/sudoers
# Add the next line
ubuntu  ALL=(ALL) NOPASSWD:ALL
sudo apt update && sudo apt upgrade -y
```

## Config your `deployment-machine`
Considering that you have a `deployment-machine` from where you run all the cluster management commands, be sure that this machine reaches all the nodes in your cluster without the need for a password:
```bash
ssh-keygen
# Pass the deployment machine public key to each node
ssh-copy-id -i ~/.ssh/id_rsa $NODE_USER@192.168.1.10
ssh-copy-id -i ~/.ssh/id_rsa $NODE_USER@192.168.1.20
ssh-copy-id -i ~/.ssh/id_rsa $NODE_USER@192.168.1.30
# Confirm target doesn't need password and repeat in all the cluster nodes
ssh $NODE_USER@192.168.1.10
ssh $NODE_USER@192.168.1.20
ssh $NODE_USER@192.168.1.30
```
Create an `alias` in your deployment machine for each node so that you can access it more easily:
```bash
sudo vi ~/.bashrc
# Add the next lines
# ...
# alias k8scompute-1='ssh $NODE_USER@192.168.1.10'
# alias k8scompute-2='ssh $NODE_USER@192.168.1.20'
# alias k8scompute-2='ssh $NODE_USER@192.168.1.30'
# ....
source ~/.bashrc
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
# Install dependencies from ``requirements.txt``
# In the Entel environment it is necessary use the proxy variable
sudo pip3 install -r requirements.txt
# Copy ``inventory/sample`` as ``inventory/onf``
cp -rfp inventory/sample inventory/$CLUSTER_NAME
# declare IPs of the ubuntu nodes (staging)
declare -a IPS=(192.168.1.10 192.168.1.20 192.168.1.30)
```
Now, to deploy a full cluster, some additional variables may be needed. The configuration file is usually delivered as an external variable to the `ansible-playbook` used for cluster deployment. For a cluster to be integrated with OSM, create a `deploy_ansible_vars.yaml` file:
```yaml
ansible_user: $NODE_USER
bootstrap_os: $NODE_USER

helm_enabled: true
kube_network_plugin: calico
kube_network_plugin_multus: true

kube_apiserver_port: 6443
kube_pods_subnet: 10.233.64.0/18
kube_network_node_prefix: 24
kube_service_addresses: 10.233.0.0/18
kubeadm_control_plane: "true"
etcd_kubeadm_enabled: true
kube_proxy_mode: ipvs
enable_nodelocaldns: true
resolvconf_mode: host_resolvconf

# Copies kubectl and kubeconfig to your ansible host
kubectl_localhost: true
kubeconfig_localhost: true

# Change these to your private nameservers if needed
nameservers:
  - 8.8.8.8
  - 8.8.4.4
upstream_dns_servers:
  - 8.8.8.8
  - 8.8.4.4

docker_cgroup_driver: systemd
kubelet_cgroup_driver: systemd

# Advanced options for enabling/disabling Helm charts
kubevirt_enabled: false
dashboard_enabled: true
enable_nodelocaldns: true
dns_mode: coredns
```
Next, you have to update the ansible inventory with the variables related to the nodes. Kubespray provides a script for this:
```bash
HOST_PREFIX=$NODES_HOSTNAME_PREFIX KUBE_MASTERS_MASTERS=2 CONFIG_FILE=inventory/$CLUSTER_NAME/hosts.yml python3 contrib/inventory_builder/inventory.py ${IPS[@]}
```
You can check what the configuration file looks like using `cat ~/kubespray/inventory/$CLUSTER_NAME/hosts.yml`. Now deploy the Kubernetes cluster using:
```bash
cd ~/kubespray
ansible-playbook -b -i inventory/$CLUSTER_NAME/hosts.yml cluster.yml --user ubuntu -e @deploy_ansible_vars.yaml -vvv > install.log
```
Go to one of the `master` nodes and verify the cluster operation:
```bash
# Use alias
k8scompute-1
# In master node
mkdir -p ~/.kube
sudo cat /root/.kube/config > ~/.kube/config
sudo chown $NODE_USER:$NODE_USER ~/.kube/config
sudo chmod go-r ~/.kube/config
# Verify cluster status
kubectl get pods -A
```
Output example:
```
NAMESPACE        NAME                                          READY   STATUS    RESTARTS   AGE
kube-system      calico-kube-controllers-8b5ff5d58-zw68r       1/1     Running   2          2d15h
kube-system      calico-node-2rnjb                             1/1     Running   1          2d15h
kube-system      calico-node-4w85q                             1/1     Running   1          2d15h
kube-system      calico-node-gbs5r                             1/1     Running   2          2d15h
kube-system      coredns-7cc786fc97-9f5qt                      1/1     Running   1          2d15h
kube-system      coredns-7cc786fc97-rv95x                      1/1     Running   1          2d15h
kube-system      dns-autoscaler-5b7b5c9b6f-f98nx               1/1     Running   1          2d15h
kube-system      etcd-node1                                    1/1     Running   2          2d15h
kube-system      etcd-node2                                    1/1     Running   2          2d15h
kube-system      kube-apiserver-node1                          1/1     Running   3          2d15h
kube-system      kube-apiserver-node2                          1/1     Running   2          2d15h
kube-system      kube-controller-manager-node1                 1/1     Running   2          2d15h
kube-system      kube-controller-manager-node2                 1/1     Running   2          2d15h
kube-system      kube-multus-ds-amd64-22xnz                    1/1     Running   1          2d15h
kube-system      kube-multus-ds-amd64-28xtl                    1/1     Running   1          2d15h
kube-system      kube-multus-ds-amd64-6687k                    1/1     Running   1          2d15h
kube-system      kube-proxy-2z98q                              1/1     Running   2          2d15h
kube-system      kube-proxy-6tnrw                              1/1     Running   2          2d15h
kube-system      kube-proxy-msrc9                              1/1     Running   2          2d15h
kube-system      kube-scheduler-node1                          1/1     Running   3          2d15h
kube-system      kube-scheduler-node2                          1/1     Running   2          2d15h
kube-system      kubernetes-dashboard-86c6f9df5b-hjrb4         1/1     Running   0          2d14h
kube-system      kubernetes-metrics-scraper-678c97765c-jk5t2   1/1     Running   0          2d14h
kube-system      nginx-proxy-node3                             1/1     Running   1          2d15h
kube-system      nodelocaldns-5t6jm                            1/1     Running   2          2d15h
kube-system      nodelocaldns-66vjw                            1/1     Running   2          2d15h
kube-system      nodelocaldns-8hjwq                            1/1     Running   2          2d15h
```
Bring the `config` file to the `deployment-machine` of one of the `master` nodes for cluster management:
```bash
# In the deployment machine
mkdir -p ~/.kube
sudo sftp $NODE_USER@192.168.1.10:/home/$NODE_USER/.kube/config ~/.kube/.
sudo chown $NODE_USER:$NODE_USER ~/.kube/config
sudo chmod go-r ~/.kube/config
```
Now in your `deployment-machine` you should be able to run any `kubectl` or `helm` command:
```bash
kubectl version --short
# Client Version: v1.21.1
# Server Version: v1.20.7
helm version
# version.BuildInfo{Version:"v3.6.0", GitCommit:"7f2df6467771a75f5646b7f12afb408590ed1755", GitTreeState:"clean", GoVersion:"go1.16.3"}
```


# Troubleshooting
If any of the `kubectl` or `helm` commands fail, you may have `swap` memory configured on the device from which you launch the commands. Check and disable it:
```bash
free -m
#               total        used        free      shared  buff/cache   available
# Mem:           3944         251         732           0        2960        3437
# Swap:             0           0           0
sudo swapoff -a
sudo service kubelet restart
kubectl get pods -A
```