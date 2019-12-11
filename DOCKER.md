1. DOCKER INSTALL

``` curl -fsSL https://get.docker.com/ | sudo sh ```
``` sudo usermod -aG docker $USER ```

2. docker-gpu

```distribution=$(. /etc/os-release;echo $ID$VERSION_ID)

distribution=$(. /etc/os-release;echo $ID$VERSION_ID)

curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit

sudo systemctl restart docker

```