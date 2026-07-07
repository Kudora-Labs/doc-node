# Sentry Node Firewall

This page is for Linux servers only.

## Goal

A sentry node should:

- expose only P2P publicly on `26656`
- keep RPC local for operator checks
- hide the validator’s private address from the public network

## Example nftables Policy

Replace:

- `SSH_PORT`

with your real SSH port.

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
    tcp dport 26656 accept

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

Apply it:

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
sudo systemctl restart nftables
```

Keep RPC local. Do not open `26657`, `1317`, `9090`, `8545`, or `8546` publicly on a sentry.

[➡️ Next: Sentry Node Configuration](./Node-Configuration.md)
