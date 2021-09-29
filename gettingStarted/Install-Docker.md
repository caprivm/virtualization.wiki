<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="https://www.docker.com/">
         <img src="../images/docker-logo.png" alt="" border=3 height=40 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "8">Install docker and docker-compose</font></b>
    </td>
  </tr>
</table>

# Author
**caprivm** (jcaviede@nttdata.com)

# Description
This page shows how to install [docker](https://www.docker.com/) and [docker-compose](https://docs.docker.com/compose/install/) on a virtual machine. The installation tests were performed on a server with the following features:

| Feature                   | Value                        |
|---------------------------|------------------------------|
| OS Used                   | Ubuntu 18.04 LTS             |
| vCPU                      | 4                            |
| RAM (GB)                  | 8                            |
| Disk (GB)                 | 50                           |
| Home user                 | ubuntu                       |

The contents of the page are:

[[_TOC_]]

# Install Docker
To install docker, perform the following steps:
```bash
# Install Docker essentials.
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release software-properties-common net-tools
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```
If you would like to use Docker as a non-root user, you should now consider adding your user to the `docker` group with something like:
```bash
sudo groupadd docker
sudo usermod -aG docker $USER
```
Remember to restart your session to take effect. You can verify that Docker Engine is installed correctly by running the `hello-world` image.
```bash
docker run hello-world
```

# Install Docker Compose
You can run Compose on macOS, Windows, and 64-bit Linux. On Linux, you can download the Docker Compose binary from the [Compose repository release page on GitHub](https://github.com/docker/compose/releases). Follow the instructions from the link, which involve running the curl command in your terminal to download the binaries. These step-by-step instructions are also included below.

**NOTE:** At time of writing, the `docker-compose` version is `1.29.2`. Change according to your requiriments.
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```
Test the installation using:
```bash
docker-compose --version
# docker-compose version 1.29.2, build 1110ad01
```

# (Optional) Configure Docker to start on boot
Most current Linux distributions (RHEL, CentOS, Fedora, Debian, Ubuntu 16.04 and higher) use `systemd` to manage which services start when the system boots. **On Debian and Ubuntu, the Docker service is configured to start on boot by default**. To automatically start Docker and Containerd on boot for other distros, use the commands below:
```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```
To disable this behavior, use `disable` instead.
```bash
sudo systemctl disable docker.service
sudo systemctl disable containerd.service
```