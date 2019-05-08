#### Step By Step
1. mkdir build and follow the other document to build caffe 
2. get data (cifar10 is similar but requires opencv)
```
cd data/mnist/
./get_mnist.sh
```

3. then create caffe format 
```
./examples/mnist/create_mnist.sh
```
4. Run test
```
build/tools/caffe  time -model examples/mnist/lenet_train_test.prototxt -iterations 10

## for cifar10
build/tools/caffe time -model examples/cifar10/cifar10_quick.prototxt
```
4. tools/caffe.cpp shows how caffe time measure the time, same as mine c++ code actually.
init_net + N*[forward+backward]

#### Steps from (https://sites.google.com/site/deeplearningcvpr2014/)
1. Convert the data to Caffe-format
 * leveldb, hdf5/.mat, list of images, LMDB, etc.
2. Write a Network Definition
 * Write a Solver Protobuffer text
3. Train with the provided train_net tool
 * build/tools/train_net.bin solver.prototxt

4. Examples are your friends
 * caffe/examples/mnist,cifar10,imagenet
 * caffe/tools/*.bin

#### Model
1. LeNet, [gist](https://gist.github.com/fengggli/e93ef59ef6d094aefb8073c69fee48f9) ,
[visualization](http://ethereon.github.io/netscope/#/gist/e93ef59ef6d094aefb8073c69fee48f9)
2. AlexNet, [gist](https://gist.github.com/fengggli/d33e41d835dcc707497012e40e1917ee),
[visualization](http://ethereon.github.io/netscope/#/gist/d33e41d835dcc707497012e40e1917ee)
3. ResNet, [gist](https://gist.github.com/fengggli/1664faaa1343883e79cc93829efc2b62),
[visualization](http://ethereon.github.io/netscope/#/gist/1664faaa1343883e79cc93829efc2b62)
4. Simple Resnet, [gist](https://gist.github.com/fengggli/64b013d6fee840473edc1a9a444e22ca)
[visualization](http://ethereon.github.io/netscope/#/gist/64b013d6fee840473edc1a9a444e22ca)

#### Referenes
1. https://sites.google.com/site/deeplearningcvpr2014/
2. http://neuralnetworksanddeeplearning.com/index.html
3. [An example of resnet10](https://github.com/cvjena/cnn-models/blob/master/ResNet_preact/ResNet10_cvgj/train.prototxt)
4. [Kaiming's caffe script]()
  * In the readme file, there is a visualization (http://ethereon.github.io/netscope/#/gist/db945b393d40bfa26006)
5. [command line usage](http://caffe.berkeleyvision.org/tutorial/interfaces.html)