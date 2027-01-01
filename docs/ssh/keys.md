# Creating and Using SSH Keys

## Creating SSH Keys

The OpenSSH client allows you to create custom SSH keys. You can create as many keys as you need. You should think about your security requirements and create SSH keys to fit the requirements. For example, if you work for a VAR or MSP, you may want to create unique keys for each customer. You can create subdirectories for different customers. For example:

`~/.ssh/customer1/`

See the section [Network Devices with legacy ciphers](client-config.md#legacy-ciphers) for an example of how to add a key to a device profile.

My current recommended public-key signing algorithm is Dan Bernstein's ED25519. To create a set of keys using ed25519, run the following in the terminal from the ~/.ssh directory:

`ssh-keygen -a 100 -f id_custom_25519 -o -t ed25519 -C "$(whoami)@$(uname -n)-$(date -I)"`

-a 100 Use 100 rounds of pbkdf2 (password based key derivation function 2).

-f name for the key pair.

-o Use the new RFC4716 key format and the use of a modern key derivation function powered by bcrypt.

-t Specifies the type of key to create. The options are:

- dsa (weak)
- ecdsa
- ecdsa‐sk
- ed25519
- ed25519‐sk
- rsa (weak)

dsa and rsa are not good choices as they are deprecated. The keys with -sk at the end are for use with physical Security Keys. See the [Yubico](tips.md#yubico-authenticator) topic later in this section for more information.

-C Specifies a comment to be added to the public key to make it easier to identify the key in the authorized_keys file of the server you connect to. This is optional. In the example:

- whoami - The username
- uname -n - The device hostname
- date -I - The year-month-day

Specify a strong passphrase when prompted. The passphrase is required anytime you use the key. If you don’t password protect the key, and an attacker gets access to the keys, they can log into any server you used them on.

Here is what the output of the command should look like:

```bash linenums="1" hl_lines="1 5 6 7"
ssh-keygen -a 100 -o -C "$(whoami)@$(uname -n)-$(date -I)" -f id_custom_25519 -t ed25519
Generating public/private ed25519 key pair.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in id_custom_25519
Your public key has been saved in id_custom_25519.pub
The key fingerprint is:
SHA256:4alqMRHMO/O91aJjlON2NLOUVcwZ5WLBVpcIaOFKylw mhubbard@1S1K-G5-5587-2024-07-11
The key's randomart image is:
+--[ED25519 256]--+
|   o     .o..++==|
|    +   .o   .B+.|
|     o Eo.   oo .|
|    B +..o  .. . |
|     O oS. +     |
|    o ..= O .    |
|     o.o B =     |
|    ..  B o      |
|   ..  o o       |
+----[SHA256]-----+
```

Here is what the public key looks like with the comment:

```bash linenums="1" hl_lines="1"
cat id_custom_25519.pub
       │ File: id_custom_25519.pub
       │ ssh-ed25519·AAAAC3NzaC1lZDI1NTE5AAAAINCnTz475PiCydfW10kXIwPqpRpufeeuicoY9NLUndbt·mhubbard@1S1K-G5-5587-2024-07-11
```

You can see my username (mhubbard), hostname (1S1K-G5-5587) and date at the end.

You can replace any of the variables between the starting `"` and ending `"`. For example instead of hostname you could use `key-4-cisco`:

`"$(whoami)-key4cisco-$(date -I)"`

```bash linenums="1" hl_lines="1 4"
ssh-keygen -a 100 -f id_custom_25519  -o  -t ed25519 -C "$(whoami)-key4cisco-$(date -I)"

The key fingerprint is:
SHA256:nDm2hRdFrE7xLV3UxKh1DHEOS1C5Ftm0l/Wtqvb6OgI mhubbard-key4cisco-2024-07-24
```

----------------------------------------------------------------

### Display the existing keys on Ubuntu

!!! Note "Tip for naming keys"
    I always start my key names wih `id_`. If you don't, you will need to modify the `~/.ssh/id_*` section of the next command.

`for keyfile in ~/.ssh/id_*; do ssh-keygen -l -f "${keyfile}"; done | uniq`

- DSA or RSA 1024 bits: This is a red flag. Unsafe.
- RSA 2048: This is a yellow flag, recommended to change
- RSA 3072/4096: Good, but ED25519 is better!
- ECDSA: depends. Recommended to change
- ED25519: The best choice!

Here is what it looked like on my laptop.

```bash linenums="1" hl_lines="1"
for keyfile in ~/.ssh/id_*; do ssh-keygen -l -f "${keyfile}"; done | uniq
256 SHA256:2uWbzS9A/4dI+ZS+bM8f5q6wTqeb8vsBvylvQi5B9dE mhubbard@1S1K-G5-5587-2024-07-08 (ED25519)
256 SHA256:2XtMiDbg64rBnUXOzcFFXqwzUbbAjAO2Y9RwrWvVTB4 michael.hubbard999@gmail.com (ED25519)
4096 SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E mhubbard@1S1K-G5-5587-2024-07-11 (RSA)
2048 SHA256:YRwfm94a26cfCQZK6mT3SO29XaLoAHWJgnixN2OZDM0 mhubbard@1S1K-G5-5587 (RSA)
```

You can see the comment on the first key.

You can print the file name out by adding a print statement:

```bash linenums="1" hl_lines="1 3 5 7 9"
for keyfile in ~/.ssh/id_*.pub; do ssh-keygen -l -f "${keyfile}"; print ${keyfile}; done | uniq
256 SHA256:2uWbzS9A/4dI+ZS+bM8f5q6wTqeb8vsBvylvQi5B9dE mhubbard@1S1K-G5-5587-2024-07-08 (ED25519)
/home/mhubbard/.ssh/id_custom_25519.pub
256 SHA256:2XtMiDbg64rBnUXOzcFFXqwzUbbAjAO2Y9RwrWvVTB4 michael.hubbard999@gmail.com (ED25519)
/home/mhubbard/.ssh/id_github.pub
4096 SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E mhubbard@1S1K-G5-5587-2024-07-11 (RSA)
/home/mhubbard/.ssh/id_rsa.pub
2048 SHA256:YRwfm94a26cfCQZK6mT3SO29XaLoAHWJgnixN2OZDM0 mhubbard@1S1K-G5-5587 (RSA)
/home/mhubbard/.ssh/id_rsa_pub_2096.pub
```

### SSH Key permissions

The private key should have rw permission to only the user. No other users or groups should have any permissions. Use the following to view/set the permissions:

```bash linenums="1" hl_lines="1 6"
ls -l
-rw-------    1 mhubbard  staff   464B Jul  8 15:54 id_custom_25519
-rw-r--r--    1 mhubbard  staff   108B Jul  8 15:54 id_custom_25519.pub

If the permissions are wrong, use the following:
chmod 600 ~/.ssh/id_custom_25519
```

Here is the output using keys with 0644 instead of 0600:

```bash linenums="1" hl_lines="1 6"
ssh -i ~/.ssh/juniper_ed25519_key root@192.168.10.162
Authorized access only! Violators will be violated!
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0664 for '/home/mhubbard/.ssh/juniper_ed25519_key' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "/home/mhubbard/.ssh/juniper_ed25519_key": bad permissions
```

----------------------------------------------------------------

## Using the SSH keys

:arrow_forward: KEY TAKEAWAYS

- SSH Keys use Public Key Infrastructure (PKI) instead of usernames/passwords. Keys are more challenging to brute force than passwords.
- Linux servers are very easy to configure to use ssh keys on. The `ssh-copy-id -i ~/.ssh/id_rsa.pub <Server_IP>` command copies the public key to the server in one step.
- Hardware Security devices such as Yubico [Yubikey](https://www.yubico.com/products/security-key/) and the Google [Titan Security Key](https://store.google.com/product/titan_security_key?hl=en-US&pli=1) allow you to store your keys securely and login from any laptop or desktop.
- Many Network Devices (Cisco, Aruba, Juniper, Arista, Ubiquiti, etc.) support ssh key authentication.

----------------------------------------------------------------

Once you have keys created what do you do with them? If you support Linux servers it's very easy to copy the public key to the server. Using a Public/Private key pair instead of a password to authenticate an SSH session is popular on Linux/Unix boxes. If you spin up a Virtual Private server on Digital Ocean or Linode you will want to use keys instead of a username and password.

Digital Ocean, a Virtual Private Server (VPS) provider, has this advice on how you should log into their Droplets:  "you should use public key authentication instead of passwords, if at all possible. This is because SSH keys provide a more secure way of logging in compared to using a password alone. While a password can eventually be cracked with a brute-force attack, SSH keys are nearly impossible to decipher by brute force alone." Plus, it means you never have to type C!$c0 again!

See [Brute Forcing SSH](openssh-server.md#brute-forcing-ssh) below for an example of brute forcing ssh with nmap.

----------------------------------------------------------------

### SSH Keys with a Linux server

 Following along with our `id_custom_25519` example and an Ubuntu server at 192.168.10.223:

```c# linenums="1" hl_lines="1 19 22"
ssh-copy-id -i ~/.ssh/id_custom_25519 192.168.10.223
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/mhubbard/.ssh/id_custom_25519.pub"
The authenticity of host '192.168.10.223 (192.168.10.223)' can't be established.
RSA key fingerprint is SHA256:oKfQX+/8lwu3rfP8OMRpAfoeJo8EaOeUZ9kxMQfFNsc.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:186: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
mhubbard@192.168.10.223's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh '192.168.10.223'"
and check to make sure that only the key(s) you wanted were added.


~/.ssh ⌚ 13:19:05
$ ssh 192.168.10.223
Welcome to Ubuntu 24.04 LTS (GNU/Linux 6.8.0-35-generic x86_64)
╭─mhubbard@ubuntu-server ~
╰─$ cat ~/.ssh/authorized_keys
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGrwMtnnQo0kfjQVwcWOKx72SgsTB7Qj8FPTyyVwduxn mhubbard@1S1K-G5-5587-2024-07-08
```

You can see how the comment makes the key easy to identify in the authorized_keys file.

Since we created a passphrase for the key we are prompted for the passphrase, then logged in.

### Automatic logins

If you need to have an automated login, you can create a key without a passphrase. The actual connection is still secure, but if you lose control of the private key anyone can use it. It's one of those religious arguments that exit in security circles.

Alternatively, you can add the ssh private key to the ssh agent using the following command:

`ssh-add ~/.ssh/id_custom_ed25519`

You will be prompted for the passphrase.

#### ssh-add switches

You can find all switches using `man ssh-add`. Here I'm listing the more common switches.

- D Deletes all identities from the agent.
- d Deletes the given identities from the agent. The private key files for the identities to be deleted should be listed on the command line.
- K Load resident keys from a FIDO authenticator.
- k When loading keys into or deleting keys from the agent, process plain private keys only, skipping certificates.
- L Lists public key parameters of all identities currently represented by the agent.
- l Lists fingerprints of all identities currently represented by the agent.
- X Unlocks the agent. This asks for a password to unlock.
- x Locks the agent. This asks for a password; the password is required for unlocking the agent. When the agent is locked, it cannot be used for authentication.

Be sure to ask your security team if using the ssh-agent is permitted.

### I get an error when trying to use the key

If the login fails, rerun the ssh command with -vvvv `ssh -vvvv 192.168.10.253`. If you see a debug message `sign_and_send_pubkey: signing failed: agent refused operation` the first time you use the key enter the following:

`ssh-add` to add the default private keys to the ssh agent and

`ssh-add ~/.ssh/id_custom_ed25519` to add our custom key.

You can view the keys in the agent using:

```bash linenums="1" hl_lines="1"
ssh-add -l
4096 SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E mhubbard@1S1K-G5-5587-2024-07-11 (RSA)
4096 SHA256:569SKPB/kLsw1DqVlSV4J+bE+NYUDfY/LHNbvjvRs+o mhubbard@vectorusa.com (RSA)
```

For the first key you can see the size, 4096 bits, the fingerprint, the label we used when creating the key and the type (RSA).

### References ssh-add

- [SSH Keys for SSO: Usage, ssh-add Command, ssh-agent](https://www.ssh.com/academy/ssh/add-command)

----------------------------------------------------------------

### SSH Keys with github

Github doesn't accept username/password for repositories any longer. You will need to use a key pair and configure git to use it. I created a key pair just for github named id_github. To add it to your global git configuration:

```bash linenums="1" hl_lines="2 5"
add the key
git config --global user.signingkey ~/.ssh/id_github.pub

Display the user settings in the ~/.gitconfig file
git config --global --list
user.name=rikosintie
user.email=michael.hubbard999@gmail.com
user.signingkey=/home/mhubbard/.ssh/id_github.pub
```

Once you have the key configured in the ~/.gitconfig file you will need log into github.com, settings, SSH and GPG keys, and click "New SSH key".

----------------------------------------------------------------

### Using SSH keys with network devices

First off why would you want to use ssh keys on switches/routers/etc? With large customers you typically use Cisco ISE, Aruba Clearpass or Microsoft Network Policy Server (NPS) and authenticate to Microsoft AD.

But with smaller customers you may not have these infrastructure services available. Using SSH keys on switches/routers/etc when ISE, Clearpass or NPS isn't available is better than using local users and passwords. In this situation, over time,  the customer will usually have several different usernames and passwords across different switches and it can be a nightmare to log into all the switches.

They may not even have the credentials for all devices. In that case, you may want to use the nmap ssh-brute script. See [Brute Forcing SSH](openssh-server.md#brute-forcing-ssh) below for an example of brute forcing ssh with nmap.

If you add your public key to the network devices before deploying, at least you will be able to log in efficiently without wasting time trying different passwords. You can also give the private key to the customer and they can import it into Putty.
