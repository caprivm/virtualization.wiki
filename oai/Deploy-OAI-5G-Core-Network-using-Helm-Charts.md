**caprivm** (jcaviedesv@unal.edu.co)

# Description
This page explains all the steps required to deploy the OAI 5G-CN (OpenAirInterface 5G Core Network) using Helm Charts. As it says in the official page (https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed/-/blob/master/docs/DEPLOY_SA5G_HC.md), "OAI 5G-CN is being designed to keep up with the latest cloud native deployment scenarios. This release of helm charts is focused on deploying each Cloud-native Network Function (CNF) individually". The software it was tested on is:

| Feature                   | Value                             |
|---------------------------|-----------------------------------|
| Kubernetes Cluster        | minikube                          |
| Minikube Version          | v1.22.0                           |
| Minikube Commit           | a03fbcf166                        |
| OS Used                   | Ubuntu 20.04.3 LTS                |
| vCPU                      | 8                                 |
| RAM (GB)                  | 16                                |
| Disk (GB)                 | 150                               |
| Home User                 | ubuntu                            |
| Kubernetes Version        | Client: v1.22.1, Server: v1.21.2  |
| Helm Version              | v3.8.2+g6e3701e                   |

The contents of the page are:
- [Description](#description)
- [Install Helm Charts](#install-helm-charts)

# Install Helm Charts

kubectl create ns oai

