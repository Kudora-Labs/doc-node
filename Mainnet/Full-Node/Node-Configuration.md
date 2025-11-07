## Full Node Configuration

```bash
nano .kudora/config/config.toml
````

Update the following fields:

```toml
# Enable defines if the API server should be enabled.
enable = true

# Swagger defines if swagger documentation should automatically be registered.
swagger = true

# Enable defines if the gRPC server should be enabled.
enable = true

# GRPCWebEnable defines if the gRPC-web should be enabled.
enable = true

# Enable defines if the JSONRPC server should be enabled.
enable = true
```

```bash
nano .kudora/config/app.toml
````

Update the following fields:

```toml
snapshot-interval = 1000
```

[➡️ Here to configure the Nginx reverse proxy for a Full Node](./Nginx-Configuration.md)