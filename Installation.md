## hyper.deal and deal.II

The library `hyper.deal` depends on `deal.II`. If you have not installed `deal.II`, you can install it 
with the following commands:

```bash
git clone https://github.com/dealii/dealii.git
mkdir dealii-build
cd dealii-build/

cmake \
    -D DEAL_II_WITH_64BIT_INDICES="ON" \
    -D CMAKE_BUILD_TYPE="DebugRelease" \
    -D CMAKE_CXX_COMPILER="mpic++" \
    -D CMAKE_CXX_FLAGS="-march=native -Wno-array-bounds -std=c++17" \
    -D DEAL_II_CXX_FLAGS_RELEASE="-O3" \
    -D CMAKE_C_COMPILER="mpicc" \
    -D CMAKE_INSTALL_PREFIX="../dealii-install" \
    -D DEAL_II_WITH_MPI="ON" \
    -D DEAL_II_WITH_P4EST="OFF" \
    -D MPIEXEC_PREFLAGS="-bind-to none" \
    -D DEAL_II_WITH_LAPACK="ON" \
    -D DEAL_II_WITH_HDF5="OFF" \
    -D DEAL_II_FORCE_BUNDLED_BOOST="OFF" \
    -D DEAL_II_WITH_TRILINOS="OFF" \
    -D DEAL_II_WITH_THREADS="OFF" \
    -D DEAL_II_WITH_METIS:BOOL="OFF" \
    -D DEAL_II_COMPONENT_EXAMPLES="OFF" \
    ../dealii

make -j20

cd ..
```

Now, you can build `hyper.deal`. You need to specify the path to the 
`deal.II` build folder, which is here `../dealii-build`: 

```bash
git clone https://github.com/hyperdeal/hyperdeal.git
mkdir hyperdeal-build
cd hyperdeal-build/

cmake -D DEAL_II_DIR=../dealii-build ../hyperdeal

make -j10

cd ..
```


## Adding optional libraries

## Test suite

The correctness of the library built on your system can be checked via:

```bash
cd hyperdeal-build
ctest
```

## Documentation

The `Doxygen` documentation can be built via:
```bash
cd hyperdeal-build
make doxygen
```