* kvm (kernel component)
* **qemu**: facilitates host-vm communication
* **libvirt**: hypervisor functionality (daemon + virsh)
* virt-install(CLI)/virt-manager(GUI)/pyhton3-libvirt(API): interact with libvirt
* virt-viewer: console

[LibvirtHost](https://github.com/user-attachments/assets/342b933d-a5a2-49fe-bc3f-428f60ec9c18)

||Debian-derived (debian, ubuntu, Linux Mint)<br> `apt install`|Red-hat derived (RHEL, Fedora, CentOS, SUSE)<br> `dnf install`|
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

# User groups
* libvirt

# Also important to libvirt
* ip route show
* ip addr show
* ip link show
* iptables

# Commands
* **virt-install**: create virtual machines
* **virsh**: manage virtual machines
* **virt-viewer**: open console to vm

## Create a new VM
### Ubuntu
ISO = ./ubuntu-24.04.3-live-server-amd64.iso

`virt-install --name ${name-vm} --memory 4096 --vcpus 2 --disk size=25 --os-variant ubuntu24.04 --network network=default --location ${ISO},kernel=casper/vmlinuz,initrd=casper/initrd --extra-args console=ttyS0 --noautoconsole`
> -- os-variant is required

> --extra-args doesn't work with --cdrom for the iso, so that's why --location is used

> --location needs to have a clear indicator for the location of the kernel and initrd to boot. It's saying: Boot this kernel/initrd from inside the ISO instead of using its bootloader --> kernel=casper/vmlinuz,initrd=casper/initrd

Creating a dual interface vm is difficult to edit, so far I've only figured out how to attach two interfaces to a device during start. After it has started I'm unable to alter it.

`virt-install --name=${name-vm} --memory 4096 --vcpus 2 --disk size=25 --os-variant ubuntu24.04 --network network=default,target.dev=${name-vNIC} --network network=LAN,target.dev=${name-vNIC} --noautoconsole --location ./iso/ubuntu-24.04.2-live-server-amd64.iso,kernel=casper/vmlinuz,initrd=casper/initrd --extra-args console=ttyS0`

### Debian
virt-install --name ${name-vm} --memory 4096 --vcpus 2 --disk size=20 --os-variant debian13 --network network=default --location debian-13.5.0-amd64-netinst.iso --extra-args console=ttyS0 --noautoconsole

## Delete a VM
`virsh destroy ${name-vm}`

`virsh undefine ${name-vm} --remove-all-storage` --> storage is located at: /var/lib/libvirt/images/

## Console to VM
`virsh console ${name-vm}`

## Create a virtual network, bridge/virtual switch included
`virsh net-define vSwitch.xml`
[vSwitch.xml](https://github.com/user-attachments/files/28958876/vSwitch.xml)

A virtual switch (bridge) is part of the virtual network. You can create the bridge with libvirt by including it in the xml file.
`<forward dev='${name-NIC}' mode='nat'/>` or `<forward dev='${name-NIC}' mode='routed'/>`

`<bridge name='${name-vSwitch}' stp='on' delay='0' />`
https://wiki.libvirt.org/VirtualNetworking.html 

or you can use netplan or brctl to create the virtual switch.
in the xml file you define, to let libvirt know there is a bridge but not to manage it:
`<forward mode='bridge'/>`
`<bridge name='${name-vSwitch}'/>`

### brctl
Install bridge-utils to use brctl
`brctl addbr ${name-vSwitch}`
`brctl addif ${name-NIC}`

### Netplan
[netplan_bridge.yaml](https://github.com/user-attachments/files/28958915/netplan_bridge.yaml)
`sudo netplan try netplan_bridge.yaml`

## NAT - Port Forwarding
all incoming traffic to port 2222 are forwarded to this destination address on port 22
`sudo iptables -t nat -A PREROUTING -p tcp --dport 2222 -j DNAT --to-destination ${vm-ipaddress}:22`

Puts the forwarding rule at the top of the forwarding rules, forwarding rules go from top to bottom. Libvirt in its forwarding rules rejects all incoming traffic (it hasn't initiated itself) --> chain LIBVIRT_FWI
`sudo iptables -I FORWARD 1 -p tcp -d ${vm-ipaddress} --dport 22 -j ACCEPT`

`ssh -p 2222 ${username}@${libvirt_host-address}`


