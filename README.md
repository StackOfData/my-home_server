# my-home_server
This project walks you through all the shell commands needed to deploy a fully functional server on Rocky Linux. It’s designed to help you explore IaaS cloud, monitoring, security, CI/CD, and other topics that might spark your interest.


## Rocky Linux Configuration

### Ethernet Connection

* Activate internet through Ethernet port:

``` bash
> sudo nmcli device connect enp0s37f6
> sudo nmcli con up enp0s37f6
```

### Basic Tools Installation
```bash
> sudo dnf groupinstall "Development Tools" -y
> sudo dnf install kernel-devel kernel-headers gcc make git -i
> sudo dnf install pciutils wget curl net-tools lshw -y
> sudo dnf install epel-release -y
> sudo dnf install dkms -y
> sudo dnf config-manager --set-enabled crb
> sudo dnf install akmods kmodtool -y
```
-------------------

### Hostname Configuration
*In my wonrderfull project, the server will be called "serverchat".*

```bash

