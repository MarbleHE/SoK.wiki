nGraphHE... does not compile ;)

Recommended known-good commit: https://github.com/IntelAI/he-transformer/pull/34

Dependencies that are built automatically:

* ngraph-bridge v0.22.0-rc3 (see [ngraph-tf.cmake](https://github.com/IntelAI/he-transformer/blob/49879416a5b659edc1ca5b31493bc659685ae483/cmake/ngraph-tf.cmake))
* ngraph v0.28.0-rc.1 (see [ngraph.cmake](https://github.com/IntelAI/he-transformer/blob/49879416a5b659edc1ca5b31493bc659685ae483/cmake/ngraph.cmake))
* SEAL v.3.4.5 (see [seal.cmake](https://github.com/IntelAI/he-transformer/blob/49879416a5b659edc1ca5b31493bc659685ae483/cmake/seal.cmake))
* tensorflow v1.14.0 (see [build_ngtf.py](https://github.com/tensorflow/ngraph-bridge/blob/edb381db3cae99f32380034a7c3b474c4a886ef9/build_ngtf.py#L57) in ngraph-bridge repository)
* boost v1.6.9 (see [boost.cmake](https://github.com/IntelAI/he-transformer/blob/master/cmake/boost.cmake))
* Google protobuf v3.10.1 (see [protobuf.cmake](https://github.com/IntelAI/he-transformer/blob/master/cmake/protobuf.cmake))

