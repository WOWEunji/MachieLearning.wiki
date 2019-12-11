# Machine Learning Project

## TensorFlow Install

1. Version check
- ubuntu 16.04
- python 3.7

2. Create virtual environment

```sudo apt update
sudo apt install python3-dev python3-pip
virtualenv --system-site-packages -p python3 tensorflow-gpu
```

3. Activate Environment

```
source ./tensorflow-gpu/bin/activate
pip install --upgrade pip
pip list
```

4. Install tensorflow


```pip install --upgrade tensorflow-gpu```   

   - verify the install

```python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"```

5. GPU Setting

   - ubuntu 18.04(CUDA 10)
   
   ```
   wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/cuda-repo-ubuntu1804_10.0.130-1_amd64.deb

   sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub

   sudo dpkg -i cuda-repo-ubuntu1804_10.0.130-1_amd64.deb

   wget http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1804/x86_64/nvidia-machine-learning-repo-ubuntu1804_1.0.0-1_amd64.deb

   sudo apt install ./nvidia-machine-learning-repo-ubuntu1804_1.0.0-1_amd64.deb

   sudo apt-get update

   ```
   - Install development and runtime libraries (~4GB)
   ```
    sudo apt-get install --no-install-recommends cuda-10-0
    sudo apt-get install --no-install-recommends libcudnn7=7.6.2.24-1+cuda10.0
    sudo apt-get install --no-install-recommends libcudnn7=7.6.2.24-1+cuda10.0
    sudo apt-get install --no-install-recommends libcudnn7-dev=7.6.2.24-1+cuda10.0
   ```
   


sudo apt-get install gnupg-curl

wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_10.0.130-1_amd64.deb

sudo dpkg -i cuda-repo-ubuntu1604_10.0.130-1_amd64.deb

sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub

sudo apt-get update

wget http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1604/x86_64/nvidia-machine-learning-repo-ubuntu1604_1.0.0-1_amd64.deb

sudo apt install ./nvidia-machine-learning-repo-ubuntu1604_1.0.0-1_amd64.deb

sudo apt-get update

```

```
sudo mkdir /usr/lib/nvidia

sudo apt-get install --no-install-recommends nvidia-418
```

```
sudo apt-get install --no-install-recommends cuda-10-0

 \
    libcudnn7=7.6.2.24-1+cuda10.0  \
    libcudnn7-dev=7.6.2.24-1+cuda10.0
```

```
sudo apt-get install -y --no-install-recommends libnvinfer5=5.1.5-1+cuda10.0 \
    libnvinfer-dev=5.1.5-1+cuda10.0```
```
