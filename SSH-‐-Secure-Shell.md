# Overview 
* OpenSSH: core files for server and/or client
* **OpenSSH-server**: accept secure access from remote machines
* **OpenSSH-client**: initiate secure access to remote machines

|Packages|Debian-derived (debian, ubuntu, Linux Mint) <br> `apt install`|Red Hat-derived (RHEL ,Fedora ,CentOS ,SUSE) <br> `dnf install`|
|---|---|---|
|metapackage|`ssh`|-|
|OpenSSH-server (sshd, sftp-server)|`openssh-server`*|`openssh-server`*|
|OpenSSH-client (remote operations commands (sftp, ssh, scp) & <br> Key management commands (ssh-keygen, ssh-add, etc)|`openssh-client`|`openssh-client`|
> *depends on `openssh-sftp-server` package

# OpenSSH-server 
## File locations
* _/etc/ssh/sshd_config_ <-config
* _~/.ssh/authorized_keys_ <-permitted clients through SSH-keys

## Server operations
* `systemctl status sshd`
* `systemctl enable sshd`
* `systemctl start sshd`

||Debian-derived (debian, ubuntu, Linux Mint)|Red Hat-derived (RHEL ,Fedora ,CentOS ,SUSE)|
|---|---|---|
||`systemctl restart sshd`|`systemctl reload sshd`|
|Update firewall*|`ufw allow 22/tcp`|`firewall-cmd --add-port 22/tcp`<br>`firewall-cmd --runtime-to-permanent`
|Update SELinux|-|`semanage port -a -t ssh_port_t -p tcp 22`|
> *Red hat-derived use firewalld, instead of ufw by debian-derived

# OpenSSH-client 
## File locations
!-> _~/.ssh_
|File location|Description|
|---|---|
|_~/.ssh/known_hosts_|Any later attempts by a user to contact the server are authenticated using the stored key in the _known_hosts_ file.<br>->If the server should change its key, attempts to ssh to that system result in a refused connection and dire warnings.<br>->If the key has indeed changed, to be able to ssh to that address again, **remove the host's key** (the whole line) **from your _known_hosts_ file**.|
|_~/.shh/config_|client config, specific to the user|
|_/etc/ssh/ssh_config_|client config, for all users on the server|

### Authentication methods
* username/password
* SSH-keys (generated on client)

||Commands are executed on client|
|---|---|
|1. Generate public(_id_rsa.pub_)/private(_id_rsa_) keypair on client|`ssh-keygen -t ecdsa`|
|2. Add public key to _~/.ssh/authorized_keys_ on server|`ssh-copy-id -i ~/.ssh/id_rsa.pub ${username}@${ip address OR FQDN}`|
|3. Restrict permissions to your private SSH key*|`chmod 600 ~/.ssh/id_rsa`|

> *`chmod 700 ~/.ssh`

### Commands
* **ssh**: remote execution
* **scp**: copying files between systems
* **sftp**: interactive FTP over SSH --> `openssh-sftp-server` needs to be installed on server

<img width="920" height="694" alt="image" src="https://github.com/user-attachments/assets/4e226ed2-161e-479a-ad8a-d4b683bd787c" />


