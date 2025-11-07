## Systemctl Configuration

To run your node as a background service and ensure it starts automatically on reboot, we configure **systemd**.

This setup will:  
- Run the node as the dedicated `kudora` user  
- Redirect logs to the files managed by logrotate  
- Automatically restart the node if it crashes  

### 1. Create the systemd service file

```bash
nano /etc/systemd/system/kudora-node.service
````

Paste the following content:

```ini
[Unit]
Description=Kudora Node
After=network-online.target

[Service]
User=kudora
WorkingDirectory=/home/kudora/infra
ExecStart=/usr/local/bin/kudorad start --home /home/kudora/.kudora
Restart=always
RestartSec=5
LimitNOFILE=4096
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

### 2. Reload systemd and enable the service

```bash
systemctl daemon-reexec
systemctl daemon-reload
systemctl enable kudora-node.service
```

### 3. Start the service

```bash
systemctl start kudora-node.service
```

### 4. Check service status

```bash
systemctl status kudora-node.service
```

This will show logs and confirm if the node is running correctly.

[➡️ Here to verify the Sentry Node installation](../Sentry-Node/Verification.md)

[➡️ Here to verify the Validator Node installation](../Validator-Node/Verification.md)