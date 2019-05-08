1. https://sites.google.com/site/deeplearningcvpr2014/
2. http://neuralnetworksanddeeplearning.com/index.html
3. [An example of resnet10](https://github.com/cvjena/cnn-models/blob/master/ResNet_preact/ResNet10_cvgj/train.prototxt)
4. [Kaiming's caffe script]()
  * In the readme file, there is a visualization (http://ethereon.github.io/netscope/#/gist/db945b393d40bfa26006)
5. [command line usage](http://caffe.berkeleyvision.org/tutorial/interfaces.html)

#### Steps
1. Convert the data to Caffe-format
 * leveldb, hdf5/.mat, list of images, LMDB, etc.
2. Write a Network Definition
 * Write a Solver Protobuffer text
3. Train with the provided train_net tool
 * build/tools/train_net.bin solver.prototxt

4. Examples are your friends
 * caffe/examples/mnist,cifar10,imagenet
 * caffe/tools/*.bin

```