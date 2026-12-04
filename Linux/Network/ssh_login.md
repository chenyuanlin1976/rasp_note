# SSH login, keys, and file copy

SSH gives a remote shell on a Linux board (Raspberry Pi, Orange Pi, Jetson, NAS) and encrypts everything sent over the network.
The examples use `pi@raspberrypi.local`; replace the user and host with your own.

## 1. Enable the SSH server

Raspberry Pi OS ships with the SSH server disabled. Enable it in one of these ways:

+ Raspberry Pi Imager: OS customisation > Services > Enable SSH, before writing the card.
+ On the board: `sudo raspi-config` > Interface Options > SSH.
+ From a shell:

```shell
sudo systemctl enable --now ssh       # start now and at every boot
systemctl status ssh                  # check it is active (running)
```

Other distributions name the service `sshd` and may need the `openssh-server` package first.
If a firewall is on, allow TCP port 22 (see [ufw_cmds.md](ufw_cmds.md)).

## 2. Find the board's address

```shell
hostname -I         # on the board: all its IP addresses
ip addr show        # on the board: per interface (details in network_cmds.md)
```

From another machine on the same LAN, `raspberrypi.local` usually works without knowing the IP:
Raspberry Pi OS runs Avahi (mDNS), and the default hostname is `raspberrypi`.
Otherwise, look up the board in the router's DHCP client list.

## 3. Log in

```shell
ssh pi@raspberrypi.local              # user@host
ssh -p 2222 pi@192.168.1.50           # non-default port
ssh pi@raspberrypi.local 'df -h'      # run one command and return
exit                                  # leave the remote shell (or Ctrl+D)
```

+ On the first connection, SSH shows the host key fingerprint and asks `yes/no`. The key is then stored in `~/.ssh/known_hosts`.
+ After reinstalling the board's OS, its host key changes and SSH refuses with `REMOTE HOST IDENTIFICATION HAS CHANGED`.
  If you expected the change, remove the old entry: `ssh-keygen -R raspberrypi.local`.
+ Recent Raspberry Pi OS images have no default `pi`/`raspberry` account (removed in April 2022).
  The user and password are the ones you set in Raspberry Pi Imager or at first boot.
+ Windows 10 and 11 include the OpenSSH client, so the same `ssh` command works in PowerShell.

## 4. Log in with a key instead of a password

```shell
ssh-keygen -t ed25519 -C "laptop"                     # creates ~/.ssh/id_ed25519 (private) and id_ed25519.pub (public)
ssh-copy-id -i ~/.ssh/id_ed25519.pub pi@raspberrypi.local   # appends the public key to ~/.ssh/authorized_keys on the board
ssh pi@raspberrypi.local                              # no password prompt now
```

+ Set a passphrase on the private key, and never copy the private key to another machine. Only the `.pub` file goes to the server.
+ Windows has no `ssh-copy-id`. Append the key from PowerShell instead:
  `type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh pi@raspberrypi.local "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`
+ SSH ignores `authorized_keys` if `~/.ssh` or the file is writable by others. Fix with `chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`.
+ Once key login works, you can disable password login on the server (`PasswordAuthentication no` in `/etc/ssh/sshd_config`, then `sudo systemctl restart ssh`).
  Test the key in a second session before you close the first one.

## 5. Host aliases in `~/.ssh/config`

```text
# ~/.ssh/config
Host pi
    HostName raspberrypi.local
    User pi
    IdentityFile ~/.ssh/id_ed25519

Host nas
    HostName 192.168.1.50
    User nas_user
    Port 2222
```

`ssh pi`, `scp file pi:~/`, `rsync ... pi:~/`, and Git remote URLs such as `nas:/volume1/git/repo.git` all use these settings.

## 6. Copy files with `scp`

```shell
scp srcFile pi@raspberrypi.local:~/folder/dstFile           # local -> remote
scp pi@raspberrypi.local:~/Downloads/srcFile .              # remote -> current local directory
scp -r ./project pi@raspberrypi.local:~/                    # whole directory
scp -P 2222 srcFile pi@192.168.1.50:~/                      # port is -P (uppercase) for scp, -p for ssh
```

In Windows PowerShell, local paths such as `D:\test\file.txt` work the same way.
For large or repeated copies, `rsync` transfers only the changes and can resume; see [rsync_cmds.md](../Files/rsync_cmds.md).

## 7. PuTTY (Windows GUI client)

| Field | Value |
| --- | --- |
| Host Name | `raspberrypi.local` or the IP address |
| Port | `22` |
| Connection type | SSH |
| Login | the user set in Raspberry Pi Imager |

PuTTY uses its own key format (`.ppk`). Convert or create keys with PuTTYgen,
and set the key under Connection > SSH > Auth > Credentials. The built-in `ssh` command (section 3) is usually simpler.

## Related notes

+ [network_cmds.md](network_cmds.md): `ip addr`, `ifconfig`, ARP table
+ [ufw_cmds.md](ufw_cmds.md), [firewall_intro.md](firewall_intro.md): allow port 22
+ [wifi_cmds.md](wifi_cmds.md): bring up Wi-Fi on a headless board before logging in
+ [../Files/rsync_cmds.md](../Files/rsync_cmds.md): copy and sync directories over SSH
+ [openssl_note.md](openssl_note.md): TLS keys and certificates (a different key format and tool)
+ [../../DevTools/git_nas_remote.md](../../DevTools/git_nas_remote.md): push a Git repository to a NAS over SSH

## Reference

+ [Raspberry Pi documentation: Remote access](https://www.raspberrypi.com/documentation/computers/remote-access.html)
+ [OpenSSH manual pages (ssh, scp, ssh-keygen, ssh_config, sshd_config)](https://www.openssh.com/manual.html)
+ [Microsoft: Get started with OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
+ [PuTTY documentation](https://www.chiark.greenend.org.uk/~sgtatham/putty/docs.html)
