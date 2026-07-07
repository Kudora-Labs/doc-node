# Validator Firewall

This page is for Linux servers only.

## Goal

A validator should not behave like a public full node.

Recommended model:

- SSH is allowed
- P2P `26656` is allowed only from sentry private IPs or a VPN/private subnet
- public RPC, REST, gRPC, and EVM endpoints stay disabled or localhost-only

## Example nftables Policy

Replace:

- `SSH_PORT`
- `SENTRY_CIDR`

Example:

- `SENTRY_CIDR=10.0.0.0/24`

```bash
sudo nano /etc/nftables.conf
```

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;

    ct state established,related accept
    ct state invalid drop
    iif lo accept

    ip protocol icmp accept
    ip6 nexthdr icmpv6 accept

    tcp dport SSH_PORT accept
    ip saddr SENTRY_CIDR tcp dport 26656 accept

    counter drop
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
  }

  chain output {
    type filter hook output priority 0; policy accept;
  }
}
```

Apply:

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
sudo systemctl restart nftables
```

If you expose validator P2P publicly to the internet, you lose most of the sentry protection model.

[➡️ Next: Validator Configuration](./Node-Configuration.md)
