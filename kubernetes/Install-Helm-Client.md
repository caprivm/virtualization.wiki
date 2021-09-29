<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="https://helm.sh/">
         <img src="../images/helm-logo.svg" alt="" border=3 height=40 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "8">Install Helm v3 or Helm v2</font></b>
    </td>
  </tr>
</table>

# Author
**caprivm** (jcaviede@nttdata.com)

# Description
This page shows how to install some Kubernetes cluster management tools such as [`helm`](https://helm.sh/). Please consider that this tool are operational on an already Kubernetes cluster. You can install it using [kubespray](https://kubespray.io/#/) as suggested by [this link](../kubernetes/Deploy-Kubernetes-cluster-using-Kubespray). The installation tests were done on a server with the following characteristics:

| Feature                   | Value                        |
|---------------------------|------------------------------|
| OS Used                   | Ubuntu 18.04 LTS             |
| vCPU                      | 2                            |
| RAM (GB)                  | 4                            |
| Disk (GB)                 | 50                           |
| Home user                 | ubuntu                       |

The contents of the page are:

[[_TOC_]]

# Install Helm v3
Install Helm v3 in your server following the next steps:
```bash
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```
Add a Helm repository for testing the correct installation. In this case, add bitnami:
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
# "bitnami" has been added to your repositories
```
List the repositories availables:
```bash
helm repo list
# NAME            URL
# bitnami         https://charts.bitnami.com/bitnami
```

# Install Helm v2
Install Helm v2 in your server following the next steps:
```bash
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm2
```
Init the `tiller-deploy` agent in the cluster using:
```bash
helm init
```
If after this there is still an error with commands like `helm init` or `helm list -A`, or they are not available, enable them via:
```bash
kubectl -n kube-system create serviceaccount tiller
kubectl -n kube-system create clusterrolebinding tiller-cluster-admin --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
kubectl -n kube-system patch deploy tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'
# Run again
helm init
```
List the repositories availables:
```bash
helm repo list
# NAME            URL
# bitnami         https://charts.bitnami.com/bitnami
```