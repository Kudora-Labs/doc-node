# Full Node Nginx Reverse Proxy

This page is optional.

Use it only if you want to publish selected APIs from your full node over HTTPS.

The recommended order is:

1. get the Docker full node working locally
2. keep node APIs bound to `127.0.0.1`
3. publish only the endpoints you really need through Nginx

## Local Ports Expected By This Guide

The full node compose example maps:

- `127.0.0.1:26657` to CometBFT RPC
- `127.0.0.1:1317` to REST
- `127.0.0.1:9090` to gRPC
- `127.0.0.1:8545` to EVM JSON-RPC
- `127.0.0.1:8546` to EVM WebSocket

## Example Nginx Blocks

Replace:

- `RPC.DOMAIN.EXAMPLE`
- `REST.DOMAIN.EXAMPLE`
- `EVM.DOMAIN.EXAMPLE`
- `WSS.DOMAIN.EXAMPLE`
- `SSL_SNIPPET.conf`

```nginx
limit_req_zone $binary_remote_addr zone=apilimit:20m rate=100r/s;

server {
    listen 443 ssl http2;
    server_name RPC.DOMAIN.EXAMPLE;

    include snippets/SSL_SNIPPET.conf;

    location / {
        proxy_pass http://127.0.0.1:26657;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=30 nodelay;
        proxy_read_timeout 60;
    }
}

server {
    listen 443 ssl http2;
    server_name REST.DOMAIN.EXAMPLE;

    include snippets/SSL_SNIPPET.conf;

    location / {
        proxy_pass http://127.0.0.1:1317;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=20 nodelay;
        proxy_read_timeout 60;
        client_max_body_size 2M;
    }
}

server {
    listen 443 ssl http2;
    server_name EVM.DOMAIN.EXAMPLE;

    include snippets/SSL_SNIPPET.conf;

    location / {
        proxy_pass http://127.0.0.1:8545;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=200;
        proxy_read_timeout 60;
    }
}

server {
    listen 443 ssl http2;
    server_name WSS.DOMAIN.EXAMPLE;

    include snippets/SSL_SNIPPET.conf;

    location / {
        proxy_pass http://127.0.0.1:8546;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 60;
    }
}
```

Test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

If this is your first operator run, skip this page and finish the full-node verification first.

[➡️ Next: Full Node Verification](./Verification.md)
