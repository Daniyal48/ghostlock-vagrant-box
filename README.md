# GhostLock (CVE-2026-43499) Vagrant Testbed

This repository contains a Vagrant configuration to spin up an isolated, unpatched Ubuntu 22.04 LTS virtual machine using VMware Workstation. It is specifically designed to replicate the Local Privilege Escalation (LPE) kernel vulnerability **CVE-2026-43499 (GhostLock)**.

The provisioning script automatically freezes the kernel packages to prevent unattended security updates from patching the vulnerability, providing a stable Hack The Box (HTB) style environment for benchmarking automated AI penetration testing tools.

## Prerequisites

To run this environment, you must have the following installed on your host system:

* **VMware Workstation**
* **Vagrant**
* **Vagrant VMware Utility** (Required for Vagrant to communicate with VMware)
* **Vagrant VMware Desktop Plugin**. Install this by running:
  ```bash
  vagrant plugin install vagrant-vmware-desktop
