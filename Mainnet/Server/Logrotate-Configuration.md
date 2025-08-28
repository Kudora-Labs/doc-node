## Logrotate Configuration

Your node will produce logs that can grow quickly in size.  
To keep disk usage under control, we use **logrotate** to rotate and compress logs automatically.

### 1. Create the log directory

```bash
mkdir -p /home/ubuntu/infra/logs
````

The log files will be created automatically when your node starts writing logs.

---

### 2. Configure logrotate

Create a new logrotate configuration file:

```bash
sudo nano /etc/logrotate.d/kudora-node
```

Add the following content:

```text
/home/ubuntu/infra/logs/kudora.stdout.log
/home/ubuntu/infra/logs/kudora.stderr.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
```

**Explanation:**

* `daily` → rotate logs every day
* `rotate 7` → keep 7 days of logs
* `compress` → compress old logs
* `missingok` → no error if the log file is missing
* `notifempty` → do not rotate empty logs
* `copytruncate` → truncate the original file after copying

---

### 3. Test the configuration

Check that the logrotate file is valid:

```bash
sudo logrotate -d /etc/logrotate.d/kudora-node
```

[➡️ Here to verify the Sentry Node installation](../Sentry-Node/Verification.md)

[➡️ Here to verify the Validator Node installation](../Validator-Node/Verification.md)