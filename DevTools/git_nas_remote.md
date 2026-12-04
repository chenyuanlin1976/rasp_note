# Push a Git repository to a NAS over SSH

A NAS with SSH and Git can host a private remote. Create a **bare repository** on it
(a repository with no working tree, meant only to receive pushes), point a local remote at it, and push over SSH.

```text
local repo  --- git push (SSH, port 22) --->  NAS: /volume1/git/my-project.git  (bare)
```

Placeholders used below: `nas_user`, `nas_ip` (or hostname), and `/volume1/git` as the repository folder.
Synology volumes are mounted at `/volume1`, `/volume2`, ...; other NAS systems use different paths.

## 1. Enable SSH on the NAS

In the NAS web interface, turn on the SSH service and note the port (default `22`):

| NAS | Setting |
| --- | --- |
| Synology DSM | Control Panel > Terminal & SNMP > Enable SSH service |
| QNAP QTS | Control Panel > Network & File Services > Telnet/SSH |

Check: the setting saves without errors.

Git itself must also be installed on the NAS, because a push runs `git-receive-pack` on the NAS side.
On Synology, install the **Git Server** package and allow your user in it.
Check: `ssh nas_user@nas_ip git --version` prints a version.

## 2. Log in over SSH

```shell
ssh nas_user@nas_ip                 # default port 22
ssh -p 2222 nas_user@nas_ip         # custom port
```

+ On the first connection, SSH shows the host key fingerprint and asks `yes/no`. Answer `yes` only if you trust the host; the key is saved in `~/.ssh/known_hosts`.
+ Enter the NAS account password (nothing is echoed), or let your SSH key log you in. Key setup with `ssh-keygen` and `ssh-copy-id` is in [ssh_login.md](../Linux/Network/ssh_login.md).
+ Check: the prompt shows the NAS user and hostname, e.g. `nas_user@NAS:~$`.

A host alias in `~/.ssh/config` keeps the port and user out of every command and remote URL:

```text
# ~/.ssh/config
Host nas
    HostName 192.168.1.50
    User nas_user
    Port 2222
```

Then `ssh nas` logs in, and `nas:/volume1/git/my-project.git` works as a remote URL.

## 3. Create a bare repository on the NAS

In the NAS SSH shell:

```shell
mkdir -p /volume1/git/my-project.git
cd /volume1/git/my-project.git
git init --bare --initial-branch=main      # Git 2.28+; older Git: see below
```

+ `--initial-branch` sets the bare repository's `HEAD` to `main`. Without it, `HEAD` points to `master`
  (or `init.defaultBranch`). If that branch is never pushed, a later `git clone` warns that the remote HEAD refers to a nonexistent ref
  and checks out nothing. With older Git, fix it after creation: `git symbolic-ref HEAD refs/heads/main`.
+ Check: `ls /volume1/git/my-project.git` shows `HEAD`, `config`, `objects/`, and `refs/`.

The SSH user needs write access to the whole repository directory:

```shell
ls -ld /volume1/git/my-project.git                          # owner and rwx bits
sudo chown -R nas_user:users /volume1/git/my-project.git    # only if another user owns it
```

`chown` to another user needs root (`sudo`); on Synology only administrators can use `sudo`.
Check: `ls -ld` shows `nas_user` as owner with `rwx`.

## 4. Add the NAS as a remote

In the local project folder:

```shell
git remote add origin nas_user@nas_ip:/volume1/git/my-project.git        # port 22
git remote add origin ssh://nas_user@nas_ip:2222/volume1/git/my-project.git   # custom port
git remote set-url origin <url>                                            # if origin already exists
git remote -v                                                              # check
```

The short `user@host:path` form (scp syntax) can't carry a port. For a non-default port, use the `ssh://` URL or a host alias from section 2.
Check: `git remote -v` shows the NAS URL for both `fetch` and `push`.

## 5. Push branches and tags

```shell
git push -u origin main             # one branch, and set it as upstream
git push origin --all               # every local branch
git push origin --tags              # every local tag
```

+ `--all` and `--tags` can't be combined in one command (`git push` rejects it). Run both commands.
+ `git push --follow-tags` pushes the branch plus the annotated tags that point into it.
+ `git push --mirror` also deletes remote refs that don't exist locally; use it only for a full copy of a repository.
+ Check: the output lists `* [new branch] main -> main` and `* [new tag] v1.0.0 -> v1.0.0`, with no permission or authentication errors.

## 6. Verify the remote

```shell
git ls-remote origin                                    # refs/heads/... and refs/tags/... on the NAS
git clone nas_user@nas_ip:/volume1/git/my-project.git   # fresh clone on another machine
```

## 7. Troubleshooting

| Error | Cause | Fix |
| --- | --- | --- |
| `Connection refused` | SSH service off, or wrong port | Section 1; add `-p` or use `ssh://...:port/` |
| `Permission denied (publickey,password)` | Wrong user/password, or the key isn't installed | Log in with `ssh` first; check `~/.ssh/authorized_keys` on the NAS |
| `git-receive-pack: command not found` | Git missing on the NAS, or not in the SSH `PATH` | Install Git (section 1), or pass `--receive-pack=/path/to/git-receive-pack` |
| `does not appear to be a git repository` | Wrong path in the URL | Use the absolute path shown by `pwd` in the repository on the NAS |
| `insufficient permission for adding an object` | The SSH user can't write to `objects/` | Fix ownership (section 3) |
| `remote HEAD refers to nonexistent ref` on clone | Bare `HEAD` names a branch that was never pushed | `git symbolic-ref HEAD refs/heads/main` on the NAS |

## Related notes

+ [../Linux/Network/ssh_login.md](../Linux/Network/ssh_login.md): SSH keys, `scp`, `rsync`
+ [git_cmds.md](git_cmds.md): log views, reflog, blame, `add -p`, `clean`
+ [git_pull_rebase.md](git_pull_rebase.md): pull strategies and safe rebasing
+ [git_identity.md](git_identity.md): `user.name`, `user.email`
+ [../Linux/Network/Samba_file_share.md](../Linux/Network/Samba_file_share.md): sharing folders over SMB

## Reference

+ [Pro Git: Git on the Server, Getting Git on a Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Getting-Git-on-a-Server)
+ [git-push documentation](https://git-scm.com/docs/git-push)
+ [git-init documentation](https://git-scm.com/docs/git-init)
+ [git-remote documentation](https://git-scm.com/docs/git-remote)
