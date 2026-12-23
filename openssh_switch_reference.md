# OpenSSH Configuration & Switch Public-Key Reference

## Table of Contents

- [Reference `~/.ssh/config`](#reference-sshconfig)
- [Algorithm-by-Algorithm Verification (Cisco IOS 15.2)](#algorithm-by-algorithm-verification-cisco-ios-152)
- [SSH Cryptographic Terminology Glossary](#ssh-cryptographic-terminology-glossary)
- [Switch-Side Public Key Setup (Cisco IOS, Aruba AOS-CX & Aruba AOS-S)](#switch-side-public-key-setup-cisco-ios-aruba-aos-cx--aruba-aos-s)
- [Troubleshooting Quick-Reference](#troubleshooting-quick-reference)
- [CLI Verification & Debugging](#cli-verification--debugging)

---

## Reference `~/.ssh/config`

```ssh-config
# ==============================================================================
# Specific Services & Named Hosts
# ==============================================================================
Host github.com
    User git
    IdentityFile ~/.ssh/id_github
    IdentitiesOnly yes

Host c3850
    HostName 192.168.10.253
    user mhubbard
    Port 22
    HostKeyAlgorithms ssh-rsa
    KexAlgorithms diffie-hellman-group14-sha1

Host myserver
    HostName ubuntu-server.pu.pri
    User mhubbard
    Port 10022
    IdentityFile ~/.ssh/id_rsa
# ==============================================================================
# Jockey Club (10.100.*.*)
# ==============================================================================
Host jockey-* 10.100.*.*
    User mhubbard
    IdentityFile ~/.ssh/Jockey_4096
    IdentitiesOnly yes

# ==============================================================================
# Host-Specific Overrides
# ==============================================================================
Host 192.168.10.111
    User pi

Host 192.168.10.253
    IdentityFile ~/.ssh/id_rsa
    AddKeysToAgent yes

Host 10.20.1.1 10.20.1.2 10.20.1.3 10.20.1.5 10.20.1.6 10.20.1.8 10.20.1.9
    Ciphers 3des-cbc

# ==============================================================================
# Global Defaults (Must Remain at Bottom)
# ==============================================================================
Host *
    KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
    MACs +hmac-sha1,hmac-sha1-96
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
```

### Hostnames in config

The second entry in `~/.ssh/config` is `Host myserver`. I can ssh to it using:

```ios
$ ssh myserver
Enter passphrase for key '/Users/mhubbard/.ssh/id_ed25519':
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 6.8.0-155-generic x86_64)
```

It automatically selects the right ssh key, port, and passes my username.

---

## Algorithm-by-Algorithm Verification (Cisco IOS 15.2)

| `show ip ssh` | Switch Offers | OpenSSH Client Config |
| :--- | :--- | :--- |
| **Encryption Algorithms** | `aes128-ctr`, `aes192-ctr`, `aes256-ctr` | **No directive needed.** All three CTR ciphers are enabled by default in OpenSSH. |
| **KEX Algorithms** | `diffie-hellman-group-exchange-sha1`, `diffie-hellman-group14-sha1` | **`KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1`** — Appends legacy SHA-1 key exchange algorithms in `Host *` while keeping modern KEX defaults first. |
| **MAC Algorithms** | `hmac-sha1`, `hmac-sha1-96` | **`MACs +hmac-sha1,hmac-sha1-96`** — Required because modern OpenSSH disables SHA-1 MACs by default. |
| **Hostkey Algorithms** | `x509v3-ssh-rsa`, `ssh-rsa` | **`HostKeyAlgorithms +ssh-rsa`** — Required because modern OpenSSH disables SHA-1 `ssh-rsa` host keys by default. |
| **Authentication Publickey** | `x509v3-ssh-rsa`, `ssh-rsa` | **`PubkeyAcceptedAlgorithms +ssh-rsa`** — Required so OpenSSH can sign with your RSA key using SHA-1. |

---

## SSH Cryptographic Terminology Glossary

| SSH Term | Plain-English Explanation | Why Legacy `+` Overrides Are Needed |
| :--- | :--- | :--- |
| **Encryption Algorithms** (Ciphers) | Scrambles the SSH session traffic after login so anyone capturing packets on the network cannot read commands or passwords. | Older switches often only support `aes128-ctr`, `aes192-ctr`, or `aes256-ctr` (which OpenSSH still enables by default), whereas very old devices may rely on deprecated `3des-cbc` or `aes*-cbc` ciphers. |
| **KEX Algorithms** (Key Exchange) | Lets your laptop and the switch securely generate a shared secret key over an untrusted network before encryption begins. | Modern OpenSSH disables SHA-1 key exchanges (`diffie-hellman-group14-sha1`, `group-exchange-sha1`, `group1-sha1`) due to collision weaknesses, so `+` re-enables them for older Cisco IOS builds. |
| **MAC Algorithms** (Message Authentication Code) | Adds a cryptographic checksum to every packet to prove the data was not altered or corrupted in transit. | Modern OpenSSH defaults to SHA-2 MACs (`hmac-sha2-256`/`512`) and disables legacy `hmac-sha1` and `hmac-sha1-96`, requiring `+` to negotiate integrity checks with older switches. |
| **Hostkey Algorithms** | Verifies the switch's identity using its unique public key so your SSH client knows it is connecting to the real switch and not a spoofed device. | OpenSSH 8.8+ disabled SHA-1 RSA host key signatures (`ssh-rsa`) by default, so `HostKeyAlgorithms +ssh-rsa` allows your client to verify older switches that lack `rsa-sha2-256`/`512`. |
| **Authentication Publickey** | Proves your identity to the switch using your private SSH key instead of typing a password. | Modern OpenSSH disables SHA-1 signatures for RSA user keys (`ssh-rsa`) by default, so `PubkeyAcceptedAlgorithms +ssh-rsa` lets your client sign login challenges for older IOS devices. |

---

## Public Key Setup (Cisco IOS, Aruba AOS-CX & Aruba AOS-S)

### 1. Cisco IOS / IOS-XE (`ip ssh pubkey-chain`)

Cisco IOS requires RSA keys (`ssh-rsa`) and enforces a **254-character line limit** on the CLI, so long public keys (such as 4096-bit RSA) must be wrapped before pasting into `key-string`.

#### Step 1: Prepare the Public Key on Your Workstation

**Wrap the public key into 72-character lines:**

  ```bash
  fold -b -w 72 ~/.ssh/hubbard.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCZ/1dtbHYggNpwAKQazPUwoyfMdJK5POdq
udUaNuFBO+hjZRIc6Zl0kPeKLBrJsKruIiH6s35rKPbh0vgWZ4J6chIt6y09WgLi6VD1266b
F6aOm8WkdRphHGKgNLF6Xcd317VRDUWGjd1N5ESiG5FNuN9YEz/enuBis58kDz97CBxZ9Srf
pF7npG6llLObFtxbjR0sAD08CGtRsOocSN6gsx58dE33jQThdRTV7epKORItiCIouiYTfW/q
G1UwkprfxMgZuN6mZkfUK3Wel9ELituip+ThuCQkSbs9BvhFYGZvuBOO1JwsvjwebL6k7nXz
vmoLRhT+7juHjvGQlmLpQlcnVDfZVN/3ZmkKyJicGeB43XxKOP6PPjpk7DkFVvsMn8iUKQvz
aQFIgaEUbBLrP+yhgHLgawEy2Bv6+ld3ryyYn1pN4mhOebwRTvNdx7ngzne80h6UhmRe0T8w
vXll1Umhz1El1cXkw3FwJ46ZdjLVZlF4ksAsK5Cct+ko0UE= mhubbard@HP8600-4.local
  ```

Copy the entire output including `ssh-rsa` and `mhubbard@HP8600-4.local`.

**Verify the MD5 fingerprint (optional, to match the switch's `key-hash` entries):**

  ```bash
  ssh-keygen -E md5 -lf ~/.ssh/hubbard.pub | awk '{print $2}' | sed 's/MD5://;s/://g' | tr 'a-f' 'A-F'
88B65E61B52F0E23D695C01DEA2E87D3
  ```

#### Step 2: Apply the Key on the Cisco Switch

Cisco automatically converts the pasted `key-string` into a `key-hash` line in the running configuration. After the first switch is configured, you can use the `key-hash` instead of the public key.

```ios
configure terminal
ip ssh version 2
ip ssh pubkey-chain
username mhubbard
key-string
<paste wrapped 72-column lines from fold output here>
exit
exit
exit
end
write memory
```

- **To remove an old or orphaned key hash:**

Display the existing `key-hash`:

```ios
LAB_3850#show running-config | section ip ssh pubkey-chain
ip ssh pubkey-chain
  username mhubbard
   key-hash ssh-rsa 5D24EA1D261C1836E437F4E67E2CEBEB
   key-hash ssh-rsa CCA79DBB37A7EA060C781DA2767509C0
```

In this case I want to remove the key with fingerprint ending with `09c0`

  ```ios
  configure terminal
  ip ssh pubkey-chain
    username mhubbard
      no key-hash ssh-rsa CCA79DBB37A7EA060C781DA2767509C0
      exit
    exit
  end
  write memory
  ```

- **Verification command:**

```ios
LAB_3850#show running-config | section ip ssh pubkey-chain
ip ssh pubkey-chain
  username mhubbard
   key-hash ssh-rsa 5D24EA1D261C1836E437F4E67E2CEBEB
```

## Figure out what key a `key-hash` belongs to

```ios
~/.ssh ⌚ 18:36:44
$ grep -iE '5d24ea1d261c1836e437f4e67e2cebeb|cca79dbb37a7ea060c781da2767509c0' <(
  for f in ~/.ssh/*.pub; do
    printf '%s: ' "$f"
    ssh-keygen -l -E md5 -f "$f" | awk '{print $2}' | tr -d ':'
  done
)
/Users/mhubbard/.ssh/id_custom_rsa.pub: MD5cca79dbb37a7ea060c781da2767509c0
/Users/mhubbard/.ssh/id_rsa-4096.pub: MD55d24ea1d261c1836e437f4e67e2cebeb
```

Change the `key-hashes` to match the ones from your switch.

If you need to verify a lot of switches do this instead:

1. Create a Fingerprints File
Save all fingerprints you want to check into a file such as switch_hashes.txt:

**Verification:**
Run wc -l switch_hashes.txt and confirm the line count matches the number of fingerprints you pasted.
2. Match All ~/.ssh/*.pub Keys Against the File
Run this command to normalize every fingerprint in switch_hashes.txt (lowercase, no colons) and print any matching public key file:

```bash
grep -iFf <(tr -d ':\r' < switch_hashes.txt | tr '[:upper:]' '[:lower:]' | sort -u) <(
  for f in ~/.ssh/*.pub; do
    [ -e "$f" ] || continue
    fp=$(ssh-keygen -l -E md5 -f "$f" 2>/dev/null | awk '{print $2}' | sed 's/^MD5://' | tr -d ':' | tr '[:upper:]' '[:lower:]')
    printf '%s\t%s\n' "$fp" "$f"
  done
) | awk -F'\t' '{print $2 "  (" $1 ")"}'
```

**Verification:**
Each matching line outputs the .pub file path and its normalized 32-character hex MD5 hash; if nothing prints, none of your local ~/.ssh/*.pub keys match any entry in switch_hashes.txt.

### Create a bash script

I you do this often it will be better to create a script.

1. Create a plain text file `key-match.sh` in ~/.ssh.
2. Paste this into it:

```bash
grep -iFf <(tr -d ':\r' < switch_hashes.txt | tr '[:upper:]' '[:lower:]' | sort -u) <(
  for f in ~/.ssh/*.pub; do
    [ -e "$f" ] || continue
    fp=$(ssh-keygen -l -E md5 -f "$f" 2>/dev/null | awk '{print $2}' | sed 's/^MD5://' | tr -d ':' | tr '[:upper:]' '[:lower:]')
    printf '%s\t%s\n' "$fp" "$f"
  done
) | awk -F'\t' '{print $2 "  (" $1 ")"}'
```

3. Save and close the file
4. Make it executable - `chmod +x key-match.sh`
5. Run it:

```bash
./key-match.sh
/Users/mhubbard/.ssh/id_custom_rsa.pub  (cca79dbb37a7ea060c781da2767509c0)
/Users/mhubbard/.ssh/id_rsa-4096.pub  (5d24ea1d261c1836e437f4e67e2cebeb)
```

---

### 2. HPE Aruba AOS-CX (`user <username> authorized-key`)

Aruba AOS-CX supports up to **32 public keys per local user** and accepts modern **ED25519**, **ECDSA**, or **RSA** keys in standard single-line OpenSSH `.pub` format without wrapping.

#### Step 1: Print the Single-Line Public Key on Your Workstation

```bash
cat ~/.ssh/id_custom_25519.pub
```

#### Step 2: Apply the Key on the Aruba AOS-CX Switch

Paste the entire `.pub` line (key type, base64 payload, and optional comment) directly after `authorized-key`:

```text
configure terminal
ssh server vrf default
user mhubbard authorized-key ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... mhubbard@workstation
end
write memory
```

- **To view installed keys and their assigned key ID numbers (`1`–`32`):**

  ```text
  show user mhubbard authorized-key
  ```

- **To remove a specific key by ID number (or omit the ID to remove all keys):**

  ```text
  configure terminal
  no user mhubbard authorized-key <KEYNUM>
  end
  write memory
  ```

---

### 3. HPE Aruba AOS-S / ProCurve (`ip ssh public-key`)

Aruba AOS-S (ProCurve) uses privilege-level key stores (`manager` or `operator`) rather than per-user keychains and requires **RSA** or **DSA** public keys (up to 10 keys per privilege level).

#### Method A: Direct CLI Paste (AOS-S 16.01+)

Paste the entire single-line OpenSSH `.pub` string wrapped in single quotes (`'...'`):

```text
configure terminal
ip ssh version 2
aaa authentication ssh login public-key local
aaa authentication ssh enable public-key local
ip ssh public-key manager 'ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ... mhubbard@workstation'
write memory
```

#### Method B: File Transfer via SCP or TFTP (Older Firmware / Bulk Deployment)

1. **Enable SCP file transfer and public-key login on the switch:**

   ```text
   configure terminal
   ip ssh filetransfer
   aaa authentication ssh login public-key local
   aaa authentication ssh enable public-key local
   end
   ```

2. **Copy the `.pub` file from your workstation via SCP (overwrites existing keys) or pull via TFTP (`append` preserves existing keys):**

   ```bash
   # From workstation via SCP (replaces manager authorized_keys):
   scp ~/.ssh/id_rsa.pub manager@<SWITCH_IP>:/ssh/mgr_keys/authorized_keys
   ```

   ```text
   ! Or from the switch CLI via TFTP (appends to existing manager keys):
   copy tftp pub-key-file <TFTP_SERVER_IP> id_rsa.pub manager append
   write memory
   ```

- **Verification & Removal Commands:**

  ```text
  show crypto client-public-key
  no ip ssh public-key manager
  ```

---

## Troubleshooting Quick-Reference

| OpenSSH Error Message | Root Cause | `~/.ssh/config` Fix |
| :--- | :--- | :--- |
| `Unable to negotiate with <IP>: no matching key exchange method found. Their offer: diffie-hellman-group14-sha1...` | The switch only supports legacy SHA-1 Diffie-Hellman key exchange methods disabled in modern OpenSSH. | `KexAlgorithms +diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha1,diffie-hellman-group1-sha1` |
| `Unable to negotiate with <IP>: no matching host key type found. Their offer: ssh-rsa` | OpenSSH 8.8+ disables SHA-1 RSA host key signatures (`ssh-rsa`) by default. | `HostKeyAlgorithms +ssh-rsa` |
| `Unable to negotiate with <IP>: no matching MAC found. Their offer: hmac-sha1,hmac-sha1-96` | The switch only advertises legacy SHA-1 Message Authentication Codes. | `MACs +hmac-sha1,hmac-sha1-96` |
| `Unable to negotiate with <IP>: no matching cipher found. Their offer: aes128-cbc,3des-cbc...` | The switch only supports deprecated CBC-mode block ciphers (usually older IOS 12.x/15.0 builds). | `Ciphers +aes128-cbc,aes192-cbc,aes256-cbc,3des-cbc` |
| `Permission denied (publickey)` (or `Too many authentication failures`) | OpenSSH is offering too many keys from `ssh-agent` or rejecting SHA-1 RSA user key signatures (`ssh-rsa`). | Add `IdentityFile ~/.ssh/<key>`, `IdentitiesOnly yes`, and `PubkeyAcceptedAlgorithms +ssh-rsa` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | The private key file permissions are readable by group or other users (`644` instead of `600`). | Run `chmod 600 ~/.ssh/<private_key>` |

---

## CLI Verification & Debugging

Use these commands to verify how OpenSSH resolves your `~/.ssh/config` rules or to pinpoint algorithm mismatches during live connections.

### 1. Inspect Resolved Configuration Offline (`ssh -G`)

Prints the exact settings OpenSSH applies to a target host without opening a network connection.

```bash
ssh -G 10.100.126.253 | grep -E "^(user|identityfile|identitiesonly|kexalgorithms|macs|hostkeyalgorithms|pubkeyacceptedalgorithms|ciphers) "
```

- **What to check:**

Confirm `identityfile` points to the intended private key, `identitiesonly` is `yes`, and required legacy `+` algorithms appear at the end of their respective lists.

### 2. Trace Live Handshake & Key Negotiation (`ssh -vvv`)

Prints verbose debugging output during a live connection attempt to show which algorithms and keys are offered and accepted.

```bash
ssh -vvv 10.100.126.253
```

**Key debug lines to look for:**

  - `debug1: Reading configuration data /home/<user>/.ssh/config` — Confirms your config file loaded and shows which `Host` blocks matched.
  - `debug1: kex: algorithm:` / `host key algorithm:` — Confirms the exact KEX, host key, cipher, and MAC negotiated with the switch.
  - `debug1: Offering public key:` — Shows each key presented to the switch; if multiple unintended keys appear before your target key, add `IdentitiesOnly yes`.
