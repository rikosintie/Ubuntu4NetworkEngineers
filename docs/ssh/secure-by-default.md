# Secure by Default { #secure-default }

Separating Normal SSH from Legacy Customer Networks

In network engineering, older switches, routers, and appliances routinely require legacy SSH algorithms—such as `diffie-hellman-group14-sha1`, `diffie-hellman-group1-sha1`, `hmac-sha1`, and `ssh-rsa`—that modern OpenSSH disables by default.

Putting those overrides under a global `Host *` block in `~/.ssh/config` solves immediate connectivity, but it quietly lowers the cryptographic floor for **every** SSH session you open, including jump hosts, servers, and greenfield gear.

A cleaner field pattern is **secure by default, explicit opt-in for customer/legacy networks**:

- **Default `ssh` (no `-F`):** Uses OpenSSH's modern defaults—no global legacy overrides.
- **Customer/legacy `ssh` (`-F`):** Loads a dedicated engagement config file with legacy algorithms and an isolated `known_hosts` file.

----------------------------------------------------------------

## 1. Keep `~/.ssh/config` Clean (Secure Baseline)

Remove global `Host *` legacy overrides from `~/.ssh/config`. Leave only modern defaults and any narrow, intentional per-host aliases you use regularly (for example, the home lab switch).

!!! warning
    Create backups of your `~/.ssh/config` and `/etc/ssh/sshd_config` files.
    When upgrading, Ubuntu offers to replace `/etc/ssh/sshd_config` with the new version's default. If you aren't paying attention, it's easy to answer "y" and lose your changes. To create the backups:

    ```bash
    cp ~/.ssh/config ~/.ssh/config.bak
    sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
    ```
     to create a backup. I usually add the current date before the `.bak`

```sshconfig
# ~/.ssh/config
# No global Host * legacy KEX/MAC/HostKey overrides here.

Host 3850
    HostName 3850.pu.pri
    KexAlgorithms diffie-hellman-group14-sha1
    HostKeyAlgorithms ssh-rsa
    PubkeyAcceptedAlgorithms ssh-rsa
    IdentityFile ~/.ssh/id_rsa
    IdentitiesOnly yes
    AddKeysToAgent yes
```

Any host reached with plain `ssh user@host` now negotiates modern key-exchange algorithms, ciphers, MACs, and host-key signatures unless explicitly scoped to a specific `Host` block.

----------------------------------------------------------------

## 2. Create Per Customer configs { #per-customer }

I recommend creating a custom `~/.ssh/customers` directory and creating entries for each customer.

Store customer or legacy-fleet overrides in the directory `~/.ssh/customers/` with a sub directory for each customer:

- `~/.ssh/customers/acme/acme.conf`

Example customer config:

```unixconfig
cat -p ~/.ssh/customers/acme/acme.conf
Host *
    User mhubbard
    KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
    MACs +hmac-sha1,hmac-sha1-96
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    UserKnownHostsFile ~/.ssh/customers/acme/known_hosts_acme
    IdentityFile ~/.ssh/customers/acme/acme_id_rsa
    IdentitiesOnly yes
    AddKeysToAgent yes

```

Connect using `-F`:

```sh
ssh -F ~/.ssh/customers/acme/acme.conf mhubbard@10.100.130.253
```

!!! Note
     Passing `-F` causes OpenSSH to ignore `~/.ssh/config` completely. If you want shared settings (such as `User`, `ControlMaster`, or `ServerAliveInterval`) in your customer configs, either place them in the customer file or pull them in with an `Include` directive.

----------------------------------------------------------------

### The Acme directory

The `known_hosts_acme` file is created on the first log in to a switch.

```text
┌─[mhubbard@1S1K-G5] - [~/.ssh/customers/acme] - [10280]
└─[$] ls -l
total 16
-rw-rw-r-- 1 mhubbard mhubbard  406 Dec 30 20:15 acme.conf
-rw------- 1 mhubbard mhubbard 3454 Dec 30 20:09 acme_id_rsa
-rw-r--r-- 1 mhubbard mhubbard  758 Dec 30 20:09 acme_id_rsa.pub
-rw-r--r-- 1 mhubbard mhubbard  740 Dec 30 20:15 known_hosts_acme
```

----------------------------------------------------------------

The `known_hosts_acme` file will only have Acme hosts in it so you never have host collisions from other customers.

----------------------------------------------------------------

### Why This Pattern Works in the Field

- **Zero config churn:** You never edit `~/.ssh/config` per switch or per site during a cutover.
- **RFC1918 `known_hosts` isolation:** Separate `UserKnownHostsFile` paths prevent host-key collisions when multiple customers reuse `192.168.10.x`, `172.16.0.0`, or `10.0.0.x` addresses.
- **Explicit audit trail:** Your shell history and scripts clearly show which connections used a relaxed crypto profile.

----------------------------------------------------------------

## 3. Optional `zsh` Helper for Field Ergonomics

To avoid typing `-F ~/.ssh/customers/<customer>.conf` repeatedly, add a small shell function to `~/.zshrc`. The `cssh` is short for `customer ssh`. You can use any name you want:

```zsh
cssh() {
  if (( $# < 2 )); then
    print -u2 "Usage: cssh <customer> <ssh-args...>"
    return 1
  fi

  local customer="$1"
  local cfg="$HOME/.ssh/customers/$customer/${customer}.conf"

  if [[ ! -r "$cfg" ]]; then
    print -u2 "Config not found: $cfg"
    return 1
  fi

  shift
  command ssh -F "$cfg" "$@"
}
```

----------------------------------------------------------------

Usage:

```unixconfig
┌─[mhubbard@1S1K-G5] - [~/.ssh/customers/acme] - [10284]
└─[$] cssh acme 192.168.10.253
```

```text title='Switch Banner'
ooooo   ooooo              .o8        .o8                                .o8
`888'   `888'             "888       "888                               "888
 888     888  oooo  oooo   888oooo.   888oooo.   .oooo.   oooo d8b  .oooo888
 888ooooo888  `888  `888   d88' `88b  d88' `88b `P  )88b  `888""8P d88' `888
 888     888   888   888   888   888  888   888  .oP"888   888     888   888
 888     888   888   888   888   888  888   888 d8(  888   888     888   888
o888o   o888o  `V88V"V8P'  `Y8bod8P'  `Y8bod8P' `Y888""8o d888b    `Y8bod88P"



ooooo                   .o8
`888'                  "888
 888          .oooo.    888oooo.
 888         `P  )88b   d88' `88b
 888          .oP"888   888   888
 888       o d8(  888   888   888
o888ooooood8 `Y888""8o  `Y8bod8P'


|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|=|
```

----------------------------------------------------------------

If you leave off the parameters the function will display help:

```bash hl_lines='2 5'
┌─[mhubbard@1S1K-G5] - [~/.ssh/customers/acme] - [10022]
└─[$] cssh acme
Usage: cssh <customer> <ssh-args...>
┌─[mhubbard@1S1K-G5] - [~/.ssh/customers/acme] - [10023]
└─[$] cssh
Usage: cssh <customer> <ssh-args...>
```

----------------------------------------------------------------

This keeps legacy crypto explicit - you only opt into it when you call `cssh <customer>` while preserving plain `ssh` as your strict baseline.

----------------------------------------------------------------

## 4. Quick Verification

Use `ssh -G` to confirm the effective configuration before connecting:

Secure baseline (should NOT show legacy SHA-1 DH groups unless matched by a Host block)

```unixconfig
┌─[mhubbard@1S1K-G5] - [~/.ssh] - [10028]
└─[$] ssh -G 192.168.10.50 | grep -E "^(kexalgorithms|macs|hostkeyalgorithms|userknownhostsfile)"

hostkeyalgorithms ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256

kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256

macs umac-64-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,hmac-sha1-etm@openssh.com,umac-64@openssh.com,umac-128@openssh.com,hmac-sha2-256,hmac-sha2-512,hmac-sha1

userknownhostsfile /home/mhubbard/.ssh/known_hosts /home/mhubbard/.ssh/known_hosts2
```

----------------------------------------------------------------

!!! note
    If you are inside a customer directory and run `ssh -G hostname` it will show the customer specific crrypto but ssh user@host will fail.

----------------------------------------------------------------

Customer profile - should show legacy KEX/MAC/host-key overrides and isolated known_hosts.

```unixconfig
ssh -F ~/.ssh/customers/acme/acme.conf -G 192.168.10.253 | grep -E "^(kexalgorithms|macs|hostkeyalgorithms|userknownhostsfile)"

hostkeyalgorithms ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-rsa

kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1

macs umac-64-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,hmac-sha1-etm@openssh.com,umac-64@openssh.com,umac-128@openssh.com,hmac-sha2-256,hmac-sha2-512,hmac-sha1,hmac-sha1-96

userknownhostsfile /home/mhubbard/.ssh/customers/acme/known_hosts_acme
```

To inspect what was actually negotiated during a live session:

```unixconfig
ssh -vvv -F ~/.ssh/customers/acme/acme.conf mhubbard@192.168.10.253 2>&1 | grep -E "kex:|banner|EXT_INFO|cipher|MAC"
```
