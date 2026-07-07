# Full Node Firewall

This page is for Linux servers only.

If you are rehearsing on macOS, skip the firewall layer and keep the full node local.

## Goal

A public full node usually exposes:

- SSH
- P2P on `26656`
- optional HTTPS on `443` if you publish RPC or EVM behind a reverse proxy

The raw node APIs should stay bound to `127.0.0.1` on the host and be published only through a reverse proxy if you really need public access.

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
    tcp dport 443 accept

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

Then validate and apply:

```bash
sudo nft -c -f /etc/nftables.conf
sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
sudo systemctl restart nftables
```

## Notes

- Do not open `26657`, `1317`, `9090`, `8545`, or `8546` directly to the internet unless you have a specific reason and an access-control plan.
- The full node compose file in this guide binds those APIs to `127.0.0.1` by default.

[➡️ Next: Full Node Configuration](./Node-Configuration.md)
