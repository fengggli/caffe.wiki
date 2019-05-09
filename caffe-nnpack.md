#### Prepare

1. Need the nnpack patch from https://github.com/Maratyszcza/caffe-nnpack, its now merged in my branch.
2. in my awnn project, use -DCMAKE_INSTALL_PREFIX=${HOME}/software/install to install all nnpack to my user path. use -fPIC for nnpack build
3. 
```
cmake -DBLAS=Open -DCPU_ONLY=on -DUSE_NNPACK=on -DNNPACK_ROOT=${HOME}/software/install
```