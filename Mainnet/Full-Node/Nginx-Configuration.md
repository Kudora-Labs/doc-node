## Nginx Configuration

To expose your node’s APIs securely over HTTPS. 

This configuration works for IPv4. If your SSL certificate is managed via Let’s Encrypt DNS-01, port 80 is not required for renewal.

In the following configuration, ****ALL VARIABLES IN UPPERCASE BETWEEN < > MUST BE REPLACED WITH YOUR OWN VALUES, AND THE < > MUST BE REMOVED.**

Paste the following configuration into your Nginx configuration (e.g., `/etc/nginx/sites-available/DOMAIN.conf`).

```nginx
limit_req_zone $binary_remote_addr zone=apilimit:20m rate=100r/s;

# ========== RPC (TENDERMINT RPC) ==========
server {
    listen 443 ssl http2;
    server_name <RPC.DOMAIN.COM>; # REPLACE

    include snippets/<SSL-CONFIG-FILE>.conf; # REPLACE

    location / {
        proxy_pass http://127.0.0.1:26657;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=30 nodelay;
        proxy_read_timeout 60;
    }
}

# ========== JSON-RPC (EVM HTTP) ==========
server {
    listen 443 ssl http2;
    server_name <EVM.DOMAIN.COM>; # REPLACE

    include snippets/<SSL-CONFIG-FILE>.conf; # REPLACE

    location / {
        proxy_pass http://127.0.0.1:8545;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=500;
        proxy_read_timeout 60;
    }
}

# ========== JSON-RPC (EVM WEBSOCKET) ==========
server {
    listen 443 ssl http2;
    server_name <WEBSOCKET.DOMAIN.COM>; # REPLACE

    include snippets/<SSL-CONFIG-FILE>.conf; # REPLACE

    location / {
        proxy_pass http://127.0.0.1:8546;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=10 nodelay;
        proxy_read_timeout 60;
    }
}

# ========== LCD (REST API) ==========
server {
    listen 443 ssl http2;
    server_name <LCD.DOMAIN.COM>; # REPLACE

    include snippets/<SSL-CONFIG-FILE>.conf; # REPLACE

    location / {
        proxy_pass http://127.0.0.1:1317;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        limit_req zone=apilimit burst=20 nodelay;
        proxy_read_timeout 60;
        client_max_body_size 2M;

        add_header Access-Control-Allow-Origin "*" always;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;

        if ($request_method = OPTIONS) {
            return 204;
        }
    }
}

# ========== gRPC ==========
server {
    listen 443 ssl http2;
    server_name <GRPC.DOMAIN.COM>; # REPLACE

    include snippets/<SSL-CONFIG-FILE>.conf; # REPLACE

    location / {
        grpc_pass grpc://127.0.0.1:9090;
        grpc_set_header Host $host;
        limit_req zone=apilimit burst=10 nodelay;
        grpc_read_timeout 60s;
        client_max_body_size 2M;
    }
}
````

### 1. Setup Environment

```bash
export DOMAIN="YOUR-DOMAIN-NAME"
````

### 2. Test the Nginx configuration for syntax errors

```bash
sudo nginx -t -c /etc/nginx/sites-available/$DOMAIN.conf
```

### 3. Create a symlink to enable the site

```bash
sudo ln -s /etc/nginx/sites-available/$DOMAIN.conf /etc/nginx/sites-enabled/
```

### 4. Reload Nginx to apply the changes

```bash
sudo systemctl reload nginx
```

### 5. Verify Nginx

```bash
sudo systemctl status nginx
```

[➡️ Here for log handling](../Server/Logging-Configuration.md)