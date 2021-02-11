# Aria2c as systemd service:

1. Create the config file `/etc/aria2c.daemon`:
```ini
continue=true
enable-rpc=true
rpc-listen-all=true
console-log-level=warn
log-level=notice
file-allocation=trunc
max-connection-per-server=4
max-concurrent-downloads=4
max-overall-download-limit=0
bt-force-encryption=true
check-integrity=true
enable-dht=true
enable-peer-exchange=true
follow-torrent=true
seed-time=0
min-split-size=25M
log=/var/log/aria2c/aria2c.log
check-certificate=false
save-session=/var/run/aria2c/aria2c.sess
save-session-interval=2
input-file=/var/run/aria2c/aria2c.sess
rpc-save-upload-metadata=true
force-save=true
dht-file-path=/var/run/aria2c/dht.dat
enable-dht6=false
disable-ipv6=true
rpc-secret=yoursecret
```
NOTE: Change `yoursecret` and change it in the ocDownloader admin settings of your Nextcloud

2. Create the required folders and allow `www-data` (web server) user and group to write on them, and fix the permissions:
```bash
mkdir -p /var/run/aria2c /var/log/aria2c
touch /var/run/aria2c/aria2c.sess      #required, otherwise aria2c won't start
chown www-data.www-data -R /var/run/aria2c /var/log/aria2c /etc/aria2c.daemon
chmod 750 /etc/aria2c.daemon
```

3. Create the systemd service on the file `/etc/systemd/system/aria2c.service`
```ini
[Unit]
Description=Aria2c download manager
After=network.target

[Service]
RuntimeDirectory=aria2c
RuntimeDirectoryMode=0755
Type=simple
User=www-data
ExecStartPre=-/bin/touch /var/run/aria2c/aria2c.sess
ExecStart=/usr/bin/aria2c --console-log-level=warn --conf-path=/etc/aria2c.daemon

[Install]
WantedBy=multi-user.target
```

# Start Aria2c daemon
1. Start the daemon
```bash
systemctl start aria2c
```
2. Check that started fine:
```bash
systemctl status aria2c
```

# Enable the daemon autostart:
1. Enable the systemd service
```bash
systemctl enable aria2c
```