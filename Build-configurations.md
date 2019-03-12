KernelCI job configuration is defined in YAML files for builds and tests.  This page covers the builds, see also the related page about [tests](https://github.com/kernelci/kernelci-doc/wiki/Test-configurations).

All the top-level build configurations are contained in a YAML file: [`build-configs.yaml`](https://github.com/kernelci/kernelci-core/blob/master/build-configs.yaml).  This defines all the kernels that need to be built, with some attributes to cover all the details and variants.

There are several types of entries in this file:
* **trees** are git repositories
* **config fragments** are modular lists of kernel config values
* **build environments** define the available compilers
* **architectures** are to keep all the properties related to each CPU architecture
* **build configurations** are combinations of all of the above

