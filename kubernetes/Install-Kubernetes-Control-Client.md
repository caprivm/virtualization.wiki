<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="https://kubernetes.io/">
         <img src="../images/helm-logo.svg" alt="" border=3 height=40 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "8">Install kubectl</font></b>
    </td>
  </tr>
</table>

# Author
**caprivm** (jcaviede@nttdata.com)

# Description
This page shows how to install some Kubernetes cluster management tools such as `kubectl`. Please consider that this tool are operational on an already Kubernetes cluster. You can install it using [kubespray](https://kubespray.io/#/) as suggested by [this link](../kubernetes/Deploy-Kubernetes-cluster-using-Kubespray). The installation tests were done on a server with the following characteristics:

| Feature                   | Value                        |
|---------------------------|------------------------------|
| OS Used                   | Ubuntu 18.04 LTS             |
| vCPU                      | 2                            |
| RAM (GB)                  | 4                            |
| Disk (GB)                 | 50                           |
| Home user                 | ubuntu                       |

The contents of the page are:

[[_TOC_]]

# Install `kubectl`
Install `kubectl` in your server using the next steps:
```bash
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```
For testing, be sure that you copy the `config` file from one of your master nodes to the `~/.kube/config` file in your server. Use the next commands to test installation:
```bash
kubectl version --short
# Client Version: v1.21.1
# Server Version: v1.20.7
kubectl get pods
# No resources found in default namespace.
```