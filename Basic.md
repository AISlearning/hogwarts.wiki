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

With netplan you can set the interface name also: 
`
network:
  version: 2
  renderer: networkd
  ethernets:
    eth_wan0:
      match:
        macaddress: aa:bb:cc:00:11:22
      dhcp4: true
      set-name: WAN
    eth_lan0:
      match:
        macaddress: 11:22:33:aa:bb:cc
      addresses:
        - 10.10.10.55/24
      routes:
        - to: default
          via: 10.10.10.1
      set-name: LAN
`
its important to include the macaddress to the netplan config, since its required for set-name