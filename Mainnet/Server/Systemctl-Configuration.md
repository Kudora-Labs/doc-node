# Docker Compose With systemd

This page is optional and Linux-only.

Use it if you want the server to start your Dockerized node automatically on boot.

The node itself still runs in Docker.
`systemd` only supervises `docker compose up -d`.

## 1. Pick The Role Directory

Examples:

- full node: `${HOME}/kudora-mainnet/full-node`
- sentry node: `${HOME}/kudora-mainnet/sentry-node`
- validator node: `${HOME}/kudora-mainnet/validator-node`

In the commands below, replace:

```text
YOUR_ROLE_DIRECTORY
```

with the real absolute path.

## 2. Create The Unit File

```bash
sudo nano /etc/systemd/system/kudora-node.service
```

Paste:

```ini
[Unit]
Description=Kudora Docker Node
Requires=docker.service
After=docker.service network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=YOUR_ROLE_DIRECTORY
ExecStart=/usr/bin/docker compose up -d
ExecStop=/usr/bin/docker compose down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

## 3. Enable The Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable kudora-node.service
sudo systemctl start kudora-node.service
sudo systemctl status kudora-node.service
```

## Notes

- keep the compose file in the role directory
- keep the node state in the named Docker volume created by the role page
- do not use this page until the role compose file is already working by hand

[➡️ Next: Docker Log Rotation](./Logrotate-Configuration.md)
