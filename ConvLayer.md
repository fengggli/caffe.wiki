#### 

1. In caffe, convolution operations are done image by image: 

https://github.com/fengggli/caffe/blob/6971417a52965ce3fe41672a09d5e040a77a3cd0/src/caffe/layers/base_conv_layer.cpp#L230-L234

2. There is a im2col_nd_cpu available in https://github.com/fengggli/caffe/blob/6971417a52965ce3fe41672a09d5e040a77a3cd0/include/caffe/layers/base_conv_layer.hpp#L98

3. In caffe tutorial:
```C
// Whether to force use of the general ND convolution, even if a specific
  // implementation for blobs of the appropriate number of spatial dimensions
  // is available. (Currently, there is only a 2D-specific convolution
  // implementation; for input blobs with num_axes != 2, this option is
  // ignored and the ND implementation will be used.)
  optional bool force_nd_im2col = 17 [default = false];
}
```

