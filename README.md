# my-home_server
This project walks you through the shell commands required to deploy a fully functional server on Rocky Linux. It’s designed to help you explore IaaS cloud infrastructure, monitoring, security, CI/CD, and other related topics that might spark your interest.

----------------------------------------------

## Rocky Linux Configuration

### Ethernet Connection

* Activate the internet connection through the Ethernet port:

``` bash
sudo nmcli device connect enp0s37f6
sudo nmcli con up enp0s37f6
```

### Basic Tools Installation
```bash
sudo dnf groupinstall "Development Tools" -y
sudo dnf install kernel-devel kernel-headers gcc make git -y
sudo dnf install pciutils wget curl net-tools lshw -y
sudo dnf install epel-release -y
sudo dnf install dkms -y
sudo dnf config-manager --set-enabled crb
sudo dnf install akmods kmodtool -y
```

### Hostname Configuration
*In my wonderful project, the server will be called "serverchat".*

```bash
sudo hostnamectl set-hostname <my_server>
sudo nano /etc/hosts 
// Add this in "/etc/hosts" "192.168.1.15 server chat.lan"
```

### Nmtui acitvate
nmtui is useful for configuring network interfaces through a user-friendly interface. However, most of the time we will use nmcli.
```bash
> systemctl start NetworkManager.service
> systemctl enable NetworkManager.service
```

### Set ethernet connection as persistant
```bash
sudo nmcli connection add type ethernet ifname enp0s31f6 con-name ethernet-autoconnect
sudo nmcli connection modify ethernet-autoconnect connection.autoconnect yes
sudo nmcli connection up ethernet-autoconnect
```

------------------------------------

## Firewall

### Temporary solution
Temporary solution to maintain HTTP and HTTPS connections so that the website hosted on the server remains accessible.
```bash
sudo iptables -I INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -L -n --line-numbers
```

### Permanent solution
```bash
sudo dnf install iptables-services -y
sudo iptables-save | sudo tee /etc/sysconfig/iptables
sudo systemctl status iptables
sudo systemctl enable iptables
sudo systemctl start iptables
```

------------------------------------

## Nginx
We gonna begin by checking actual status of Nginx
`sudo systemctl status nginx`

Keep in mind that `/etc/nginx/conf.d` is a repository use to manage multiple configuration, existing trhough multiple files. For exemple: Openstack and Graphana can be put in different files but same directory.

### Firewall for port 9090 and 9091
Preparing ports for using Prometheus on the server
```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" port port=9090 protocol=tcp reject'
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.128.1.0/24" port port=9091
```

### Node-exporter
**Node Exporter** collects metric data for **Prometheus** and runs as a **systemd service**.

`sudo nano /etc/systemd/system/node_exporter.service`
In this file add the following lines
```bash
[Unit]
Description = Node Exporter
After = network.target

[Service]
User = nobody
ExecStart = /opt/node_exporter/node_exporter
# WARNING
# Sometimes you won't find node_exporter in this directory
# You can search the location with: sudo find / -name node_exporter
# In my case it was in /usr/bin/node_exporter

[Install]
WanteBy = default.target
```
After updating the file this following command will reload the new config
```bash
sudo systemctl status node_exporter
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
sudo systemctl status node_exporter
```

Now he have this configuration:
```
Server
------------------|
Prometheus 9090   |----------|------------ /prometheus/
------------------|NGINX 9091|
node_exporter 9100|----------|------------ /node_exporter/
------------------|
```
In the way of making Prometheus accessible from the computer and getting the way through you have to run this command: `sudo nano /etc/systemd/system/prometheus.service`
In this file add the following line: ` --web.external-url="http://serverchat.lan:9091/prometheus`

------------------------------------

## Usefull command

### Firewall
```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --reload
```


