The NN inference benchmark is an image classification task, using a relatively simple neural network. 

# Task
The input is an encrypted image, and the application must classify that image into one of ten categories.
For [MNIST](http://yann.lecun.com/exdb/mnist/), the categories are handwritten digits 0-9, while for [CIFAR-10](https://en.wikipedia.org/wiki/CIFAR-10) the classes are objects like dogs, cars or planes. In each case, the images are relatively low-resolution (28x28px for MNIST, 32x32px for CIFAR-10).
The networks will be pre-trained and weights/etc are available as plaintext (i.e. the FHE task is inference only). 

## Networks
There are currently two candidates for convolutional neural networks (CNNs):
* [MNIST](http://yann.lecun.com/exdb/mnist/) using a [LeNet-5](http://yann.lecun.com/exdb/lenet/)-like network as seen [here](https://github.com/tensorflow/models/blob/v1.9.0/tutorials/image/mnist/convolutional.py):
```
conv [5x5x1x32,'SAME']  + bias + ReLU # replaced with a*x*x+b*x
max_pool [2x2] # replaced with avg_pool
conv [5,5,32,64,'SAME'] + bias + ReLU # replaced with a*x*x+b*x
max_pool [2x2] # replaced with avg_pool
flatten
fc [...] + bias + ReLU # replaced with a*x*x+b*x
droput 50% # only during training
fc [512] + bias
softmax
```
* [CIFAR-10](https://en.wikipedia.org/wiki/CIFAR-10) using [SqueezeNet-CIFAR](https://github.com/kaizouman/tensorsandbox/tree/2fb7475c327f9568958e2a0bb6f0f0d6c1fa1e55/cifar10/models/squeeze):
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

## Modifications for FHE

### Non-Polynomial Functions
Non-polynomial functions like the [ReLU activation function](https://en.wikipedia.org/wiki/Rectifier_(neural_networks)) cannot be expressed directly in the BFV, BGV and CKKS schemes. Therefore, we will follow a similar route to the authors of [CHET](https://www.microsoft.com/en-us/research/publication/chet-an-optimizing-compiler-for-fully-homomorphic-neural-network-inferencing/):
> [..] we modified the activation functions to a second-degree polynomial. The key difference with prior work is that our activation functions are f(x)=ax^2+bx with learnable parameters a and b. During the training phase, the CNN adjusts these parameters to implement an appropriate activation function. We also replaced max-pooling with average-pooling.

### Binary Networks
When using a binary plaintext space (which is always the case for TFHE), we can easily implement complex functions with a Look-Up-Table (LUT). However, operations like multiplications and additions, which are abundant in CNNs, are very expensive since we need to emulate binary addition and multiplication circuits. As a result, it might be more suitable to explore heavily quantized neural networks that use binary weights.

# Implementations in Tools

# SEALion
SEALion hardcodes its activation function to f(x) = x^2 
SEALion curently only supports fully connected (or "dense") layers, therefore the model has to be significantly simplified to work in SEALion. 
In order to achieve comparable performance, we replaced the two convolutional layers with one fully connected layer.