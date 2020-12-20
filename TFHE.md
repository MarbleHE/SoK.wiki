[TFHE](https://github.com/tfhe/tfhe) is an FHE library written in C++ developed by [Inpher](https://www.inpher.io/)

# Usability
TFHE requires a lot of manual management of pointers. It uses raw pointers both for single Ciphertexts and to pass arrays of multiple Ciphertexts corresponding to the binary representation of a number. This circumvents a lot of the type safety possible in C++ and leads to frequent illegal memory access bugs during development.