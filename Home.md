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

#### in sievert
1. build
```
cmake -DBLAS=mkl -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=on -DCMAKE_C_COMPILER=icc -DCMAKE_CXX_COMPILER=icpc ..
```
 
2. run
```
LD_LIBRARY_PATH="external/mkl/mklml_lnx_2019.0.1.20180928/lib/:$LD_LIBRARY_PATH" OMP_NUM_THREADS=2 build_release_icc/tools/caffe -engine="MKL2017" time -model models/resnet_simple/resnet_cifar.prototxt -iterations=10
```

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

