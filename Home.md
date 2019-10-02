Welcome to the caffe wiki!

see the [docker file](https://github.com/BVLC/caffe/blob/master/docker/cpu/Dockerfile)
Use this branch https://github.com/fengggli/caffe/tree/fengggli-archlinux-cpuonly
## Arch CPU only
#### packages
```
openblas
cblas
gflags
google-glog
```
#### build
```
cmake -DBLAS=mkl ..
```

#### with intel-caffe
1. https://software.intel.com/en-us/articles/comparison-between-intel-optimized-caffe-and-vanilla-caffe-by-intel-vtune-amplifier
2. need to turn off conda path

#### In stampde
Note: 
1. I could refer to http://www.andrewjanowczyk.com/installing-caffe-on-the-ohio-super-computing-osc-ruby-cluster/
2. https://github.com/intel/caffe/wiki/Installation

0. module load boost
1. build protobuf (follow )
2. Use 
```
cmake -DPROTOBUF_INSTALLED_PATH="/home1/04446/tg837458/software/install/" -DBLAS=mkl -DUSE_LMDB=off -DUSE_LEVELDB=off -DUSE_OPENCV=off ..
```

