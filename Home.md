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
