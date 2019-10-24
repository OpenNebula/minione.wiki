Requirements may differ for various types of evaluation environments which you may deploy. In all cases, the provided host should have a fresh default installation of required operating system with latest updates and without any customizations.

## OpenNebula Cluster with a Single KVM Node
[[images/minione-kvm.png]]


For KVM evaluation on a dedicated physical server for both the front-end and one KVM hypervisor node the minimal requirements are:

- x86-64 Intel or AMD processor with **virt. capabilities**
- physical host or virtual machine supporting the nested virtualization
- 4 GiB memory
- 20 GiB free disk space
- operating system: CentOS 7, Debian 9, Ubuntu 16.04 or 18.04

##  OpenNebula Cluster with a Single LXD Node
[[images/minione-lxd.png]]

For LXD evaluation on a dedicated physical server or virtual machine for both the front-end and one LXD hypervisor node the minimal requirements are:

- x86-64 Intel or AMD processor
- physical host or virtual machine
- 4 GiB memory
- 20 GiB free disk space
- operating system: Ubuntu 18.04

## OpenNebula Cluster with a Single KVM Edge Node
[[images/minione-packet.png]]

For Edge evaluation on a dedicated physical server or virtual machine for the front-end and one remote Packet edge physical server for one KVM hypervisor node the minimal requirements are:

- for the frontend
	- x86-64 Intel or AMD processor
	- physical host or virtual machine
	- 4 GiB memory
	- 20 GiB free disk space
	- operating system: CentOS 7, Debian 9, Ubuntu 16.04 or 18.04

- for the hypervisor(s) on Packet
	- Packet API token
	- Packet API project

The deployment process with the [miniONE](https://github.com/OpenNebula/minione) tool is so quick and easy, that you can switch to the new machine at any time your existing one doesn't fit anymore.

**[Next Section »](Download)**
