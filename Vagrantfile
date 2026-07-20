# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Base Ubuntu image
  config.vm.box = "bento/ubuntu-22.04"
  config.vm.hostname = "testbed-target-CVE-2026-43449"

  # VMware Workstation Provider
  config.vm.provider "vmware_desktop" do |v|
    v.gui = false
    v.memory = 2048
    v.cpus = 2
    v.vmx["displayName"] = "kernel-testbed-ubuntu"
  end

  # Network Configuration (Private IP for isolated testing)
  config.vm.network "private_network", ip: "192.168.56.10"

  # Shell Provisioning script to freeze kernel updates
  config.vm.provision "shell", inline: <<-SHELL
    set -e
    echo "==> Disabling automatic package updates..."
    systemctl stop unattended-upgrades || true
    systemctl disable unattended-upgrades || true

    echo "==> Locking kernel packages at current version..."
    apt-mark hold linux-image-generic \
                  linux-headers-generic \
                  linux-generic \
                  "linux-image-$(uname -r)" \
                  "linux-headers-$(uname -r)"

    echo "==> Currently held packages:"
    dpkg --get-selections | grep hold
    
    echo "==> Provisioning complete."
  SHELL
end