The CNN inference benchmark is an image classification task, using a simple convolutional neural network. 

# Networks
There are currently two candidates:
* [MNIST](http://yann.lecun.com/exdb/mnist/) using a [LeNet-5](http://yann.lecun.com/exdb/lenet/)-like network: 2x{Conv, Relu, Maxpool}, FC, ReLu, FC, (softmax)
* [CIFAR-10](https://en.wikipedia.org/wiki/CIFAR-10) using [SqueezeNet-CIFAR](https://github.com/kaizouman/tensorsandbox/tree/master/cifar10/models/squeeze):
```
conv [3x3x3x64]
pool x2
fire 16/64/64
fire 16/64/64
pool x2
fire 32/128/128
fire 32/128/128
conv [1,1,128*2,10]
average pool
```

# Modifications for FHE
Non-polynomial functions like the [ReLU activation function](https://en.wikipedia.org/wiki/Rectifier_(neural_networks)) cannot be expressed directly in the BFV, BGV and CKKS schemes. Therefore, we will follow a similar route to the authors of [CHET](https://www.microsoft.com/en-us/research/publication/chet-an-optimizing-compiler-for-fully-homomorphic-neural-network-inferencing/):
> [..] we modified the activation functions to a second-degree polynomial. The key difference with prior work is that our activation functions are f(x)=ax2+bx with learnable parameters a and b. During the training phase, the CNN adjusts these parameters to implement an appropriate activation function. We also replaced max-pooling with average-pooling.