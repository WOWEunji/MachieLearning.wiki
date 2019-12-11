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

```
docker pull ufoym/deepo
nvidia-docker run --rm ufoym/deepo nvidia-smi
```

11. repository setting

```
mkdir /docker/data
```

12. executing

```
nvidia-docker run -it \
-p 6006:6006 \
-p 2222:2222 \
-h tf2 \
--name tf2 \
-v ~/docker:/data \
ufoym/deepo bash
```
13. jupyter notebook

docker pull ufoym/deepo:all-py36-jupyter

mkdir /docker/data

nvidia-docker run -it \
-p 8888:8888 \
-p 6006:6006 \
-h tf2j \
--name tf2j \
-v ~/docker:/data \
--ipc=host ufoym/deepo:all-py36-jupyter \
jupyter notebook --no-browser \
--ip=0.0.0.0 \
--allow-root \
--NotebookApp.token= --notebook-dir='/data'


> reference : https://eungbean.github.io/2018/11/09/Ubuntu-Installation2-3/