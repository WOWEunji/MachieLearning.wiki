1. DOCKER INSTALL

``` curl -fsSL https://get.docker.com/ | sudo sh ```
``` sudo usermod -aG docker $USER ```

2. docker-gpu

```distribution=$(. /etc/os-release;echo $ID$VERSION_ID)

distribution=$(. /etc/os-release;echo $ID$VERSION_ID)

curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit\

sudo apt-get install nvidia-docker2

sudo apt-get install -y nvidia-docker2
sudo pkill -SIGHUP dockerd

sudo systemctl restart docker

```

3. tensorflow docker image downlaod

``` 
docker pull tensorflow/tensorflow:latest-gpu-jupyter
```

4. docker gpu
```
docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi
```

5. gpu image example
```
docker run --runtime=nvidia -it --rm tensorflow/tensorflow:latest-gpu
```

6. latest tensorflow gpu image bash shell session start

```
docker run --runtime=nvidia -it tensorflow/tensorflow:latest-gpu bash
```

10. ufoym/deepo install

docker pull ufoym/deepo
nvidia-docker run --rm ufoym/deepo nvidia-smi