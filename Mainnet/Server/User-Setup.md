## User Setup

Now that the Kudora application is installed and verified, we will create a dedicated Linux user and directory for running the node, following best practices.

```bash
sudo useradd -m -s /bin/bash kudora
sudo mkdir -p /kudora
sudo chown -R kudora:kudora /kudora
cd /kudora
````

[➡️ Here for Setup the Environnement](./Environnement-Setup.md)