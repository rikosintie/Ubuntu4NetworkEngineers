# Legacy Devices and ssh-dss

## Work Around for ssh-dss

- You can install putty using `sudo snap install putty` since putty brings legacy crypto with it.
- You can purchase `Termius` from the [Termius homepage](gui-clients.md#termius).
- You can spin up a virtual machine of Ubuntu 24.04 using KVM.
- Netmiko 4.7, which I use for network scripts includes ssh-dss.

I installed Putty and it works, I also installed a 24.04 VM for compatibility with other tools. I will be glad when ancient network equipment is gone. Just last week (June 2025) a friend texted me that he was at a customer with a working Cisco 4500 running CatOS and Cisco 2926 switches. Gemini couldn't figure out how old these devices were!

----------------------------------------------------------------

## Verifying ssh ciphers

From a terminal you can use the following to see what your laptop supports:

- ssh -V - Display openSSH version
- ssh -Q HostKeyAlgorithms - Display the Host Key Algorithms supported
- ssh -Q MACs - Display the Message Authentication Code algorithms supported
- ssh -Q KexAlgorithms - Display the Key Exchange Algorithms supported.

I created the following function that shows what this laptop's SSH supports since I was checking often while creating this documentation:

```bash
# Display the algorithms this ssh client supports
mw-ssh() {
  if [[ $1 == -h || $1 == --help ]]; then
    cat <<'EOF'
usage: mw-ssh [query ...]

Shows the algorithms this ssh client supports (ssh -Q).
With no query, shows all five.

  cipher   encryption ciphers              -> Ciphers
  mac      message authentication codes    -> MACs
  kex      key exchange algorithms         -> KexAlgorithms
  key      key types (for ssh-keygen -t)   -> no ssh_config setting e.g. - ssh-keygen -t ed25519
  sig      signature algorithms            -> HostKeyAlgorithms, PubkeyAcceptedAlgorithms

Supported is not the same as offered. To see what ssh offers a host:
  ssh -G <host> | grep -iE '^(ciphers|macs|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms) '
EOF
    return 0
  fi
  ssh -V
  (( $# )) || set -- cipher mac kex key sig
  local q
  for q in "$@"; do
    printf '\n%s\n' "$q"
    ssh -Q "$q"
  done
}
```

----------------------------------------------------------------

Add that to ~/.zshrc or your custom zsh aliases file.

----------------------------------------------------------------

Running `mw-ssh` with no arguments returns all crypto. To look at a specific item use can use the following arguments.

| Command | Lists | ssh_config setting it maps to |
|---|---|---|
| `mw-ssh cipher` | Encryption ciphers | `Ciphers` |
| `mw-ssh mac` | Message authentication codes (HMAC and UMAC) | `MACs` |
| `mw-ssh kex` | Key exchange algorithms | `KexAlgorithms` |
| `mw-ssh key` | Key types: the kinds of keys ssh can load or create | No ssh_config setting. These are the types you can create with `ssh-keygen -t`, e.g. `ssh-keygen -t ed25519` |
| `mw-ssh sig` | Signature algorithms | `HostKeyAlgorithms` and `PubkeyAcceptedAlgorithms` |

----------------------------------------------------------------

The function includes help so that you don't need this document in front of you. The arguments are highlighted in lines 6-10.

```unixconfig hl_lines='1 8-12'
mw-ssh -h
     STDIN
   1 usage: mw-ssh [query ...]
   2
   3 Shows the algorithms this ssh client supports using ssh -Q.
   4 With no query, shows all five.
   5
   6   cipher   encryption ciphers              -> Ciphers
   7   mac      message authentication codes    -> MACs
   8   kex      key exchange algorithms         -> KexAlgorithms
   9   key      key types (for ssh-keygen -t)   -> no ssh_config setting e.g ssh-keygen -t ed25519
  10   sig      signature algorithms            -> HostKeyAlgorithms, PubkeyAcceptedAlgorithms
  11
  12 Supported is not the same as offered. To see what ssh offers a host:
  13   ssh -G <host> | grep -iE '^(ciphers|macs|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms) '
```

----------------------------------------------------------------

Check ciphers

```JSON linenums='1' hl_lines='1 4'
mw-ssh ciphers
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8, OpenSSL 3.5.5 27 Jan 2026

ciphers
3des-cbc
aes128-cbc
aes192-cbc
aes256-cbc
aes128-ctr
aes192-ctr
aes256-ctr
aes128-gcm@openssh.com
aes256-gcm@openssh.com
chacha20-poly1305@openssh.com
```

----------------------------------------------------------------

Check mac

```Ruby linenums='1' hl_lines='1 4'
mw-ssh mac
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8, OpenSSL 3.5.5 27 Jan 2026

mac
hmac-sha1
hmac-sha1-96
hmac-sha2-256
hmac-sha2-512
hmac-md5
hmac-md5-96
umac-64@openssh.com
umac-128@openssh.com
hmac-sha1-etm@openssh.com
hmac-sha1-96-etm@openssh.com
hmac-sha2-256-etm@openssh.com
hmac-sha2-512-etm@openssh.com
hmac-md5-etm@openssh.com
hmac-md5-96-etm@openssh.com
umac-64-etm@openssh.com
umac-128-etm@openssh.com
```

----------------------------------------------------------------

Check KEX

```JSON linenums='1' hl_lines='1 4'
mw-ssh kex
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8, OpenSSL 3.5.5 27 Jan 2026

kex
diffie-hellman-group1-sha1
diffie-hellman-group14-sha1
diffie-hellman-group14-sha256
diffie-hellman-group16-sha512
diffie-hellman-group18-sha512
diffie-hellman-group-exchange-sha1
diffie-hellman-group-exchange-sha256
ecdh-sha2-nistp256
ecdh-sha2-nistp384
ecdh-sha2-nistp521
curve25519-sha256
curve25519-sha256@libssh.org
sntrup761x25519-sha512
sntrup761x25519-sha512@openssh.com
mlkem768x25519-sha256
```

----------------------------------------------------------------

Check key

`mw-ssh key` lists the kinds of keys your ssh knows about: ssh-ed25519, ecdsa-sha2-nistp256, ssh-rsa, and so on. Unlike the other four queries, there's no ssh_config setting that takes this list. The settings that control what gets negotiated (HostKeyAlgorithms, PubkeyAcceptedAlgorithms) take signature algorithms, which are what `mw-ssh sig` shows.

Key types matter when you create a key: the type you pass to ssh-keygen -t has to be one of them, as in `ssh-keygen -t ed25519`.

```JSON linenums='1' hl_lines='1'
mw-ssh key
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8, OpenSSL 3.5.5 27 Jan 2026

key
ssh-ed25519
ssh-ed25519-cert-v01@openssh.com
sk-ssh-ed25519@openssh.com
sk-ssh-ed25519-cert-v01@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp256-cert-v01@openssh.com
ecdsa-sha2-nistp384
ecdsa-sha2-nistp384-cert-v01@openssh.com
ecdsa-sha2-nistp521
ecdsa-sha2-nistp521-cert-v01@openssh.com
sk-ecdsa-sha2-nistp256@openssh.com
sk-ecdsa-sha2-nistp256-cert-v01@openssh.com
ssh-rsa
ssh-rsa-cert-v01@openssh.com
```

----------------------------------------------------------------

Check sig

```JSON linenums='1' hl_lines='1'
sig
ssh-ed25519
sk-ssh-ed25519@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp384
ecdsa-sha2-nistp521
sk-ecdsa-sha2-nistp256@openssh.com
webauthn-sk-ecdsa-sha2-nistp256@openssh.com
ssh-rsa
rsa-sha2-256
rsa-sha2-512
```

----------------------------------------------------------------

!!! note
    `mw-ssh` uses `ssh -Q` to show what your ssh client **supports**, not what it
    **offers** by default. Legacy algorithms such as `diffie-hellman-group1-sha1`,
    `hmac-md5` and `3des-cbc` are listed but stay off unless a `Host` entry
    adds them with `+`. To see what ssh will actually offer a device:

    ```bash
    ssh -G <host> | grep -iE '^(ciphers|macs|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms) '
    ```

----------------------------------------------------------------

I preface my custom aliases/functions with "mw" so that I can type `mw-` and hit tab to display them. The `mw` represents my initials. Use something you find meaningful.

----------------------------------------------------------------

## What the laptop offers

The `mw-ssh` function lists what this ssh client supports, not what it uses by for a specific host. Since OpenSSH reads the ~/.ssh/config and /etc/ssh/ssh_config files what it actually offers to a host can be different. If you create a host entry in ~/.ssh/config you can control what is offered.

- **ssh -Q cipher** (what mw-ssh runs) lists every cipher your OpenSSH can use.
- **ssh -G host** shows what ssh will offer to that host after reading your config.

----------------------------------------------------------------

Here is the `~/.ssh/config` entry for my Cisco `3850` without a `+`:

```text
Host 3850
    HostName 3850.pu.pri
    KexAlgorithms diffie-hellman-group14-sha1
    HostKeyAlgorithms ssh-rsa
    PubkeyAcceptedAlgorithms ssh-rsa
    IdentityFile ~/.ssh/id_rsa
    IdentitiesOnly yes
    AddKeysToAgent yes
```

----------------------------------------------------------------

Here is the `~/.ssh/config` entry for my home switch `3850` with a `+`:

```text
Host 3850
    HostName 3850.pu.pri
    KexAlgorithms +diffie-hellman-group14-sha1
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    IdentityFile ~/.ssh/id_rsa
    IdentitiesOnly yes
    AddKeysToAgent yes
```

----------------------------------------------------------------

!!! note "With or without the `+`"
    - `KexAlgorithms +diffie-hellman-group14-sha1` **adds** to ssh's default list.
    - `KexAlgorithms diffie-hellman-group14-sha1` **replaces** it.<br>
    Replacing offers only what the switch currently supports, but if a firmware upgrade adds stronger algorithms, ssh won't use them until you update the entry. For old, unsupported firmware I don't use the `+` because there will never be a firmware upgrade and it makes the exchange a few hundred bytes shorter.

----------------------------------------------------------------

See [Secure by Default](secure-by-default.md) for setting up a Network Engineering laptop for use at multiple customers. The same principle applies to a Jumpbox. If it has access to devices with modern crypto and legacy you should create the `customers` directory for the legacy devices. I would probably name it `legacy-crypto` instead of `customers` so that there is no confusion.

----------------------------------------------------------------

| Line | What it does | Why the 3850 needs it (`show ip ssh`) |
| --- | --- | --- |
| `Host 3850` | The short name you type: `ssh 3850` | — |
| `HostName 3850.pu.pri` | The real DNS name or IP address ssh connects to | — |
| `KexAlgorithms diffie-hellman-group14-sha1` | Replaces the default key exchange list with group14-sha1 only | `KEX Algorithms:diffie-hellman-group14-sha1` is the only one the switch offers, and OpenSSH 10 no longer offers it by default |
| `HostKeyAlgorithms ssh-rsa` | Accepts only an `ssh-rsa` host key (RSA signed with SHA-1) | `Hostkey Algorithms:ssh-rsa` is the switch's only host key algorithm |
| `PubkeyAcceptedAlgorithms ssh-rsa` | Signs your RSA key only with `ssh-rsa` (SHA-1) when logging in | `Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa`: the switch won't accept `rsa-sha2-256` or `rsa-sha2-512` |
| `IdentityFile ~/.ssh/id_rsa` | The private key to log in with | Use a separate key per customer (e.g. `~/.ssh/customers/<customer>`): if one customer is breached, that key can't be used at your other customers |
| `IdentitiesOnly yes` | Offers only the `IdentityFile` key, not every key in ssh-agent | Keeps your other customers' keys from being shown to this device, and stays under the switch's limit of 5 authentication attempts |
| `AddKeysToAgent yes` | Adds the key to ssh-agent after the first use | You enter the key's passphrase once per session, not on every login |

----------------------------------------------------------------

Not needed in the `host` block because OpenSSH's defaults already match the switch:

- **Ciphers:** `aes256-ctr`, `aes192-ctr` and `aes128-ctr` are in the defaults.
- **MACs:** `hmac-sha2-256` and `hmac-sha2-512` are in the defaults.
- **`Protocol 2`:** OpenSSH ignores it; SSH-2 is the only protocol left.

If a switch only supports
----------------------------------------------------------------

Here is the `show ip ssh` on the host `3850`:

```bash linenums='1' hl_lines='7'
SSH Enabled - version 2.0
Authentication methods:publickey,keyboard-interactive,password
Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa
Hostkey Algorithms:ssh-rsa
Encryption Algorithms:aes256-ctr,aes192-ctr,aes128-ctr
MAC Algorithms:hmac-sha2-256,hmac-sha2-512
KEX Algorithms:diffie-hellman-group14-sha1
Authentication timeout: 120 secs; Authentication retries: 5
Minimum expected Diffie Hellman key size : 4096 bits
```

----------------------------------------------------------------

On line 7 you can see that ONLY diffie-hellman-group14-sha1 is available on the switch. That's because I removed diffie-hellman-group-exchange-sha1 as it's weaker than `group14` using `no ip ssh server algorithm kex diffie-hellman-group-exchange-sha1`.

```text
LAB_3850(config)#ip ssh server algorithm kex ?
  diffie-hellman-group-exchange-sha1  DH_GRPX_SHA1 diffie-hellman key exchange algorithm
  diffie-hellman-group14-sha1         DH_GRP14_SHA1 diffie-hellman key exchange algorithm
```

----------------------------------------------------------------

Some useful commands to verify:

```bash
ssh -G 3850 | grep -iE '^(ciphers|macs|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms)
ssh -v 3850 exit 2>&1 | grep -E 'Reading configuration|Applying options|kex: algorithm'
grep -n -iE '^\s*(host|match|include|kexalgorithms)\b' ~/.ssh/config /etc/ssh/ssh_config /etc/ssh/ssh_config.d/* 2>/dev/null
```

----------------------------------------------------------------

Here is what host `3850` is offered. Notice `diffie-hellman-group14-sha1` under `kexalgorithms`.

```c# hl_lines='1'
ssh -G 3850 | grep -iE '^(ciphers|macs|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms)
```

**Command Output**

- **ciphers** `chacha20-poly1305@openssh.com`,`aes128-gcm@openssh.com`,`aes256-gcm@openssh.com`,aes128-ctr,aes192-ctr,aes256-ctr
- **hostkeyalgorithms** `ssh-ed25519-cert-v01@openssh.com`,`ecdsa-sha2-nistp256-cert-v01@openssh.com`,`ecdsa-sha2-nistp384-cert-v01@openssh.com`,`ecdsa-sha2-nistp521-cert-v01@openssh.com`,`sk-ssh-ed25519-cert-v01@openssh.com`,`sk-ecdsa-sha2-nistp256-cert-v01@openssh.com`,`rsa-sha2-512-cert-v01@openssh.com`,`rsa-sha2-256-cert-v01@openssh.com`,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,`sk-ssh-ed25519@openssh.com`,`sk-ecdsa-sha2-nistp256@openssh.com`,rsa-sha2-512,rsa-sha2-256,ssh-rsa
- **kexalgorithms** mlkem768x25519-sha256,sntrup761x25519-sha512,`sntrup761x25519-sha512@openssh.com`,`curve25519-sha256,curve25519-sha256@libssh.org`,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256,diffie-hellman-group-exchange-sha1,**diffie-hellman-group14-sha1**,diffie-hellman-group1-sha1
- **macs** hmac-sha2-512,hmac-sha2-256,hmac-sha1,hmac-sha1-96
pubkeyacceptedalgorithms `ssh-ed25519-cert-v01@openssh.com`,`ecdsa-sha2-nistp256-cert-v01@openssh.com`,`ecdsa-sha2-nistp384-cert-v01@openssh.com`,`ecdsa-sha2-nistp521-cert-v01@openssh.com`,`sk-ssh-ed25519-cert-v01@openssh.com`,`sk-ecdsa-sha2-nistp256-cert-v01@openssh.com`,`rsa-sha2-512-cert-v01@openssh.com`,`rsa-sha2-256-cert-v01@openssh.com`,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,`sk-ssh-ed25519@openssh.com`,`sk-ecdsa-sha2-nistp256@openssh.com`,rsa-sha2-512,rsa-sha2-256,ssh-rsa

----------------------------------------------------------------

This is the output of `mw-ssh` on Ubuntu 26.04 using OpenSSH_10.2p1.

```text hl_lines='1 4 16 34 51 67'
mw-ssh
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8, OpenSSL 3.5.5 27 Jan 2026

cipher
3des-cbc
aes128-cbc
aes192-cbc
aes256-cbc
aes128-ctr
aes192-ctr
aes256-ctr
aes128-gcm@openssh.com
aes256-gcm@openssh.com
chacha20-poly1305@openssh.com

mac
hmac-sha1
hmac-sha1-96
hmac-sha2-256
hmac-sha2-512
hmac-md5
hmac-md5-96
umac-64@openssh.com
umac-128@openssh.com
hmac-sha1-etm@openssh.com
hmac-sha1-96-etm@openssh.com
hmac-sha2-256-etm@openssh.com
hmac-sha2-512-etm@openssh.com
hmac-md5-etm@openssh.com
hmac-md5-96-etm@openssh.com
umac-64-etm@openssh.com
umac-128-etm@openssh.com

kex
diffie-hellman-group1-sha1
diffie-hellman-group14-sha1
diffie-hellman-group14-sha256
diffie-hellman-group16-sha512
diffie-hellman-group18-sha512
diffie-hellman-group-exchange-sha1
diffie-hellman-group-exchange-sha256
ecdh-sha2-nistp256
ecdh-sha2-nistp384
ecdh-sha2-nistp521
curve25519-sha256
curve25519-sha256@libssh.org
sntrup761x25519-sha512
sntrup761x25519-sha512@openssh.com
mlkem768x25519-sha256

key
ssh-ed25519
ssh-ed25519-cert-v01@openssh.com
sk-ssh-ed25519@openssh.com
sk-ssh-ed25519-cert-v01@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp256-cert-v01@openssh.com
ecdsa-sha2-nistp384
ecdsa-sha2-nistp384-cert-v01@openssh.com
ecdsa-sha2-nistp521
ecdsa-sha2-nistp521-cert-v01@openssh.com
sk-ecdsa-sha2-nistp256@openssh.com
sk-ecdsa-sha2-nistp256-cert-v01@openssh.com
ssh-rsa
ssh-rsa-cert-v01@openssh.com

sig
ssh-ed25519
sk-ssh-ed25519@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp384
ecdsa-sha2-nistp521
sk-ecdsa-sha2-nistp256@openssh.com
webauthn-sk-ecdsa-sha2-nistp256@openssh.com
ssh-rsa
rsa-sha2-256
rsa-sha2-512
```

Notice `ssh-dss` isn't listed under `key` or `sig`.

----------------------------------------------------------------

This is the output on Ubuntu 24.04 using OpenSSH_9.6p1. You can see ssh-dss on lines 62-63, 75.

```text linenums='1' hl_lines="1 4 16 34 49 62-63 67 75"
mw-ssh
OpenSSH_9.6p1 Ubuntu-3ubuntu13.19, OpenSSL 3.0.13 30 Jan 2024

cipher
3des-cbc
aes128-cbc
aes192-cbc
aes256-cbc
aes128-ctr
aes192-ctr
aes256-ctr
aes128-gcm@openssh.com
aes256-gcm@openssh.com
chacha20-poly1305@openssh.com

mac
hmac-sha1
hmac-sha1-96
hmac-sha2-256
hmac-sha2-512
hmac-md5
hmac-md5-96
umac-64@openssh.com
umac-128@openssh.com
hmac-sha1-etm@openssh.com
hmac-sha1-96-etm@openssh.com
hmac-sha2-256-etm@openssh.com
hmac-sha2-512-etm@openssh.com
hmac-md5-etm@openssh.com
hmac-md5-96-etm@openssh.com
umac-64-etm@openssh.com
umac-128-etm@openssh.com

kex
diffie-hellman-group1-sha1
diffie-hellman-group14-sha1
diffie-hellman-group14-sha256
diffie-hellman-group16-sha512
diffie-hellman-group18-sha512
diffie-hellman-group-exchange-sha1
diffie-hellman-group-exchange-sha256
ecdh-sha2-nistp256
ecdh-sha2-nistp384
ecdh-sha2-nistp521
curve25519-sha256
curve25519-sha256@libssh.org
sntrup761x25519-sha512@openssh.com

key
ssh-ed25519
ssh-ed25519-cert-v01@openssh.com
sk-ssh-ed25519@openssh.com
sk-ssh-ed25519-cert-v01@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp256-cert-v01@openssh.com
ecdsa-sha2-nistp384
ecdsa-sha2-nistp384-cert-v01@openssh.com
ecdsa-sha2-nistp521
ecdsa-sha2-nistp521-cert-v01@openssh.com
sk-ecdsa-sha2-nistp256@openssh.com
sk-ecdsa-sha2-nistp256-cert-v01@openssh.com
ssh-dss
ssh-dss-cert-v01@openssh.com
ssh-rsa
ssh-rsa-cert-v01@openssh.com

sig
ssh-ed25519
sk-ssh-ed25519@openssh.com
ecdsa-sha2-nistp256
ecdsa-sha2-nistp384
ecdsa-sha2-nistp521
sk-ecdsa-sha2-nistp256@openssh.com
webauthn-sk-ecdsa-sha2-nistp256@openssh.com
ssh-dss
ssh-rsa
rsa-sha2-256
rsa-sha2-512
```

----------------------------------------------------------------

## Locating devices with ssh-dss Host Key Algorithms

You can use `nmap` to quickly scan devices and find those with ssh-dss ciphers.

`nmap -sV -p 22 -oN ssh-dss.nmap --script ssh2-enum-algos 192.168.10.50-254`

The -oN ssh-dss creates a `.nmap` file.

----------------------------------------------------------------

!!! Info
    If you don't have `nmap` installed use
    ```bash
    sudo apt update
    sudo apt install nmap
    sudo apt install zenmap
    ```
    `zenmap` is a graphical frontend for nmap. Don't install it on a server!

----------------------------------------------------------------

Here is the output from the HPE 2920 in my garage:

----------------------------------------------------------------

```bash linenums="1" hl_lines="1 13"
Nmap scan report for 2920-Garage.pu.pri (192.168.10.52)
Host is up (0.0069s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     Mocana NanoSSH 6.3 (protocol 2.0)
| ssh2-enum-algos:
|   kex_algorithms: (4)
|       ecdh-sha2-nistp521
|       ecdh-sha2-nistp384
|       ecdh-sha2-nistp256
|       diffie-hellman-group14-sha1
|   server_host_key_algorithms: (1)
|       ssh-dss
|   encryption_algorithms: (8)
|       aes256-ctr
|       aes256-cbc
|       rijndael-cbc@lysator.liu.se
|       aes192-ctr
|       aes192-cbc
|       aes128-ctr
|       aes128-cbc
|       3des-cbc
|   mac_algorithms: (4)
|       hmac-sha1-96
|       hmac-md5
|       hmac-sha1
|       hmac-md5-96
|   compression_algorithms: (1)
|_      none
```

----------------------------------------------------------------

Since we created the nmap file we can use:

`grep -i '192.168|dss' ssh-dss.nmap` to quickly find all devices.

Here is a sample output:

```bash hl_lines="2 4 6"
 2:Nmap scan report for Ubiquiti-ofc.pu.pri (192.168.10.50)
17:|       ssh-dss
28:Nmap scan report for Ubiquiti-garage.pu.pri (192.168.10.51)
43:|       ssh-dss
54:Nmap scan report for 2920-Garage.pu.pri (192.168.10.52)
66:|       ssh-dss
```

----------------------------------------------------------------

As you can see, devices 192.168.10.50-52 are using `ssh-dss` as the Host Key Algorithm. I have my network devices registered in DNS to it's easy to identify them. If you use MS Windows you can easily ask chatGPT to create a PowerShell script to read a spreadsheet of hostnames/IP addresses and create the DNS entries.

----------------------------------------------------------------

The HPE 2920 is running `WB.16.10.0025` firmware which I think is the last release. Here is a `show ip ssh` from the 2920:

```bash hl_lines="7"
HP-2920-24G-PoEP# sh ip ssh

  SSH Enabled     : Yes                 Secure Copy Enabled : No
  TCP Port Number : 22                  Timeout (sec)       : 120
  Rekey Enabled   : No                  Rekey Time (min)    : 60
                                        Rekey Volume (KB)   : 1048576
  Host Key Type   : DSA                 Host Key/Curve Size : 1024

  Ciphers : aes256-ctr,aes256-cbc,rijndael-cbc@lysator.liu.se,aes192-ctr,
            aes192-cbc,aes128-ctr,aes128-cbc,3des-cbc
  MACs    : hmac-sha1-96,hmac-md5,hmac-sha1,hmac-md5-96
```

----------------------------------------------------------------

You can see from the `show ip ssh` output that you can change the cipher and the MAC but not the Host Key Algorithm. FYI, HMAC is Hashed Message Authentication Code. All ssh MACs are actually HMACs.

----------------------------------------------------------------

```bash hl_lines="2 5"
HP-2920-24G-PoEP(config)# ip ssh
 cipher                Specify a cipher to enable/disable.
 filetransfer          Enable/disable secure file transfer capability.
 listen                Specify in which mode daemon should listen in.
 mac                   Specify a mac to enable/disable.
 port                  Specify the TCP port on which the daemon should listen for SSH connections.
 public-key            Configure a client public-key.
 rekey                 Enable SSH key re-exchange.
 timeout               Specify the maximum length of time (seconds) permitted for protocol
                       negotiation and authentication.
```

----------------------------------------------------------------

## What crypto does my device support?

On most switches you can use something like `show ip ssh` to get a list of the current ssh ciphers.

Here is an example from the Cisco 3850 in my home lab:

```c# hl_lines="6 7 8 9 10 11 12 13 14 15"
ssh 192.168.10.253 show ip ssh
(mhubbard@192.168.10.253) Password:

DECOM___MCI-KSC-SW1 line 2

SSH Enabled - version 2.0
Authentication methods:publickey,keyboard-interactive,password
Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa
Hostkey Algorithms:x509v3-ssh-rsa,ssh-rsa
Encryption Algorithms:aes256-ctr,aes192-ctr,aes128-ctr
MAC Algorithms:hmac-sha2-256,hmac-sha2-512
KEX Algorithms:diffie-hellman-group14-sha1
Authentication timeout: 120 secs; Authentication retries: 3
Minimum expected Diffie Hellman key size : 4096 bits
IOS Keys in SECSH format(ssh-rsa, base64 encoded): SSH-KEYS
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQC9HNJvj5z6RlhYQxxXk7WmWzoSGl8O9Iw5mUIFEmkR
MRwG7Hg32r5qZ0JSI//gZv8xAVfaR8h2Z5dlJnZyHkpH9eUyXcQOFTY6Y7O4GlFcIGCsVwMWSNslipyf
UVW9NBHFrbdfPgZnPzU6FxiTsKLCgIdbrGi51X1jpJf762Q6ZCsPV6h963gRgAMs+BsxRzDXxOVVcjYW
nDhN+nK9FNdHC4xlf7y3LLAb3zL41JuWN3N+7NEeNlM8fVgSI4Wzv3RE6uLRB6HIir/WjUgfzAOnBi5/
j52pac2gkstrdJmpko5ImRSWxuZfLYzn4LLXoIBXAKbps7BSk7Ci+to+RVDje5d68+Ech19ogzsfufNU
nYHvKNkxmahaZSZav6BPZWBiJ6Xc9c1OcqHX0seVXEp7ZZ+a99yrtY22yBC5W5Wh1hY/PEULbP7W64E+
mUQP9U8lIxCCw3MvmafZx2XvbPPENzYdIVO1nfIkAC/1QeK47Jh+HJMGZQbsfoTA4Gz3REKUXiU2eLRV
8hQznQVtjKn/Ey+aziHBrYo7IvwyKALA6Ofk+KehGgcmijEGi8HeyQdwmKzZ9t1XlVWE25M+RZMk0YCa
uWp6C0y9Zb2GUDgoazWp09gqEjNH2vnefIJvFvR7oRjGgSyYdyBm4z9PGEyRg//asR8+rkNi5jXaqzUd%

```

----------------------------------------------------------------

## Checking ciphers with nmap

For devices that don't have `show ip ssh`, like IoT devices, you can use `nmap` with the built in `ssh-enum-algos` script. This is from the Ubiquiti Nano Station in my home lab.

----------------------------------------------------------------

!!! Info
    If you don't have `nmap` installed use
    ```bash
    sudo apt update
    sudo apt install nmap
    sudo apt install zenmap
    ```
    `zenmap` is a graphical frontend for nmap. Don't install it on a server!

----------------------------------------------------------------

```c hl_lines="9 16 19 22 25"
sudo nmap -sV --script ssh2-enum-algos 192.168.10.50
Starting Nmap 7.95 ( https://nmap.org ) at 2024-07-08 16:36 PDT
Nmap scan report for office.pu.pri (192.168.10.50)
Host is up (0.020s latency).
Not shown: 996 closed tcp ports (reset)
PORT      STATE SERVICE    VERSION
22/tcp    open  ssh        Dropbear sshd (protocol 2.0)
| ssh2-enum-algos:
|   kex_algorithms: (6)
|       curve25519-sha256
|       curve25519-sha256@libssh.org
|       diffie-hellman-group14-sha256
|       diffie-hellman-group14-sha1
|       diffie-hellman-group1-sha1
|       kexguess2@matt.ucc.asn.au
|   server_host_key_algorithms: (2)
|       ssh-rsa
|       ssh-dss
|   encryption_algorithms: (2)
|       aes128-ctr
|       aes256-ctr
|   mac_algorithms: (2)
|       hmac-sha1
|       hmac-sha2-256
|   compression_algorithms: (1)
|_      none
80/tcp    open  http       lighttpd 1.4.54
|_http-server-header: lighttpd/1.4.54
443/tcp   open  ssl/http   lighttpd 1.4.54
|_http-server-header: lighttpd/1.4.54
10001/tcp open  tcpwrapped
MAC Address: FC:EC:DA:C4:6E:55 (Ubiquiti)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 17.98 seconds
```

----------------------------------------------------------------

As you can see, it has good crypto like curve 25519 and aes256-ctr but then it also supports `ssh-dss` and `diffie-hellman-group1-sha1`! Why?

This is an example of why you don't want to use the wildcard in the configuration file. depending on the client you could end up using sha1 instead of sha2 or ssh-dss instead of ssh-rsa.

nmap also has a similar script for checking SSL (TLS) crypto:

```c# hl_lines="7 21 22 23 24 25 26 27 28 29"
sudo nmap --script ssl-cert,ssl-enum-ciphers -p 443 192.168.10.253
Starting Nmap 7.94 ( https://nmap.org ) at 2024-07-12 13:45 PDT
Nmap scan report for 3850.pu.pri (192.168.10.253)
Host is up (0.0043s latency).

PORT     STATE  SERVICE
443/tcp  open   https
| ssl-enum-ciphers:
|   TLSv1.2:
|     ciphers:
|       TLS_RSA_WITH_AES_256_GCM_SHA384 (rsa 2048) - F
|       TLS_RSA_WITH_AES_128_GCM_SHA256 (rsa 2048) - F
|       TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384 (secp256r1) - F
|       TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 (secp256r1) - F
|     compressors:
|       NULL
|     cipher preference: server
|     warnings:
|       Insecure certificate signature (SHA1), score capped at F
|_  least strength: F
| ssl-cert: Subject: commonName=IOS-Self-Signed-Certificate-1097548300
| Issuer: commonName=IOS-Self-Signed-Certificate-1097548300
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha1WithRSAEncryption
| Not valid before: 2023-03-08T00:38:42
| Not valid after:  2030-01-01T00:00:00
| MD5:   12d5:9652:7129:3c66:169d:1e69:2dc1:ddcc
|_SHA-1: 9fcc:9d66:f55a:ccec:4949:4da8:a3f7:205a:046d:78b0
MAC Address: F8:7B:20:34:A3:C6 (Cisco Systems)

Nmap done: 1 IP address (1 host up) scanned in 1.53 seconds
```

----------------------------------------------------------------

For new deployments you should take the time to remove legacy crypto in the switch configuration that you build. Once you decide on the best setup, add it to your base template. This is a best practice and will save you some embarrassment if the customer has a security team. Don't ask me how I know this.

If you have written permission from the network owner, you can use this script to do a quick cipher suite assessment of the existing network devices.

Save this to our `/.zshrc` file or your custom `zsh aliases` file. Then run `exec zsh` to reload `zsh`

----------------------------------------------------------------

```bash hl_lines='1'
# Scan ssh on one or more ports: algorithms, host keys, SSHv1 support
mw-ssh-scan() {
  if [[ $1 == -h || $1 == --help || $# -lt 2 ]]; then
    cat <<'EOF'
usage: mw-ssh-scan <ports> <target> [target ...]

  ports    one port, a comma-separated list or ranges: 22  22,2222  22,2200-2299
  target   host, IP or subnet: 10.1.1.1  switch.example.com  10.1.1.0/24

Runs nmap -sV --open with ssh2-enum-algos, ssh-hostkey and sshv1
on every port listed, in one scan.

example: mw-ssh-scan 22,2222 10.1.1.0/24
EOF
    [[ $1 == -h || $1 == --help ]] && return 0 || return 1
  fi
  local ports=$1; shift
  if [[ ! $ports =~ '^[0-9]+(-[0-9]+)?(,[0-9]+(-[0-9]+)?)*$' ]]; then
    print -u2 "mw-ssh-scan: bad port list '$ports' (use e.g. 22 or 22,2222)"
    return 1
  fi
  nmap -sV --open -p "$ports" --script ssh2-enum-algos,ssh-hostkey,sshv1 "$@"
}
```

----------------------------------------------------------------

### How it works

- -sV is what makes non-standard ports work. nmap's ssh scripts only run on port 22, or on ports that service detection identifies as ssh. Without -sV, an ssh server on port 2222 would be skipped.
- The port check rejects typos like 22;2222 before nmap runs. Ranges such as 2200-2299 are allowed.
- You can give several targets: mw-ssh-scan 22,2222 10.1.1.1 10.1.1.2.

----------------------------------------------------------------

### Python tool for  nmap scripts

I have a python script that creates a [menu of nmap scripts](https://github.com/rikosintie/nmap-python) for security testing. The script is easy to use and has a lot of nmap goodness for a network engineer.
