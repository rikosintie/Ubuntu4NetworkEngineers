# Troubleshooting SSH

## Debugging SSH connections

You can use the -v switch to debug the SSH connection. You can repeat the v up to 4 times - -vvvv. Each extra v adds more details to the output.

----------------------------------------------------------------

## Common OpenSSH errors

| OpenSSH Error Message | Root Cause | `~/.ssh/config` Fix |
| :--- | :--- | :--- |
| `Unable to negotiate with <IP>: no matching key exchange method found. Their offer: diffie-hellman-group14-sha1...` | The switch only supports legacy SHA-1 Diffie-Hellman key exchange methods disabled in modern OpenSSH. | `KexAlgorithms +diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha1,diffie-hellman-group1-sha1` |
| `Unable to negotiate with <IP>: no matching host key type found. Their offer: ssh-rsa` | OpenSSH 8.8+ disables SHA-1 RSA host key signatures (`ssh-rsa`) by default. `ssh-dss` is completely gone. | `HostKeyAlgorithms +ssh-rsa` |
| `Unable to negotiate with <IP>: no matching MAC found. Their offer: hmac-sha1,hmac-sha1-96` | The switch only advertises legacy SHA-1 Message Authentication Codes. | `MACs +hmac-sha1,hmac-sha1-96` |
| `Unable to negotiate with <IP>: no matching cipher found. Their offer: aes128-cbc,3des-cbc...` | The switch only supports deprecated CBC-mode block ciphers (usually older IOS 12.x/15.0 builds). | `Ciphers +aes128-cbc,aes192-cbc,aes256-cbc,3des-cbc` |
| `Permission denied (publickey)` (or `Too many authentication failures`) | OpenSSH is offering too many keys from `ssh-agent` or rejecting SHA-1 RSA user key signatures (`ssh-rsa`). | Add `IdentityFile ~/.ssh/<key>`, `IdentitiesOnly yes`, and `PubkeyAcceptedAlgorithms +ssh-rsa` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | The private key file permissions are readable by group or other users (`644` instead of `600`). | Run `chmod 600 ~/.ssh/<private_key>` |

----------------------------------------------------------------

### Too many authentication failures

This one can be throw you off. I seems like you typed the password too many times but you only typed it once. You can use `ssh -vvvv user@host` to see the keys being offered. That is another reason to set up the [~/.ssh/customers](secure-by-default.md#per-customer) directory and keep keys separated by customer.
