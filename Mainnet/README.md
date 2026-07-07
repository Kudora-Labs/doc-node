# Kudora Mainnet Docker Operator Guide

This guide is the current Docker-first runbook for Kudora operators.

Use it if you want to run one of these roles:

- a full node
- a sentry node
- a validator node

## What This Guide Assumes

- you can install Docker and `git`
- you can open a shell on your machine
- you want the Kudora node itself to run in Docker
- you do not want to install local Go, local Cosmos tooling, or a host `kudorad`

## Important Status Gate

Before you start any role, you must validate the official mainnet bundle locally.

The guide does not assume that `kud-network-mainnet` is always aligned with the current Kudora release image.
If the official bundle fails local validation, you must stop and ask Kudora for an updated bundle.

As of `2026-07-07`, the public `kud-network-mainnet` bundle still needs this check because the currently published files can fail the current release baseline validation:

- the published genesis may fail `kudorad genesis validate`
- the published genesis may still contain stale schema fields, for example an obsolete ERC20 `dynamic_precompiles` field
- the published peer files may still be empty

Do not skip the validation step.

## Fixed Runtime Baseline

- Binary: `kudorad`
- App: `kudora`
- Chain ID: `kudora_12000-1`
- EVM chain ID: `120001`
- Expected `eth_chainId`: `0x1d4c1`
- Base denom: `akud`
- Release image tag used by this guide: `kudora/kudorad:v0.1.0-rc.1`

## Navigation

### 1. Host preparation

- [Server Prerequisites](./Server/Prerequisites.md)
- [User And Workspace Setup](./Server/User-Setup.md)
- [Environment Setup](./Server/Environnement-Setup.md)
- [Official Mainnet Bundle Validation](./Server/Scaffold-Node.md)

### 2. Choose your role

- [Full Node](./Full-Node/Node-Configuration.md)
- [Sentry Node](./Sentry-Node/Node-Configuration.md)
- [Validator Node](./Validator-Node/Node-Configuration.md)

### 3. Optional Linux hardening

- [SSH Configuration](./Server/SSH-Configuration.md)
- [Docker Compose With systemd](./Server/Systemctl-Configuration.md)
- [Docker Log Rotation](./Server/Logrotate-Configuration.md)

## Recommended Reading Order

1. [Server Prerequisites](./Server/Prerequisites.md)
2. [User And Workspace Setup](./Server/User-Setup.md)
3. [Environment Setup](./Server/Environnement-Setup.md)
4. [Official Mainnet Bundle Validation](./Server/Scaffold-Node.md)
5. your role page
6. your role verification page

## One Role Per Server

The role pages assume one node role per server.

- A production full node normally lives on its own host.
- A sentry node normally lives on its own host.
- A validator normally lives on its own host and is protected behind sentries.

If you rehearse several roles on one workstation, change the host port mappings to avoid collisions.

## Platform Notes

- Linux is the target platform for long-running mainnet nodes.
- macOS / Unix is fine for rehearsal and operator dry-runs.
- On Apple Silicon, keep `DOCKER_DEFAULT_PLATFORM=linux/amd64` unless Kudora publishes a matching multi-arch image for this release.

[➡️ Start with Server Prerequisites](./Server/Prerequisites.md)
