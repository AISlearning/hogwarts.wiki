# Create a new VM
## Ubuntu
`virt-install --name ubuntu --memory 4096 --vcpus 2 --disk size=25 --os-variant ubuntu24.04 --network default --graphics none --console pty,target_type=serial --extra-args="console=ttyS0,115200n8 --- console=ttyS0,115200n8" --location ${ISO-path},kernel=casper/vmlinuz,initrd=casper/initrd`
> -- os-variant is required
> --console with extra-args doesn't work with --cdrom for the iso, so that's why --location is used
> --location needs to have a clear indicator for the location of the kernel and initrd to boot, otherwise you won't get output in your console

# Console to VM
`virsh console ${name-vm}`

# Delete a VM
`virsh destroy ${name-vm}
virsh undefine ${name-vm} --remove-all-storage`


