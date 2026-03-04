## This code is an attachment of "PIKE: Faster Isogeny-Based Public Key Encryption with Pairing-Assisted Decryption", implementing POKÉ, INKE and PIKE. ##

The code is based on the [code](https://github.com/gusgkr0117/poke) of INKE.

# How-to-use
## Install Clang
```bash
sudo bash -c "$(wget -O - https://apt.llvm.org/llvm.sh)"
```

## Run
```bash
mkdir -p build
cd build
cmake -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Release ..
make
ctest -V -R "poke-test*"
```

# Reference
+ [INKE paper](https://eprint.iacr.org/2025/1458)
+ [POKÉ paper](https://eprint.iacr.org/2024/624)
+ [SQISign git](https://github.com/SQISign/sqisign2d-west-ac24)
+ [fiat-crypto](https://github.com/mit-plv/fiat-crypto)