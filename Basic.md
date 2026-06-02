# Shells
## Open and jump between shells
Press ctrl + Alt + [F1 - F8]
> every F... is its own shell

# User and File Permissions
## File locations
|||
|---|---|
|/etc/shadow|

# Drivers
Drivers are usually handled automatically by udev. Even though to check if all loaded correctly check with:
- lspci -k
- lsusb -v
- lsblk
- lsmod/ modinfo e1000e
- dmesg | grep -i USB

# Network
Netplan is the overarching managing tool for network. It can either manage Networkmanager (nmcli) or systemd-network (seen often as networkd), these daemons take care of networks in various distributions
Important commands to know
- ip addr
- netplan status -a
- netplan try
- netplan get
[50-cloud-init.yaml](https://github.com/user-attachments/files/28516816/50-cloud-init.yaml)

With netplan you can set the interface name also: [50-cloud-init.yaml](https://github.com/user-attachments/files/28516816/50-cloud-init.yaml)
its important to include the macaddress to the netplan config, since its required for set-name