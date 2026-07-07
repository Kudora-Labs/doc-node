# SSH Configuration

This page is for Linux servers only.

If you are rehearsing on macOS, skip this page.

## Recommended Baseline

- keep one existing SSH session open while you test changes
- prefer SSH keys over password login
- change the default SSH port if your security policy requires it
- disable password authentication once key access is confirmed

## Minimal Linux Hardening

Open:

```bash
sudo nano /etc/ssh/sshd_config
```

Recommended settings:

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Then reload SSH:

```bash
sudo systemctl restart ssh
```

Test the new session before closing your original terminal:

```bash
ssh -p 2222 your-user@your-server-ip
```

## Next Step

Continue with the firewall page for your role:

- [Full Node Firewall](../Full-Node/Firewall-Configuration.md)
- [Sentry Node Firewall](../Sentry-Node/Firewall-Configuration.md)
- [Validator Node Firewall](../Validator-Node/Firewall-Configuration.md)
