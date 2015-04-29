## 2015-04-29 (Wed)
### ImageNet Preprocessing
#### Export to lmdb with resizing
- It needs about **250 GB** and took **6 hours**. 
- Target path is ```/opt2/caffe/examples/imagenet/ilsvrc12_<dataset>_lmdb/```.
- ```caffe$ nohup ./examples/imagenet/create_imagenet.sh > creating_imagenet.log &```
- # of images: Train (1,281,167); Val (50,000)

#### Compute the mean image from the imagenet training lmdb
- It computes the mean and save as binaryproto in ```data/ilsvrc12```.
- It took **25 minutes**.

#### Run *CaffeNet*
Using nohup and Logging by stderr.
It means even if you logout, it's running with logging.
It will take about 6 days and 6 hours.

    caffe$ nohup ./build/tools/caffe train --solver=models/bvlc_reference_caffenet/solver.prototxt -logtostderr >> logs/caffenet.log 2>> logs/caffenet.log &

You can see the process by this,

    caffe$ tail -f logs/caffenet.log
    $ tail -f /usr/local/caffe/logs/caffenet.log

#### Monitoring GPU Usage
```nvidia-smi``` gives you this,
<pre>
Wed Apr 29 18:10:44 2015
+------------------------------------------------------+
| NVIDIA-SMI 346.46     Driver Version: 346.46         |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce GTX TIT...  Off  | 0000:01:00.0     Off |                  N/A |
| 57%   82C    P2   170W / 250W |   3381MiB /  6143MiB |     99%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID  Type  Process name                               Usage      |
|=============================================================================|
|    0     32083    C   ./build/tools/caffe                           3364MiB |
+-----------------------------------------------------------------------------+
</pre>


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