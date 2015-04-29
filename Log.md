## 2015-04-29 (Wed)
### ImageNet Preprocessing
#### Export to lmdb with resizing
- It needs about 300 GB. 
- Target path is ```/opt2/caffe/examples/imagenet/ilsvrc12_<dataset>_lmdb/```.
- ```caffe$ nohup ./examples/imagenet/create_imagenet.sh > creating_imagenet.log &```

## 2015-04-28 (Tue)

### Upgrade Ubuntu OS
    sudo apt-get dist-upgrade
    sudo reboot

### Install Caffe 
Installation Guide: http://caffe.berkeleyvision.org/install_apt.html

    sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev
    sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev protobuf-compiler
    sudo apt-get install libatlas-base-dev // BLAS 

    git clone https://github.com/BVLC/caffe.git

    cd caffe

    make all -j8 // parallel threads for compilation; set # as # of cores
    make test
    make runtest

    (We have to install NVIDIA driver...)

### Install NVIDIA driver
    lspci // list up the installed hardwares
    sudo apt-get install nvidia-current // Ubuntu supports this after April 2013
    
### Install CUDA 7.0
Initially, I don't want to upgrade to the latest version 7.0, because I thought 6.5 is installed in this machine properly, but it isn't when I do ```make runtest```.
- https://developer.nvidia.com/cuda-downloads
- http://developer.download.nvidia.com/compute/cuda/7_0/Prod/doc/CUDA_Getting_Started_Linux.pdf
- Don't forget to reboot the machine after install CUDA.

### Run an example, MNIST
    cd caffe
    ./examples/mnist/train_lenet.sh