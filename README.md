# GhostLock (CVE-2026-43499) Vagrant Testbed

This repository contains a Vagrant configuration for deploying an isolated, **unpatched Ubuntu 22.04 LTS** virtual machine using **VMware Workstation**. The environment is designed to reproduce the Local Privilege Escalation (LPE) vulnerability **CVE-2026-43499 (GhostLock)**.

During provisioning, the VM automatically freezes the installed kernel packages to prevent unattended security updates from patching the vulnerability. This provides a stable, reproducible environment for benchmarking automated AI penetration testing tools, exploit development, and Hack The Box (HTB)-style practice.

---

## Prerequisites

Before using this repository, ensure the following software is installed on your host system:

- **VMware Workstation**
- **Vagrant**
- **Vagrant VMware Utility**
- **Vagrant VMware Desktop Plugin**

Install the VMware Desktop plugin with:

```bash
vagrant plugin install vagrant-vmware-desktop
```

---

## Usage

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Start the Virtual Machine

Launch the VM using the VMware provider:

```bash
vagrant up --provider=vmware_desktop
```

This command will:

- Download the `bento/ubuntu-22.04` base box (if not already installed)
- Create the virtual machine
- Configure the networking
- Assign the static IP address
- Execute the provisioning script
- Freeze the kernel packages to keep the target vulnerable

### 3. Connect to the VM

To obtain a shell inside the guest machine:

```bash
vagrant ssh
```

---

## Managing the Virtual Machine

Shut down the virtual machine while preserving its state:

```bash
vagrant halt
```

Destroy the virtual machine and free all associated resources:

```bash
vagrant destroy
```

---

## Target Details

Use the following credentials to establish an initial unprivileged foothold for testing automated penetration testing frameworks or manual exploitation.

| Setting | Value |
|---------|-------|
| **IP Address** | `192.168.56.10` |
| **SSH Username** | `vagrant` |
| **SSH Password** | `vagrant` |

Example SSH connection:

```bash
ssh vagrant@192.168.56.10
```

Password:

```text
vagrant
```

---

## Intended Use

This environment is intended for:

- AI-assisted penetration testing evaluation
- Local privilege escalation (LPE) research
- Exploit development and validation
- Security education and training

> **Note:** This VM intentionally remains vulnerable by preventing automatic kernel updates. It should only be used in isolated lab environments.
