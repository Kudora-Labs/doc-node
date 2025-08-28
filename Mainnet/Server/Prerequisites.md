## Prerequisites

This script will download the Kudora binary, make it executable, move it into `/usr/local/bin`, and check the installation.

```bash
curl -L -o kudora.tar.gz https://github.com/Kudora-Labs/kudora/releases/download/v1.0.0/kudorad_Linux_x86_64.tar.gz
tar -xvzf kudora.tar.gz
chmod +x kudorad
sudo mv kudorad /usr/local/bin/
which kudorad
kudorad version
````
[➡️ Here to configure your SSH port](./SSH-Configuration.md)