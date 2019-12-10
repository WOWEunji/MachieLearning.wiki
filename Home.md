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


    verify the install


```python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"```
