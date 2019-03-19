## What's kernelci.org?

[KernelCI.org](https://kernelci.org) is a community based, open source distributed test automation system focused on upstream Linux kernel development. KernelCI.org builds many kernel trees automatically, boots them on a wide array of devices and runs test plans for a few subsystems. The results are reported via mailing lists and the web site.

KernelCI.org is currently building most all ARM, ARM64, X86 and MIPS kernel configurations.

### KernelCI vs kernelci.org
This wiki refers to **KernelCI** when talking about the project and the software whereas **kernelci.org** is the public service which uses the software to test upstream kernel branches.

### Hardware

kernelci.org uses dedicated build servers donated by several companies and community members.

The hardware for the boot tests is distributed in several labs:
 * [BayLibre](http://lava.baylibre.com:10080/)
 * [Collabora](https://lava.collabora.co.uk/)
 * [LKFT](https://lkft.validation.linaro.org/)
 * [Pengutronix](https://hekla.openlab.pengutronix.de/) _(IPv6 only)_
 * [Theobroma Systems](https://lava.theobroma-systems.com/)
 * [Matt Hart](http://lava.streamtester.net/)
 * [Dan Rue](https://lava.therub.org/)
 * Bootlin _(not public)_

## Links
* [KernelCI Dashboard - frontend](https://kernelci.org)
* [KernelCI Dashboard API - backend](https://api.kernelci.org)
* [KernelCI Storage](https://storage.kernelci.org)
* [KernelCI Jenkins](https://ci.kernelci.org)
 

For the _staging_ infrastructure:
* [KernelCI Staging Dashboard - frontend](https://staging.kernelci.org)
* [KernelCI Staging Dashboard API - backend](https://staging-api.kernelci.org)
* [KernelCI Staging Storage](http://staging-storage.kernelci.org)
* [KernelCI Staging Jenkins](https://staging-ci.kernelci.org)

## Contact 

* IRC Channel: `#kernelci` in [Freenode](https://freenode.net)
* Mailing lists:
  * [KernelCI discussions](https://groups.io/g/kernelci) - [(list messages are public)](https://groups.io/g/kernelci/topics)
  * [Kernel Build Reports](https://lists.linaro.org/mailman/listinfo/kernel-build-reports) 
* Private email: info AT kernelci.org