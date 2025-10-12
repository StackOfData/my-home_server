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
```ini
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

Now we have this configuration:
```
+-----------------------+
|        SERVER         |
|-----------------------|
| Prometheus : 9090     | --> /prometheus/
| NGINX : 9091           |
| Node Exporter : 9100  | --> /node_exporter/
+-----------------------+
```
To make Prometheus accessible from your computer through NGINX, run the following command: `sudo nano /etc/systemd/system/prometheus.service`
In this file add the following line: ` --web.external-url="http://serverchat.lan:9091/prometheus"` in this bloc

```bash
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/ \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries \
  --web.external-url="http://serverchat.lan:9091/prometheus"
```

#### Reflex to learn
When editing NGINX configuration files, it’s important to test the configuration to detect errors early. Use: `sudo nginx -t`

------------------------------------

## Home Web page - HTML

### index.html File
The HTML file can be edited using: `sudo nano /usr/share/nginx/html/index.html`

I encountered some issues with Prometheus due to a broken link.
Adding the following line in index.html fixed the issue for me:**index.html** in `<a href="/prometheus/graph">Prometheus</a>`... Solve the issues.

### NTP installation for clock sync
Before updating anything, check the current system time with: `date`

```bash
sudo dnf install chrony
sudo systemctl enable chronyd
sudo systemctl start chronyd
```
After running these commands, check if the time was updated correctly using: `date`

### Prometheus data limit
Prometheus stores data in two ways. First, it writes metrics as they are collected. Second, it periodically compacts and compresses these metrics, allowing you to retain data over a longer period.

I chose 2 hours for short-term memory. In most cases, this is enough for benchmarking or observing the deployment of a new application.
For long-term storage, I chose 2 days, which is an acceptable average in case of a system crash.

To apply these changes, edit `/etc/systemd/system/prometheus.service` and add:
```ini
--storage.tsdb.retention.time=2d \
--storage.tsdb.max-block-duration=2h
```

### Graphana and reverse proxy
A useful command for debugging Grafana is: `sudo systemctl restart grafana-server`

Now let’s edit the Grafana configuration file:
```bash
sudo nano /etc/grafana/grafana.ini
```
Under the [server] section, update or add the following lines:
```ini
[server]
root_url = http://localhost/grafana
serve_from_sub_path = true
```

### HTTP Configuration Update
We are going to make Nginx (httpd) listen on port 8080.

Edit `/etc/httpd/conf/httpd.conf` to configure http for redirection
```ini
RemoteIPHeader X-Forwarded-For
RemoteIPInternalProxy 127.0.0.1
```

Edit `nginx/conf.d` just under `location`.
```ini
location / {
    proxy_pass http://127.0.0.1:8080; # sometimes it's 8080/httpd/
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}  
```

Test and reload **NGINX**:
```bash
sudo nginx -t
sudo systemctl reload nginx
```

------------------------------------

## Usefull command

### Firewall
```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --reload
```

### Nginx 
* The following command checks if the configuration updates are valid.
```bash
sudo nginx -t
```
* Once the configuration is validated, reload NGINX to apply the changes.
```bash
sudo systemctl reload nginx
```
* Use `sudo systemctl restart nginx` only if you’ve made major configuration changes that require a full restart.

### Partion and disk usage
This can be useful to check how metric data is stored on your system.
```bash
lsblk
```


