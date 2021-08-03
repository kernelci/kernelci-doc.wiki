**Status: moving to [kernelci.org/docs](https://kernelci.org/docs)**
***

## What is kernelci.org?

[kernelci.org](https://kernelci.org) is a community based, open source distributed test automation system focused on upstream Linux kernel development. KernelCI.org builds many kernel trees automatically, boots them on a wide array of devices and runs test plans for a few subsystems. The results are reported via mailing lists and the web site.

kernelci.org is currently building most all ARM, ARM64, X86 and MIPS kernel configurations.

### KernelCI vs kernelci.org
This wiki refers to **KernelCI** when talking about the project and the software whereas **kernelci.org** is the public service which uses the software to test upstream kernel branches.

### Hardware

kernelci.org uses dedicated build servers donated by several companies and community members.

The hardware for the boot tests is distributed in several labs:
 * BayLibre _(not public)_
 * [Collabora](https://lava.collabora.co.uk/)
 * [LKFT](https://lkft.validation.linaro.org/)
 * [Pengutronix](https://hekla.openlab.pengutronix.de/)
 * [Theobroma Systems](https://lava.theobroma-systems.com/)
 * Bootlin _(not public)_

## Links
* [KernelCI Dashboard - frontend](https://kernelci.org)
* [KernelCI Dashboard API - backend](https://api.kernelci.org)
* [KernelCI Storage](https://storage.kernelci.org)
* [KernelCI Jenkins](https://bot.kernelci.org)
 

For the _staging_ infrastructure:
* [KernelCI Staging Dashboard - frontend](https://staging.kernelci.org)
* [KernelCI Staging Dashboard API - backend](https://api.staging.kernelci.org)
* [KernelCI Staging Storage](http://storage.staging.kernelci.org)
* [KernelCI Staging Jenkins](https://bot.staging.kernelci.org)

## Contact 

* IRC Channel: `#kernelci` in [Freenode](https://freenode.net)
* Mailing lists:
  * [KernelCI discussions](https://groups.io/g/kernelci) - [(list messages are public)](https://groups.io/g/kernelci/topics)
  * [Kernel Build Reports](https://lists.linaro.org/mailman/listinfo/kernel-build-reports) 
* Private email: info AT kernelci.org