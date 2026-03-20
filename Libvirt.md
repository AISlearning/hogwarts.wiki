# Setting up the host
* kvm (kernel component)
* **qemu**: facilitates host-vm communication
* **libvirt**: hypervisor functionality (daemon + virsh)
* virt-install(CLI)/virt-manager(GUI)/pyhton3-libvirt(API): interact with libvirt
* virt-viewer: console

[LibvirtHost](https://github.com/user-attachments/assets/342b933d-a5a2-49fe-bc3f-428f60ec9c18)

||Debian-derived (debian, ubuntu, Linux Mint) `apt install`|Red-hat derived (RHEL, Fedora, CentOS, SUSE) `dnf install`|
|---|---|---|
|kvm acceleration|`qemu-kvm`|`qemu-kvm`*|
|libvirt (daemon)**|`libvirt-daemon-system`|`libvirt`<br>* virtqemud<br>* virtinterfaced<br>* virtnetworkd<br>* virtnodevd<br>* virtnwfilterd<br>* virtsecretd<br>* virtstoraged<br>* virtproxyd|
|libvirt (virsh)|`libvirt-clients`|`libvirt-client`|
|virt-install(CLI)|`virtinst`|`virt-install`|
|virt-manager(GUI)|`virt-manager`|`virt-manager`|
|python3-libvirt(API)||`libvirt-python`|
|virt-viewer(console)|`virt-viewer`|`virt-vierwer`|
|!! end with:|`systemctl enable libvirtd`|`for driver in qemu interface network nodev nwfilter secret storage; do systemctl start virt${driver}d{-ro,-admin}.socket; done`|
> *has a dependency on `qemu-img`, that is required also<br>
> ** debian-derived still uses monolithic libvirt, while Red Hat-derived has changed to modular libvirt

!! `virt-host-validate`

## User groups
* libvirt

## Commands
* **virsh**: manage virtual machines
* **virt-install**: create virtual machines
* **virt-viewer**: open console to vm