# Installation
`sudo apt update`

`sudo apt upgrade`

#ansible from the default apt repository is out of date, same for debian. So below 2 commands are debian and ubuntu only.
```
sudo apt install software-properties-common # Installed by default
sudo add-apt-repository --yes --update ppa:ansible/ansible 
```

`sudo apt install python3`

`sudo apt install ansible`

## User-only install
`python3 -m pip install --user ansible`
--user installs are self-contained in ~/.local

To not build upon the system-wide python install, you use virtual environments.
https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/

## Check
`py --version`

`ansible --version`

# ansible.cfg
Precedence order of the config file:
1. ANSIBLE_CONFIG (environment variable if set): export ANSIBLE_CONFIG="/...."
1. ansible.cfg (in the current directory)
1. ~/.ansible.cfg (in the home directory)
1. /etc/ansible/ansible.cfg

These are the sections
[defaults]
[privilege_escalation]
[persistent_connection]
[connection]
[colors]
[selinux]
[diff]
[galaxy]
[inventory]
[netconf_connection]
[paramiko_connection]
[jinja2]
[tags]








