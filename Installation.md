### Dependencies ###
* [cmake](https://cmake.org), version >= 2.8
* A version of BLAS/LAPACK 
* [SciTools](https://github.com/michaelschueler/scitools). The source code contains a copy of
the SciTools library if the user does not want to link against it.
* [HDF5](https://www.hdfgroup.org/solutions/hdf5/) - optional, required for HDF5 in / output
* MPI - optional, required for MPI versions of the programs
* The code documentation tool [FORD](https://github.com/cmacmackin/ford) is
used for the source code documentation.
* For the interface and plotting scripts, we use `numpy`, `matplotlib`. For reading `hdf5` output, `h5py` is required.

### Compilation ###

We use the [cmake](https://cmake.org) build system to generate Makefiles. We recommend creating a configuration script 
with all options:

```
# From the root directory .../scitools/
# Create configure script
vim configure.sh
```

The basic configure script has the following structure:

```
FC=[Fortran compiler] \
cmake \
	-DCMAKE_BUILD_TYPE=[Release|Debug] \
	-DCMAKE_INCLUDE_PATH=/opt/local/include \
	-DCMAKE_LIBRARY_PATH=/opt/local/lib \
	-Dlapackblas_libraries="[LAPACK]" \
	-DCMAKE_Fortran_FLAGS="[optimization flags|debug flags]" \
	..
```

In the first line, the Fortran compiler is defined. Debugging tools are switched on by setting `CMAKE_BUILD_TYPE=Debug`; otherwise, all assertions and sanity checks are turned off. 

As the next step create a build directory

```
# From the root directory .../scitools/
# Create build directory
mkdir build
cd build
```

and run the configure script:

```
sh ../configure.sh
```

After successful configuration (which generates the Makefiles), compile the library by

```
make
```

After commpleted compilation, the `exe` directory will be created and the executables will be placed there. 

#### OpenMP ####

To enable OpenMP support use the `omp` option in cmake

    -Domp=ON

#### BLAS/LAPACK ####

A version of BLAS / LAPACK is required. In addition to specify the location of BLAS/LAPACK in the `CMAKE_LIBRARY_PATH`, the user should specify their version of BLAS/LAPACK via the `lapackblas_libraries` variable in the configure script. This is required in most cases (exception: compiler wrappers that automatically link against BLAS/LAPACK). 

For example, if you are using Intel MKL, add

	-Dlapackblas_libraries="-mkl"

or similar (refer to the MKL link advisor). For the OpenBLAS library, specify

	-Dlapackblas_libraries="-lopenblas"

Other implementations of BLAS/LAPACK work similarly.

#### HDF5 ####

To enable hdf5 support use the `hdf5` option in cmake

    -Dhdf5=ON

Make sure that the HDF5 library, including the Fortran interface library, is installed on your systems and the library path is included in `CMAKE_LIBRARY_PATH`. Also add the include path where `hdf5.mod` is located to `CMAKE_INCLUDE_PATH`.

#### MPI ####

To enable MPI support use the `mpi` option in cmake

    -Dmpi=ON

You will need to specify an MPI Fortran compiler, for example

    FC=mpif90 \
    cmake \ 
    	...	

#### SciTools ####

**dynamics-w90** uses the [SciTools](https://github.com/michaelschueler/scitools) library for basic mathematical operations. If the SciTools library is already installed on your system, you can directly link against it by specifying


```
-Dscitools_prefix="[prefix]"
```

where `prefix` is the directory where SciTools has been installed (the `lib/` and the `include/` directories should be placed there).

If `scitools_prefix` is not provided to the configuration script, an internal copy of SciTools will be compiled and linked against.

