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
cmake -DBLAS=Open -DCPU_ONLY=on -DUSE_OPENCV=off -DCMAKE_BUILD_TYPE=Debug ..
```


https://software.intel.com/en-us/articles/comparison-between-intel-optimized-caffe-and-vanilla-caffe-by-intel-vtune-amplifier
