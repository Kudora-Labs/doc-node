# Firewall Configuration

## 1) Install nftables

```bash
sudo apt install nftables -y
````

## 2) Edit configuration file

In the following configuration, ****ALL VARIABLES IN UPPERCASE BETWEEN < > MUST BE REPLACED WITH YOUR OWN VALUES, AND THE < > MUST BE REMOVED.**

```bash
sudo nano /etc/nftables.conf
```

Paste the following configuration:

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {

  chain input {
    type filter hook input priority 0; policy drop;

    ct state established,related                           accept
    ct state invalid                                       drop
    iif lo                                                 accept

    # Allow ICMP (ping, diagnostics)
    ip  protocol icmp   icmp type { echo-request, destination-unreachable, time-exceeded, parameter-problem } accept
    ip6 nexthdr icmpv6 icmpv6 type { echo-request, destination-unreachable, time-exceeded, packet-too-big, parameter-problem } accept

    # SSH
    tcp dport <SSH-PORT> //REPLACE                                           accept

    # Nginx HTTPS reverse proxy
    tcp dport 443 accept

    # P2P
    tcp dport 26656                                                          accept

    log prefix "nft drop: " limit rate 5/second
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

## 3) Test configuration

```bash
nft -c -f /etc/nftables.conf
```

## 4) Apply configuration

```bash
nft -f /etc/nftables.conf
```

## 5) Active nftables

```bash
sudo systemctl enable nftables
```

```bash
sudo systemctl start nftables
```

```bash
sudo systemctl status nftables
```

[➡️ Here to configure the Nginx reverse proxy for a Full Node](./Nginx-Configuration.md)  