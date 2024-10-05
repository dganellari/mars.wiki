# Installing Mars with Spack

This page provides instructions on how to install Mars, a Mesh Adaptive Refinement for Supercomputing, using Spack, a flexible package manager that supports multiple versions, configurations, platforms, and compilers.

## Prerequisites

Before you can install Mars with Spack, you need to have Spack installed on your system. If you haven't done so already, you can install Spack with the following commands:

```bash
git clone https://github.com/spack/spack.git
. spack/share/spack/setup-env.sh
```

## Adding Our Spack Repository

Mars is available in our custom Spack repository. To add this repository to your Spack installation, use the `spack repo add` command with the path to the repository. For example:

```bash
spack repo add mars/spack
```

## Installation

Once our Spack repository has been added, you can install Mars with the `spack install` command followed by the name of our software package and any desired variants. For example:

```bash
spack install mars+kokkos+openmp+cuda
```

## Build Options

Mars has several build options that you can enable or disable when installing with Spack:

- `+kokkos`: Enable Kokkos support.
- `+openmp`: Enable OpenMP support.
- `+cxxopts`: Enable cxxopts support.
- `+tests`: Build with unit tests.
- `+cuda`: Enable CUDA support.
- `+rocm`: Enable ROCm support.

You can specify these options when installing Mars with Spack. For example, to install Mars with Kokkos and CUDA support, you would use the following command:

```bash
spack install mars+kokkos+cuda
```

## Dependencies

Mars has several dependencies that need to be installed:

- `cmake@3.18:`
- `mpi`
- `kokkos`
- `kokkos+openmp` (when `+openmp` is enabled)
- `kokkos+cuda+cuda_lambda+wrapper` (when `+cuda` is enabled with gcc)
- `kokkos+cuda` (when `+cuda` is enabled)
- `kokkos+rocm` (when `+rocm` is enabled)
- `kokkos-kernels`
- `googletest` (when `+tests` is enabled)
- `cxxopts`

## Troubleshooting

If you encounter any issues during the installation process, please refer to the [Spack Documentation](https://spack.readthedocs.io/) or contact our support team.