## Systemctl Configuration

To run your node as a background service and ensure it starts automatically on reboot, we configure **systemd**.

This setup will:  
- Run the node as the dedicated `kudora` user  
- Redirect logs to the files managed by logrotate  
- Automatically restart the node if it crashes  

---

### 1. Create the systemd service file

```bash
sudo nano /etc/systemd/system/kudora-node.service
````

Paste the following content:

```ini
[Unit]
Description=Kudora Node
After=network-online.target

[Service]
User=kudora
WorkingDirectory=/home/kudora/infra
ExecStart=/home/kudora/go/bin/kudorad start --home /home/kudora/.kudora
Restart=always
RestartSec=5
LimitNOFILE=4096
StandardOutput=append:/home/kudora/infra/logs/kudora.stdout.log
StandardError=append:/home/kudora/infra/logs/kudora.stderr.log

[Install]
WantedBy=multi-user.target
```

---

### 2. Reload systemd and enable the service

```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable kudora-node.service
```

---

### 3. Start the service

```bash
sudo systemctl start kudora-node.service
```

---

### 4. Check service status

```bash
sudo systemctl status kudora-node.service
```

This will show logs and confirm if the node is running correctly.

[➡️ Here for Sentry Node log handling](./Logrotate-Configuration)