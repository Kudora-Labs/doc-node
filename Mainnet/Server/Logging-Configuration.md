## Logging & Retention

Your node writes all logs to **systemd-journald**.

Rotation and retention are handled natively by journald.

```bash
mkdir -p /etc/systemd/journald.conf.d
nano /etc/systemd/journald.conf.d/99-kudora-retention.conf
```

Paste:

```ini
[Journal]
Storage=persistent
SystemMaxUse=1G
SystemMaxFileSize=100M
MaxRetentionSec=7day
```

Apply:

```bash
systemctl restart systemd-journald
```

**Explanation:**

* `Storage=persistent` → keeps logs across reboots.
* `SystemMaxUse=1G` → total disk budget for all system logs.
* `SystemMaxFileSize=100M` → max size per journal file.
* `MaxRetentionSec=7day` → optional time-based retention cap.

[➡️ Here to start the Node](../Server/Systemctl-Configuration.md)