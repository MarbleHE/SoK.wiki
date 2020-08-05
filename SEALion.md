[SEALion](https://arxiv.org/abs/1904.12840) is a high-level interface that emulates the [Tensorflow](https://www.tensorflow.org/) and [Keras](https://keras.io/) machine learning APIs while enabling homomorphic inference via the underlying SEAL library.

# Overview
SEALion is implemented in Python and accesses the underlying [SEAL Library](https://github.com/microsoft/SEAL) via a Python Extension. 
The tool consists of three major components:
* Heras - High-level api similar to Keras that defines FHE versions of Models and Layers.
* Graph - Lower-level API similar to the lower-level API in Tensorflow
* SEAL Python Extension - Bridge between Python and the C++ SEAL library
* Parameter Estimation - Analyzes a computational graph and estimates the required parameters



## Dependencies
* [SEAL @ aa7bf57](https://github.com/Microsoft/SEAL/tree/aa7bf57aa11a91d9ca8712816550ae68793add99)
* Tensorflow 1.14.0
* Numpy

While SEALion does seem to support Windows in some way, actually executing encrypted computations seems to fail due to some issues with the C++ extension module.
