# provision

Root-level setup for a fresh Linux server, run once before the dotfiles bootstrap.
chezmoi ignores this folder.

## server.sh

On a fresh Ubuntu or Debian server, logged in as root or as the provider's default sudo user:

```bash
curl -fsSLo /tmp/server.sh https://raw.githubusercontent.com/andrewsuh98/dotfiles/main/provision/server.sh \
  && sudo bash /tmp/server.sh
```

It asks for a username and hostname, sets a password, copies your SSH keys from the
account you logged in with, joins Tailscale, then pauses until you confirm a login over
Tailscale before it turns off root and password logins and firewalls everything else.
Pass `TS_AUTHKEY=tskey-...` (after `sudo`) to join without the browser login. It prints
the remaining manual steps when it finishes.

## Testing in a local VM

[Multipass](https://canonical.com/multipass) runs the same cloud images VPS providers use,
starting from an `ubuntu` sudo user. Use an ephemeral Tailscale auth key so the test
machine leaves the tailnet on its own.

```bash
# Launch (image: 26.04 or debian; 20 GB fits a kernel update, the 5 GB default does not)
multipass launch 26.04 --name prov-test --disk 20G --cloud-init - <<EOF
#cloud-config
ssh_authorized_keys:
  - $(cat ~/.ssh/id_ed25519.pub)
EOF
multipass info prov-test | grep IPv4  # note the local IP now; this stops working after lockdown

# Run the working-tree copy
multipass transfer provision/server.sh prov-test:/tmp/server.sh
multipass shell prov-test
read -rs TS_AUTHKEY && sudo TS_AUTHKEY="$TS_AUTHKEY" bash /tmp/server.sh
```

Then check from the Mac:

- `ssh <user>@<hostname>` works; `ssh root@<hostname>` is refused.
- `nc -z -G 5 <local IP> 22` times out.
- Rerunning `sudo bash /tmp/server.sh` skips the password prompt and login check.
- After `sudo reboot`, the hostname, `ufw status` and Tailscale all come back.

Clean up with `multipass delete --purge prov-test`.
