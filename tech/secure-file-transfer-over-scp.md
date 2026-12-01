---
description: SCP-Secure Copy Protocol
---

# Secure File Transfer Over SCP

## Setup Involved

Device A (Host): Ubuntu LTS 26.04

Device B: Ubuntu LTS 24.04

## Background & The Problem

I needed a .ISO file of Ubuntu server LTS 24.04 which are already present on my other device(B). Realising that download from server will take more 1 hour on my  device(A) since my internet download speed is slow right now, I decided to bring my file on the other laptop(B) to device(A). Since to external storage media was not avail at that time I decided to use python http server. I open the server in the directory in which the file was present and started the server using:

```bash
python3 -m http.server 8000
```

At this time, I hadn't configured the firewall settings to allow the TCP connection on port 8000. When I open the link on second device to get the file I was unable to connect as TCP connection rule was not created. After doing some research I got to know about **SCP,** a more robust method to transfer file through ssh. So I  got to know about SCP used the SCP to do it.&#x20;

## Overview

SCP tunnels your data through SSH (Secure Shell), meaning your transfer is fully encrypted and doesn't require exposing your directory tree to the entire local network via an unauthenticated HTTP server.

### 1. Prerequisite

Because SCP relies on SSH, the machine _hosting_ the file must have an SSH server actively running and listening on Port 22.

On the Host Machine: First, ensure the SSH server is installed and running:

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

Next, ensure your firewall (UFW) allows the encrypted SSH traffic:

```bash
sudo ufw allow ssh
```

### 2. The SCP Syntax

The anatomy of an SCP command is straightforward. It operates just like the standard Linux `cp` (copy) command, but it supports network locations: `scp [source] [destination]`

To copy a file _from_ a remote machine _to_ your local machine, the syntax is:&#x20;

```
scp user@remote_ip:/path/to/remote/file /path/to/local/destination
```

### 3. Executing the Transfer

Sit at your second device (the one that needs the ISO) and open the terminal.

You will "pull" the file from the host. Run the following command, making sure to replace `host_username` with the actual login name of your Ubuntu machine:

```
scp <host_username>@<host_ip_address>:[path to file on host device(A)] [local destination path Device(B)]
```

What happens next?

1. It will prompt you with a message about the host's authenticity (an RSA/ED25519 fingerprint). Type `yes` to accept it. This prevents Man-in-the-Middle (MitM) attacks.
2. It will ask for the password of `host_username`. As you type, nothing will show on the screen—this is standard Linux security.
3. The transfer will begin, showing you a progress bar, transfer speed, and ETA.

### 4. Post Hygiene

Once your transfer is complete, if you do not intend to manage that host machine remotely, close the SSH port to minimize your attack surface:

```bash
##revoke firewall rull created earlier
sudo ufw delete allow ssh
##stop the ssh service
sudo systemctl stop ssh
#if you get warning about ssh.socket then run below command
sudo systemctl stop ssh.socket
#disable the on boot
sudo systemctl disable ssh.socket ssh.service
#Verify command
sudo ss -tlnp | grep :22
#If this command returns absolutely nothing, you have successfully secured the machine.
```

