# SSH Cheat Sheet

SSH (Secure Shell) is a secure protocol used to:

- Connect to remote systems
- Execute commands remotely
- Transfer files securely
- Create network tunnels and forwarding connections

The default SSH port is `22`.

## Basic SSH Connections

### Connect to a Remote Linux Server

```bash
ssh username@ipaddress
```

```bash
ssh ubuntu@192.168.1.10
```

### Connect Using a Custom Port

```bash
ssh -p 2222 username@ipaddress
```

```bash
ssh -p 2222 admin@10.0.0.5
```

### Connect Using a Private Key

```bash
ssh -i mykey.pem username@ipaddress
```

```bash
ssh -i serverkey.pem ubuntu@192.168.1.10
```

### Run a Command Without Opening an Interactive Shell

```bash
ssh user@host "command"
ssh ubuntu@192.168.1.10 "uptime"
```

> **Question 1:** Which SSH option specifies a custom TCP port?

## SCP File Transfers

SCP (Secure Copy) transfers files over an encrypted SSH connection.

### Copy a Local File to a Remote Server

```bash
scp file.txt username@ip:/remote/path
scp notes.txt ubuntu@192.168.1.10:/home/ubuntu/
```

### Copy a Remote File to the Local Machine

```bash
scp username@ip:/remote/file.txt .
scp ubuntu@192.168.1.10:/home/ubuntu/log.txt .
```

Here, `.` means the current local directory.

### Copy a Folder

```bash
# Local folder to remote server
scp -r MyFolder username@ip:/remote/path
scp -r Project ubuntu@192.168.1.10:/home/ubuntu/

# Remote folder to local machine
scp -r username@ip:/remote/folder .
scp -r ubuntu@192.168.1.10:/var/logs .
```

### Use SCP with a Custom Port

```bash
scp -P 2222 file.txt user@host:/path
```

SSH uses lowercase `-p`, while SCP uses uppercase `-P`.

### Copy a File Between Two Remote Systems

```bash
scp user1@host1:/file user2@host2:/path
scp admin@10.0.0.1:/backup.zip admin@10.0.0.2:/backups/
```

> **Question 2:** Why does SCP use `-P` for a port while SSH uses `-p`?

## SSH Key Authentication

### Generate an RSA Key Pair

```bash
ssh-keygen
```

### Generate a Specific Key File

```bash
ssh-keygen -t rsa -b 4096 -f mykey
```

This creates:

- `mykey` - Private key
- `mykey.pub` - Public key

Keep the private key secret. The public key can be shared with servers.

### Copy the Public Key to a Server

```bash
ssh-copy-id username@ip
ssh-copy-id ubuntu@192.168.1.10
```

After copying the public key, password login is usually not required.

> **Question 3:** Which key is added to a server for public-key authentication?

## SSH Client Configuration

The SSH client configuration file is:

```text
~/.ssh/config
```

Example:

```sshconfig
Host myserver
    HostName 192.168.1.10
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/mykey
```

Then connect with:

```bash
ssh myserver
```

## Managing the SSH Service

### Check SSH Status

```bash
sudo systemctl status ssh
```

```bash
sudo service ssh status
```

### Start the SSH Service

```bash
sudo systemctl start ssh
```

### Enable SSH at Boot

```bash
sudo systemctl enable ssh
```

### Restart the SSH Service

```bash
sudo systemctl restart ssh
```

## Common SSH Options

| Option | Description |
|---|---|
| `-p` | Select the remote SSH port |
| `-i` | Select an identity/private key |
| `-v` | Enable verbose output |
| `-X` | Enable X11 forwarding |
| `-L` | Create local port forwarding |
| `-R` | Create remote port forwarding |
| `-D` | Create a dynamic SOCKS proxy |

## SSH Debugging

### Enable Verbose Output

```bash
ssh -v user@host
ssh -vvv user@host
```

Use progressively more verbose modes to troubleshoot authentication,
handshakes, host-key checks, and forwarding.

> **Question 4:** Which option provides the most SSH debugging detail:
> `-v` or `-vvv`?

## Port Forwarding

### Local Port Forwarding

Forward a local port to a service accessible from the SSH server:

```bash
ssh -L 8080:localhost:80 user@host
```

Then open:

```text
http://localhost:8080
```

This connects to port `80` on the SSH server.

### Remote Port Forwarding

Expose a local service on a port available through the SSH server:

```bash
ssh -R 9090:localhost:80 user@host
```

### Dynamic SOCKS Proxy

```bash
ssh -D 1080 user@host
```

This creates a SOCKS proxy on local port `1080`.

> **Question 5:** What is the difference between local and remote port
> forwarding?

## Remote Commands and Interactive Shells

### Execute Multiple Commands

```bash
ssh user@host "cd /app && ls && pwd"
```

### Open an Interactive Shell

```bash
ssh user@host
```

Exit the remote shell:

```bash
exit
```

## Common Linux Remote Commands

| Purpose | Command |
|---|---|
| Display the current user | `whoami` |
| Display network addresses | `ip addr` or `ifconfig` |
| Display disk usage | `df -h` |
| Display memory usage | `free -h` |
| Display running processes | `top` or `htop` |

## SFTP

SFTP provides interactive, encrypted file transfer.

```bash
sftp user@host
```

Commands inside the SFTP session:

| Command | Purpose |
|---|---|
| `put file.txt` | Upload a local file |
| `get remote.txt` | Download a remote file |
| `ls` | List remote files |
| `pwd` | Print the remote directory |
| `exit` | Close the session |

## SSH Known Hosts

The SSH client stores trusted server fingerprints in:

```text
~/.ssh/known_hosts
```

### Remove an Old Host Entry

```bash
ssh-keygen -R hostname
ssh-keygen -R 192.168.1.10
```

> **Question 6:** Why might a host key verification warning appear after a
> server is rebuilt?

## SSH Agent

### Start the Agent

```bash
eval "$(ssh-agent -s)"
```

### Add a Key

```bash
ssh-add mykey
```

### List Loaded Keys

```bash
ssh-add -l
```

## Windows SSH

Windows 10 and Windows 11 include an OpenSSH client.

```powershell
ssh
```

### PowerShell SSH Example

```powershell
ssh user@192.168.1.10
```

### PowerShell SCP Example

```powershell
scp file.txt user@192.168.1.10:/home/user/
```

## Common SSH Errors

### Permission Denied

Typical causes:

- Wrong password
- Wrong key
- Wrong username
- Incorrect private-key permissions

Fix private-key permissions:

```bash
chmod 600 ~/.ssh/id_rsa
```

### Connection Refused

Typical causes:

- SSH service is not running
- A firewall is blocking SSH
- The client is using the wrong port

### Host Key Verification Failed

Remove an outdated host fingerprint:

```bash
ssh-keygen -R hostname
```

> **Question 7:** What permissions should usually be set on a private SSH key?

## Testing SSH Connectivity

### Linux

```bash
nc -zv 192.168.1.10 22
```

### PowerShell

```powershell
Test-NetConnection 192.168.1.10 -Port 22
```

## SSH Security Best Practices

- Disable direct root login.
- Prefer key-based authentication.
- Disable password authentication when appropriate.
- Protect private keys with strong passphrases.
- Change the default port only as an additional measure, not a substitute for
  other security controls.
- Restrict SSH access with firewall rules.
- Keep OpenSSH and the server OS updated.
- Limit administrative access to required users and networks.

> **Question 8:** Why is changing the SSH port not a complete security
> solution?

## Important SSH Files

| File | Purpose |
|---|---|
| `~/.ssh/id_rsa` | Private key |
| `~/.ssh/id_rsa.pub` | Public key |
| `~/.ssh/authorized_keys` | Public keys allowed to authenticate to the account |
| `~/.ssh/known_hosts` | Fingerprints of previously trusted servers |
| `~/.ssh/config` | SSH client configuration |

## Useful One-Liners

### Download a File

```bash
scp user@host:/file .
```

### Upload a File

```bash
scp file user@host:/path
```

### Reboot a Remote Server

```bash
ssh user@host "sudo reboot"
```

### Check Remote Uptime

```bash
ssh user@host "uptime"
```

## Real-World Examples

### Connect to a Linux Virtual Machine

```bash
ssh ubuntu@10.0.0.5
```

### Upload Build Artifacts

```bash
scp app.zip ubuntu@10.0.0.5:/deployments/
```

### Pull Remote Logs

```bash
scp ubuntu@10.0.0.5:/var/log/app.log .
```

### Restart a Remote Service

```bash
ssh ubuntu@10.0.0.5 "sudo systemctl restart nginx"
```

## Summary

SSH is mainly used for:

- Remote server management
- Secure file transfer
- Automation
- DevOps
- Remote debugging
- Network tunneling
- Secure administration

| Tool | Purpose |
|---|---|
| `ssh` | Remote shell and command execution |
| `scp` | Secure file copy |
| `sftp` | Interactive file transfer |
| `ssh-keygen` | Generate and manage SSH keys |
| `ssh-agent` | Manage loaded private keys |
