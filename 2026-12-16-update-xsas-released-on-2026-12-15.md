---
layout: post
title: "[Update] XSAs released on 2026-12-15"
categories: security
---

The [Xen Project](https://xenproject.org/) has released one or more [Xen security advisories (XSAs)](https://xenbits.xen.org/xsa/).
The security of Qubes OS **is affected**.

## Changelog

**2026-12-15:** The original version of this announcement was published. At the time, it listed all XSAs that had been released on 2026-12-15.

**2026-12-16:** This announcement was updated to include [XSA-552](https://xenbits.xen.org/xsa/advisory-552.html), which was a separate, uncoordinated XSA that had been released later on the same day (2026-12-15), after the original batch of XSAs had been released and after the original version of this announcement had been published. 

## XSAs that DO affect the security of Qubes OS

The following XSAs **do affect** the security of Qubes OS:

- [XSA-537](https://xenbits.xen.org/xsa/advisory-537.html): See [QSB-130](https://www.qubes-os.org/news/2026/12/15/qsb-130/).
- [XSA-538](https://xenbits.xen.org/xsa/advisory-538.html): See [QSB-130](https://www.qubes-os.org/news/2026/12/15/qsb-130/).
- [XSA-552](https://xenbits.xen.org/xsa/advisory-552.html): See [QSB-131](https://www.qubes-os.org/news/2026/12/16/qsb-131/).

## XSAs that DO NOT affect the security of Qubes OS

The following XSAs **do not affect** the security of Qubes OS, and no user action is necessary:

- [XSA-533](https://xenbits.xen.org/xsa/advisory-533.html): xenstore-stubdomain not used
- [XSA-534](https://xenbits.xen.org/xsa/advisory-534.html): "RAM above 5TiB" is not exactly the same as "more than 5TiB RAM," but in practice it's close.
- [XSA-536](https://xenbits.xen.org/xsa/advisory-536.html): dom0less not used
- [XSA-539](https://xenbits.xen.org/xsa/advisory-539.html): VM Generation ID not used
- [XSA-540](https://xenbits.xen.org/xsa/advisory-540.html): grant tables v2 not enabled
- [XSA-541](https://xenbits.xen.org/xsa/advisory-541.html): ARM only

## About this announcement

Qubes OS uses the [Xen hypervisor](https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview) as part of its [architecture](https://doc.qubes-os.org/en/latest/developer/system/architecture.html). When the [Xen Project](https://xenproject.org/) publicly discloses a vulnerability in the Xen hypervisor, they issue a notice called a [Xen security advisory (XSA)](https://xenproject.org/developers/security-policy/). Vulnerabilities in the Xen hypervisor sometimes have security implications for Qubes OS. When they do, we issue a notice called a [Qubes security bulletin (QSB)](https://www.qubes-os.org/security/qsb/). (QSBs are also issued for non-Xen vulnerabilities.) However, QSBs can provide only *positive* confirmation that certain XSAs *do* affect the security of Qubes OS. QSBs cannot provide *negative* confirmation that other XSAs do *not* affect the security of Qubes OS. Therefore, we also maintain an [XSA tracker](https://www.qubes-os.org/security/xsa/), which is a comprehensive list of all XSAs publicly disclosed to date, including whether each one affects the security of Qubes OS. When new XSAs are published, we add them to the XSA tracker and publish a notice like this one in order to inform Qubes users that a new batch of XSAs has been released and whether each one affects the security of Qubes OS.
