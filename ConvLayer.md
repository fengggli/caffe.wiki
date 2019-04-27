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
4. In convolution layer, images are processed one by one:
```C
void ConvolutionLayer<Dtype>::Forward_cpu(const vector<Blob<Dtype>*>& bottom,
      const vector<Blob<Dtype>*>& top) {
  const Dtype* weight = this->blobs_[0]->cpu_data();
  for (int i = 0; i < bottom.size(); ++i) {
    const Dtype* bottom_data = bottom[i]->cpu_data();
    Dtype* top_data = top[i]->mutable_cpu_data();
    for (int n = 0; n < this->num_; ++n) {
      this->forward_cpu_gemm(bottom_data + n * this->bottom_dim_, weight,
          top_data + n * this->top_dim_);
      if (this->bias_term_) {
        const Dtype* bias = this->blobs_[1]->cpu_data();
        this->forward_cpu_bias(top_data + n * this->top_dim_, bias);
      }
    }
  }
}

```
Question: can those be launched together?

5. Dimension analysis:
 * W is simple:  is pre-allocated: has shape Fx(C*HH*WW)
 * x_col is preallocated: shape (C*HH*WW)x(H'*W'), where H' and W' are the output spatial dimension
 * output will be  Fx(H'*W')

6. make_transpose can just be another dgemm func? (This way we could have advantage over caffe per-img version)
