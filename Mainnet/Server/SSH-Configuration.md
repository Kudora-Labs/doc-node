## SSH Configuration

By default, SSH runs on **port 22**.
Since this is well-known, attackers often target port 22 with automated brute-force attempts.

Changing the SSH port reduces noise from automated scans and is considered a **security best practice**.

### 1. Open the SSH configuration file

```bash
sudo nano /etc/ssh/sshd_config
```

### 2. Locate the Port directive

Find the line that looks like this:

```ini
#Port 22
```

Uncomment it (remove the `#`) and replace **22** with a custom port number.

Choose a port between `1024–65535` that is **not already in use**.

### 3. Restart SSH service

**Always keep your original SSH session open until you confirm the new connection works, otherwise you may lock yourself out.**

Reload the SSH daemon to apply the changes:

```bash
sudo systemctl restart ssh
```

## 4. Test the new connection

In a **new terminal window**, test your SSH connection with the new port:

```bash
ssh -p 2222 user@your_server_ip
```
[➡️ Here to configure the firewall for a Full Node](../Full-Node/Firewall-Configuration.md)   
[➡️ Here to configure the firewall for a Sentry Node](../Sentry-Node/Firewall-Configuration.md)  
[➡️ Here to configure the firewall for a Validator Node](../Validator-Node/Firewall-Configuration.md)  