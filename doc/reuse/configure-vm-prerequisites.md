## Prerequisites

Ensure the following prerequisites are satisfied.

:::{note}
**No spare hardware? Practise in a virtual machine.**

Set one up with [Trying Netplan in a virtual machine](netplan-tutorial.md#trying-netplan-in-a-virtual-machine), then change a few things as you work through this guide:

* The network cards in your VM have names like `enp6s0`, not `eno1`. Run `ip -br link` and use the names you see.
* A VM built from a cloud image has `50-cloud-init.yaml` instead of `00-installer-config.yaml`. Create your own file, for example `/etc/netplan/60-lab.yaml`, and run `chmod 600` on it.
* Install KVM and libvirt inside the VM.
* If `sysctl` says `/proc/sys/net/bridge` doesn't exist, load the module first with `sudo modprobe br_netfilter`.
* The guide expects a router at 192.168.150.254, and a VM doesn't come with one. On the machine that hosts the VM, you can give the LXD network that address with `lxc network set netplanbr0 ipv4.address 192.168.150.254/24`.

A VM is a good way to try out the Netplan configuration. Routing between VLANs and a working 802.3ad bond need a router and a switch that support them, so a basic VM setup can't fully test those parts.
:::
