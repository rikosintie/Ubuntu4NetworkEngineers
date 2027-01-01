# Cryptography Explained { #crypto-explained }

Crypto terms can be confusing. The following table lists the terms that you will see if you run `show ip ssh` on a cisco switch.

----------------------------------------------------------------

## Common cipher terms

| SSH Term | Plain-English Explanation | Why Legacy `+` Overrides Are Needed |
| :--- | :--- | :--- |
| **Encryption Algorithms** (Ciphers) | Scrambles the SSH session traffic after login so anyone capturing packets on the network cannot read commands or passwords. | Switches often only support `aes128-ctr`, `aes192-ctr`, or `aes256-ctr` (which OpenSSH still enables by default), whereas very old devices may rely on deprecated `3des-cbc` or `aes*-cbc` ciphers. |
| **KEX Algorithms** (Key Exchange) | Lets your laptop and the switch securely generate a shared secret key over an untrusted network before encryption begins. | Modern OpenSSH disables SHA-1 key exchanges (`diffie-hellman-group14-sha1`, `group-exchange-sha1`, `group1-sha1`) due to collision weaknesses, so `+` re-enables them for older switches. |
| **MAC Algorithms** (Message Authentication Code) | Adds a cryptographic checksum to every packet to prove the data was not altered or corrupted in transit. | Modern OpenSSH defaults to SHA-2 MACs (`hmac-sha2-256`/`512`) and disables legacy `hmac-sha1` and `hmac-sha1-96`, requiring `+` to negotiate integrity checks with older switches. |
| **Hostkey Algorithms** | Verifies the switch's identity using its unique public key so your SSH client knows it is connecting to the real switch and not a spoofed device. | OpenSSH 8.8+ disabled SHA-1 RSA host key signatures (`ssh-rsa`) by default, so `HostKeyAlgorithms +ssh-rsa` allows your client to verify older switches that lack `rsa-sha2-256`/`512`. |
| **Authentication Publickey** | Proves your identity to the switch using your private SSH key instead of typing a password. | Modern OpenSSH disables SHA-1 signatures for RSA user keys (`ssh-rsa`) by default, so `PubkeyAcceptedAlgorithms +ssh-rsa` lets your client sign login challenges for older IOS devices. |

----------------------------------------------------------------

## `show ip ssh` on a Cisco

| show ip ssh                         |                                         |
|-------------------------------------|-----------------------------------------|
| SSH Enabled version            |   2.0                                    |
| Authentication methods              | publickey,keyboard-interactive,password |
| Authentication Publickey Algorithms | x509v3-ssh-rsa,ssh-rsa                  |
| Hostkey Algorithms                  | ssh-rsa                                 |
| Encryption Algorithms               | aes256-ctr,aes192-ctr,aes128-ctr        |
| MAC Algorithms                      | hmac-sha2-256,hmac-sha2-512             |
| KEX Algorithms                      | diffie-hellman-group14-sha1             |

----------------------------------------------------------------

## `show ip ssh` HPE

| sh ip ssh       |                                                                                                        |                     |         |
|---------------------------|--------------------------------------------------------------------------------------------------------|---------------------|---------|
| SSH Enabled - version | 2.0                                                                                                     |                     |         |
| SSH Enabled               | Yes                                                                                                    | Secure Copy Enabled | No      |
| TCP Port Number           | 22                                                                                                     | Timeout (Sec)       | 120     |
| Rekey Enabled             | No                                                                                                     | Rekey Time          | 60      |
|                           |                                                                                                        | Rekey Volume (KB)   | 1048576 |
| Host Key Type             | DSA                                                                                                    | Host Key/Curve Size | 1024    |
| Ciphers                   | aes256-ctr,aes256-cbc,rijndael-cbc@lysator.liu.se,aes192-ctr,aes192-cbc,aes128-ctr,aes128-cbc,3des-cbc |                     |         |
| MACs                      | hmac-sha1-96,hmac-md5,hmac-sha1,hmac-md5-96                                                            |                     |         |

----------------------------------------------------------------

HPE lists the `Host Key Type` as `dsa`. That is `ssh-dss` in most documentation.

```c# linenums='1' hl_lines='1'
cssh acme 192.168.10.52
Unable to negotiate with 192.168.10.52 port 22: no matching host key type found. Their offer: ssh-dss

```

----------------------------------------------------------------

## OpenSSH 9.9p1 and above fails with legacy switches

| `show ip ssh`  | Switch Offers | OpenSSH Client Customization need to connect |
| :--- | :--- | :--- |
| **Encryption Algorithms** | `aes128-ctr`, `aes192-ctr`, `aes256-ctr` | **No directive needed.** All three CTR ciphers are enabled by default in OpenSSH. |
| **KEX Algorithms** | `diffie-hellman-group-exchange-sha1`, `diffie-hellman-group14-sha1` | **`KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1`** — Appends legacy SHA-1 key exchange algorithms in `Host *` while keeping modern KEX defaults first. |
| **MAC Algorithms** | `hmac-sha1`, `hmac-sha1-96` | **`MACs +hmac-sha1,hmac-sha1-96`** — Required because modern OpenSSH disables SHA-1 MACs by default. |
| **Hostkey Algorithms** | `ssh-rsa` | **`HostKeyAlgorithms +ssh-rsa`** — Required because modern OpenSSH disables SHA-1 `ssh-rsa` host keys by default. |
| **Authentication Publickey** | `x509v3-ssh-rsa`, `ssh-rsa` | **`PubkeyAcceptedAlgorithms +ssh-rsa`** — Required so OpenSSH can sign with your RSA key using SHA-1. |

----------------------------------------------------------------

## What Cryptographic Algorithms Should I use

When building a configuration template for a deployment you should remove as many legacy ciphers as possible. As the US CISA pushes for more secure IT infrastructure you will find that customers running security scans after you deploy. It's better to pass a security scan than have to answer questions about why your expensive refresh failed a basic security audit.

Since SSH is almost 30 years old there are a lot of ciphers available. But many are no longer secure. IoT manufacturers and network devices typically have a lot of ancient ciphers. Episode 209 of the [2.5 Admins](https://2.5admins.com/2-5-admins-209/) podcast titled: `Faulty Defaults` is worth listening to if any of this is new to you.

Asking which ciphers are secure is like asking "Is Mac better than Windows?" Context and available switch firmware matter. Quantum computing doesn't break symmetric encryption the way it breaks RSA or Diffie-Hellman, so updating for a post-quantum world is mostly about **key exchange**, **key sizes**, and **agility**:

- **Don't use any encryption with CBC in the name.** For example, `aes128-cbc` or `aes256-cbc`. The CBC means `cipher block chaining`, and **PCI** will fail you if it finds a `CBC` cipher.
- **Prefer AEAD encryption over plain CTR.** Use `aes256-gcm@openssh.com` or `chacha20-poly1305@openssh.com` when supported, as authenticated encryption handles confidentiality and integrity together. `aes256-ctr` remains an acceptable fallback on older switch images.
- **Don't use a MAC with SHA1 or MD5 in the name.** Avoid `hmac-sha1` and `hmac-md5` whenever possible.
- **Do use a MAC with SHA2 in the name.** Use `hmac-sha2-256` or `hmac-sha2-512` (or their Encrypt-then-MAC variants, `hmac-sha2-256-etm@openssh.com` and `hmac-sha2-512-etm@openssh.com`, when supported).
- **Upgrade your Key Exchange Algorithm (KEX) for "harvest now, decrypt later" threats.** Don't use any KEX with SHA1 in the name (for example, `diffie-hellman-group1-sha1`). Classical Diffie-Hellman and plain ECDH are the primary quantum targets. Where supported, prefer hybrid post-quantum KEX such as `mlkem768x25519-sha256` or `sntrup761x25519-sha512@openssh.com`. Both are already showing up in modern Ubuntu/OpenSSH builds (`ssh -Q KexAlgorithms`).
- **Don't use a HostKeyAlgorithm with `dss` in the name.** `ssh-dss` is an SSH v2 algorithm that OpenSSH 9.8 disabled by default and OpenSSH 10.0 removed completely. You will have to use ssh-rsa on most older network gear. On modern gear, use `ssh-ed25519`, `rsa-sha2-512`, or `rsa-sha2-256`, and watch vendor roadmaps for FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) host/certificate support.

----------------------------------------------------------------

You can do a search on the Internet for current algorithms. But, you will find that a lot of network devices don't support modern cryptographic algorithms. Some notable exceptions that support modern ciphers are:

- Aruba CX version 10.07 and newer
- Juniper Junos version 18.2R1.9 or higher
- Cisco IOS version 15.2(7)E2 or higher
- Cisco IOS-XE 17.2.x or later

----------------------------------------------------------------

### Separating "AI Cracks Crypto" Headlines from Switch Reality

If you've been bombarded with headlines claiming "AI cracked encryption," take a breath—and don't blindly nuke your management access based on a LinkedIn post. The November/December 2026 advisories and vendor statements tied AI-assisted math research and post-quantum (PQC) urgency together, sparking plenty of alarm even as government and independent assessments noted there is no immediate, widespread break of production crypto in the wild.

The [Defensive Security Podcast - AI vs Encryption](https://pca.st/episode/4171ffed-0d88-4ff4-b36b-640fec9c8e4e) and [Defensive Security Podcast - AI Breaks Encryption? Not So Fast](https://pca.st/episode/18ae9c20-5531-4322-9f9a-369e9d41220b) are two great Podcasts explaining what AI actually did. The URLs are for Pocketcasts. It's available on IOS and Android.

For a network engineer, the translation is straightforward:

- **Treat "AI broke crypto" as a roadmap trigger, not an emergency outage:** Even when executives call the shift urgent or float labels like "post-AI," you still have to live with vendor release trains, FIPS modes, and hardware limits.
- **Fix what is actually broken on the box first:** Before chasing bleeding-edge KEX drafts, kill `ssh-dss`, retire SHA-1/MD5 MACs, drop CBC modes where the platform allows, and stop leaving wildcard legacy fallbacks in `~/.ssh/config`.
- **Verify negotiation before locking yourself out:** Run `ssh -Q` / `ssh -G` / `ssh -vvvv` and keep console or out-of-band access handy whenever you tighten algorithms on switches.

----------------------------------------------------------------

### How to configure the algorithms

This is not an exhaustive tutorial. It's here to give you an idea of how to configure ssh algorithms for your base template.

**Aruba CX**

```bash
ssh ciphers chacha20-poly1305@openssh.com aes256-gcm@openssh.com aes256-ctr
ssh host-key ed25519
ssh host-key-algorithms ssh-ed25519 ecdsa-sha2-nistp521
ssh key-exchange-algorithms curve25519-sha256 ecdh-sha2-nistp256 diffie-hellman-group-exchange-sha256
ssh macs hmac-sha2-256-etm@openssh.com hmac-sha2-512-etm@openssh.com hmac-sha2-256 hmac-sha2-512
ssh public-key-algorithms rsa-sha2-512 rsa-sha2-256 ssh-ed25519
ssh maximum-auth-attempts 5
```

----------------------------------------------------------------

The Aruba CX firmware has rock solid cryptographic algorithms out of the box. See [Reference SSH History](index.md#ssh-history) in the references below for the exact algorithms. For a table of ssh server commands, see the [Aruba CX SSH server commands](keys-aruba-cx.md#aruba-cx-ssh-server-commands) below.

----------------------------------------------------------------

**Cisco IOS**

```bash
ip ssh version 2
crypto key generate rsa modulus 4096 label SSH-KEYS
ip ssh rsa keypair-name SSH-KEYS !associate keys to SSH
ip ssh server algorithm encryption aes256-ctr aes192-ctr aes128-ctr
ip ssh server algorithm mac hmac-sha2-256 hmac-sha2-512
no ip ssh server algorithm mac hmac-sha1
no ip ssh server algorithm mac hmac-sha1-96
ip ssh authentication-retries 5
```

----------------------------------------------------------------

**Cisco IOS XE**

```bash
ip ssh version 2
crypto key generate rsa modulus 4096 label RSA4096_SSH_KEY
ip ssh rsa keypair-name RSA4096_SSH_KEY !associate keys to SSH
ip ssh server algorithm authentication keyboard
ip ssh server algorithm mac hmac-sha2-512-etm@openssh.com hmac-sha2-256-etm@openssh.com hmac-sha2-512 hmac-sha2-256
ip ssh server algorithm encryption aes256-gcm aes256-ctr
ip ssh server algorithm kex curve25519-sha256 ecdh-sha2-nistp521 ecdh-sha2-nistp384
ip ssh server algorithm hostkey rsa-sha2-512 rsa-sha2-256
ip ssh server algorithm publickey ecdsa-sha2-nistp521 ecdsa-sha2-nistp384 ssh-ed25519
ip ssh authentication-retries 5
```

----------------------------------------------------------------

**Juniper**

```bash
set system services ssh protocol-version v2
set system services ssh ciphers aes256-gcm@openssh.com
set system services ssh ciphers aes256-ctr
set system services ssh macs hmac-sha2-512-etm@openssh.com
set system services ssh macs hmac-sha2-256-etm@openssh.com
set system services ssh macs hmac-sha2-512
set system services ssh macs hmac-sha2-256
set system services ssh hostkey-algorithm ssh-ed25519
```

----------------------------------------------------------------

## IOS-XE Ciphers

- From Cisco IOS XE Release 17.10, the Secure Shell Version 1.99 is not supported.
- From Cisco IOS XE Release 17.10, the minimum RSA key pair size must be 2048 bits.
- From Cisco IOS XE Release 17.11, if you want to continue using the weak RSA key, disable CSDL compliance on the device using the `crypto engine compliance shield disable` command, and reboot.

### Secure Shell Version 2

The configuration for the SSH Version 2 server is similar to the configuration for SSH Version 1. The `ip ssh version` command defines the SSH version to be configured. If you do not configure this command, SSH by default runs in compatibility mode; that is, both SSH Version 1 and SSH Version 2 connections are honored. **DO NOT USE** compatibility mode!

The `ip ssh rsa keypair-name` command enables an SSH connection using the Rivest, Shamir, and Adleman (RSA) keys that you have configured. Previously, SSH was linked to the first RSA keys that were generated (that is, SSH was enabled when the first RSA key pair was generated). This behavior still exists, but by using the `ip ssh rsa keypair-name` command, you can overcome this behavior and select the key you want to use.

If you configure the `ip ssh rsa keypair-name` command with a key pair name, SSH is enabled if the key pair exists or SSH will be enabled if the key pair is generated later. If you use this command to enable SSH, you are not forced to configure a `hostname` and a `domain name`, which was required in SSH Version 1 of the Cisco software.

----------------------------------------------------------------

### Supported Algorithms

| Supported Algorithms | Default                                                                                                                                                                                                                               |                Non-Default                |
|:--------------------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------:|
| Encryption           | chacha20-poly1305@openssh.com <br> aes128-gcm@openssh.com <br> aes256-gcm@openssh.com <br> aes128-gcm <br> aes256-gcm <br> aes128-ctr <br> aes192-ctr<br>  aes256-ctr                                                                                    | aes128-cbc <br> aes192-cbc <br> aes256-cbc <br> 3des-cbc |
| HMAC                 | hmac-sha2-256-etm@openssh.com <br> hmac-sha2-512-etm@openssh.com                                                                                                                                                                       | hmac-sha1 <br> hmac-sha2-256 <br> hmac-sha2-512     |
| Host Key             | rsa-sha2-512 <br> rsa-sha2-256 <br>ssh-rsa                                                                                                                                                                                                | x509v3-ssh-rsa                            |
| KEX DH Group         | curve25519-sha256 <br> curve25519-sha256@libssh.org <br> ecdh-sha2-nistp256 <br> ecdh-sha2-nistp384 <br> ecdh-sha2-nistp521 <br> diffie-hellman-group14-sha256 <br> diffie-hellman-group16-sha512                                                     | diffie-hellman-group14-sha1               |
| Public Key           | ssh-rsa <br> ecdsa-sha2-nistp256 <br> ecdsa-sha2-nistp384 <br> ecdsa-sha2-nistp521 <br> ssh-ed25519 <br> x509v3-ecdsa-sha2-nistp256 <br> x509v3-ecdsa-sha2-nistp384 <br> x509v3-ecdsa-sha2-nistp521 <br> rsa-sha2-256 <br> rsa-sha2-512 <br> x509v3-rsa2048-sha256 | x509v3-ssh-rsa                            |
