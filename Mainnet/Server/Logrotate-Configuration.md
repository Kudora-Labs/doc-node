# Docker Log Rotation

Kudora runs in Docker in this guide, so the first log rotation layer should be Docker itself.

## Recommended Compose Logging Block

Add this block to the service in your `docker-compose.yml`:

```yaml
logging:
  driver: json-file
  options:
    max-size: "50m"
    max-file: "7"
```

This is already included in the role examples in this guide.

## Useful Commands

Show recent logs:

```bash
docker compose logs --tail 100
```

Follow logs live:

```bash
docker compose logs -f
```

## Optional Host-Level Rotation

If your security policy requires host-managed log retention as well, keep Docker log files under normal Docker storage and rotate them through the Docker daemon policy.

Do not redirect the node back to host-managed raw text files unless you have a specific operational reason.

[➡️ Back To Mainnet Start](../README.md)
