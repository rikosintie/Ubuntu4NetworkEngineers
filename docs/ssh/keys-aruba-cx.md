# Using the keys with an Aruba CX switch

The Aruba CX switches are easy to set up for SSH and public key access. They support strong cipher suites and it's easy to reset the cipher suite if you remove some and your client can't connect. I personally think they set the standard for how the SSH server implementation should be done on network devices.

## Initial setup

In the Cisco section above we configured NTP, and the user accounts before setting up SSH. You need to do the same for the Aruba CX.

You need to decide which VRF to enable the server on. In this example, we will use the mgmt vrf. Use the following command to enable the ssh server:

```bash
ssh server vrf mgmt
```

When an SSH server is enabled on a VRF for the first time, host-keys are generated. Keeping with the "Aruba sets the standard for ssh" theme, the default RSA key is 4096 bits!

!!! note
    If the host-key of the given type exists, a warning message is displayed with a request to overwrite the previous host-key with the new key. That isn't a problem as far as setting up ssh, but keep in mind that if you have connected before, the client will complain that the key has changed.

If that happens you will see the following message:

```bash linenums='1' hl_lines='1'
ssh 192.168.10.233
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:fImGI4bZxLw7eRKZ1Sz5PJPLVGy...J3W4.
Please contact your system administrator.
Add correct host key in /home/mhubbard/.ssh/known_hosts to get rid of this message.
Offending RSA key in /home/mhubbard/.ssh/known_hosts:200
  remove with:
  ssh-keygen -f "/home/mhubbard/.ssh/known_hosts" -R "192.168.10.233"
Host key for 192.168.10.233 has changed and you have requested strict checking.
Host key verification failed.
```

You can copy/paste the following into the terminal to remove the old host:

```bash linenums='1'
ssh-keygen -f "/home/mhubbard/.ssh/known_hosts" -R "192.168.10.233"
```

On macOS you don't get the command to delete the old key but it does give you the line number in the `~/.ssh/config` file that you need to delete.

## Viewing the host-keys

```bash linenums='1' hl_lines='1 8'
show ssh host-key ?
  ecdsa    Show SSH server ECDSA host-key.
  ed25519  Show SSH server ED25519 host-key.
  rsa      Show SSH server RSA host-key.

To Show all keys

show ssh host-key

Key Type : ECDSA     Curve : ecdsa-sha2-nistp256
ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBEcAjbbHW7bUnubX5SFZJ31Tkgs5dDSXMxyrXFFVC8P+rm48GQ75WIvxp4mPFFsmkJoi5OhuAA+rTncTXl3bAYM= root@switch


Key Type : ED25519
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOV1JvayGmBsryg+uyR/fKwABQ5jllra6mBRnc1pwprY


Key Type : RSA       Key Size : 4096
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQCpG5P1MQOp1q98++nLoVMnwwZFsYgapfB/akN44rJ+ULOusPX95+sGCDl33kBebzeA0+AbkvBNetZRWJ7J+CBihpQ9f9ms6jS4wb1GtlV/HlP9JbpYEPIfCH9HxKHThuMLd36K/UeDkaZo4B22l8DJBIJrYl5T5hVZ73VBqdf7O/UsC9gUGZSDp7nXmCFWc38x8CW6+VBNo0K7MsHHff7ajLAi6lfrlbSOOn/Xzls3eil9bX0uzL69biflyA6y7ESnMX7PFijOoYqz2hp0cxk4La0NSJbRi+efbUyyaZ/0/xYUcnrv/QXYvCPGZEfDOycyBYgtgVD942OO+OZC3NB5jRb6QtIlb+tbw43yGcDdQiFrPUi3cxZlvnUr/CCVrnSaNEj4yliQ+QF9tLG5ap+cbAxW8I6ofy/eX6xvIuNf43ycilN+E/OJbPTvW4lndTATDeyNhHeIrPae87x0Cx0x2sHEi5dXgJdl/IQlrJFNLqydJQq1DSazVSaG7Zfd12a/9XW0fm/1InS/rQ5gd9Rot4Ou/VtNO1+v7CyAG2aaPKLaYSi4jfbCB7NFrbSlqdzLP4ODVzsWZg6CNk9bqmAb/eKaMCXK2u4w0rKVPcQJ5yYWThmAb6X2SUEi3mbGZzOEko2T9uSHpPch1EOJ6gmPkJ7kt53x2fDfbpTcUoBTEw==
```

## List the enabled auth methods

Before adding our public key check to make sure publickey authentication is enabled. Public Key Authentication is enabled by default.

```bash linenums='1' hl_lines='1'
show ssh authentication-method
 SSH publickey authentication  : Enabled
 SSH password authentication   : Enabled
 SSH two factor authentication : Disabled
```

Public key authentication can be enabled/disabled using the following:

```bash linenums='1' hl_lines='1'
no ssh public-key-authentication
ssh public-key-authentication
```

## Add your public key

This is where the Aruba shines! You need to display the public key on your laptop and copy it to the clipboard. In the [Creating SSH Keys](keys.md#creating-ssh-keys) section we created id_custom_25519, you can use the following commands to view that public key on your computer and copy it to the Aruba:

```bash linenums='1' hl_lines='1'
gnome-text-editor id_custom_25519.pub
CX-10-10(config)# user mhubbard authorized-key ssh-ed25519 AAAAC3NzaC1...FC8 mhubbard@HP8600-2328.local-2024-07-08
end
write mem
```

## View the public key

In this example, I have copied the public keys from my Linux and Mac laptops:

```bash linenums='1' hl_lines='1'
CX-10-10# show user mhubbard authorized-key

1. ed25519 AAAAC3NzaC1lZDI1NTE5...uxn mhubbard@1S1K-G5-5587-2024-07-08

2. Key Type : ED25519
ssh-ed25519 AAAAC3NzaC1lZDI1NT...KFC8 mhubbard@HP8600-2328.local-2024-07-08
```

That's all that's needed to setup pulic key login on the Aruba CX switches!

## List logged in users

I logged into the switch from my Linux and Mac laptops:

```text linenums='1' hl_lines='1'
show ssh server sessions all-vrfs

SSH sessions on VRF default :
    IPv4 SSH Sessions :
        Server IP        : 192.168.10.233
        Client IP        : 192.168.10.106
        Client Port      : 64407

        Server IP        : 192.168.10.233
        Client IP        : 192.168.10.130
        Client Port      : 42954

    IPv6 SSH Sessions :
        IPv6 session does not exist.
```

## Configure Key Exchange

The default key exchange algorithms are good but `diffie-hellman-group14-sha1` is available. Since I'm using Ubuntu 24.04 and this switch is in my lab I changed the algorithms using the following. Notice that no comma is used between the algorithms.:

```bash linenums='1' hl_lines='1'
ssh key-exchange-algorithms curve25519-sha256 curve25519-sha256@libssh.org ecdh-sha2-nistp256 ecdh-sha2-nistp384`
```

## Configure MACs

MAC stands for  message authentication code. In SSH it's actually HMAC, or Hash Message Authentication code. The default MACs are good but it does include `hmac-sha1` which is weak. Since I'm using Ubuntu 24.04 and this switch is in my lab I changed the MACs using the following. Notice that no comma is used between the macs.:

```bash linenums='1' hl_lines='1'
ssh macs hmac-sha2-256-etm@openssh.com hmac-sha2-512-etm@openssh.com hmac-sha1-etm@openssh.com hmac-sha2-256 hmac-sha2-512
```

## Configure the Public Key Algorithms

Again, the default public key algorithms are good but it does include ssh-rsa with is weak.  Since I'm using Ubuntu 24.04 and this switch is in my lab I changed the MACs using the following. I shortened the list substantially, and I really would just use the ssh-ed-25519 if I had all modern clients in my organization. Notice that no comma is used between the algorithms.:

```bash linenums='1' hl_lines='1'
ssh public-key-algorithms rsa-sha2-512 ecdsa-sha2-nistp256 ecdsa-sha2-nistp384 ecdsa-sha2-nistp521 ssh-ed25519
```

## Final SSH ciphers

Here is what the final ssh server configuration looks like. Notice that Aruba doesn't even offer ssh v1, version 2 has been available since 2006. I have no ideas why Cisco and others still ship it.

```bash linenums='1' hl_lines='1'
CX-10-10# show ssh server

SSH server configuration on VRF default :

    IP Version        : IPv4 and IPv6        SSH Version          : 2.0
    TCP Port          : 22                   Grace Timeout (sec)  : 60
    Max Auth Attempts : 6

    Ciphers:
    chacha20-poly1305@openssh.com, aes128-ctr, aes192-ctr, aes256-ctr,
    aes128-gcm@openssh.com, aes256-gcm@openssh.com

    Host Key Algorithms:
    ssh-ed25519, ecdsa-sha2-nistp521

    Key Exchange Algorithms:
    curve25519-sha256, curve25519-sha256@libssh.org, ecdh-sha2-nistp256,
    ecdh-sha2-nistp384

    MACs:
    hmac-sha2-256-etm@openssh.com, hmac-sha2-512-etm@openssh.com,
    hmac-sha1-etm@openssh.com, hmac-sha2-256, hmac-sha2-512

    Public Key Algorithms:
    rsa-sha2-512, ecdsa-sha2-nistp256, ecdsa-sha2-nistp384, ecdsa-sha2-nistp521,
    ssh-ed25519
```

## Reset cipher suites

You can reset individual cipher components or run all of these to get back to factory default settings.

```bash linenums='1' hl_lines='1'
no ssh ciphers
no host-key-algorithms
no key-exchange-algorithms
no ssh macs
no ssh public-key-algorithms
```

## Aruba CX SSH server commands

The following commands cover everything you need to do to configure ssh.

| Task | Command | Example|
| :----- | :-------------- | : -----------|
| Enabling the SSH server | ssh server vrf | ssh server vrf default |
| Disabling the SSH server | no ssh server vrf | no ssh server vrf default |
| Clearing the list of trusted SSH servers for your user account | ssh known-host remove | ssh known-host remove 192.168.10.130 |
Configuring SSH to use a set of ciphers | ssh ciphers | ssh ciphers `chacha20-poly1305@openssh.com` aes256-ctr aes256-cbc |
|Configuring SSH to use a set of host key algorithms | ssh host-key-algorithms | ssh host-key-algorithms ssh-rsa ssh-ed25519 ecdsa-sha2-nistp521 |
| Configuring SSH to use a set of MACs | ssh macs | ssh macs hmac-sha2-256 hmac-sha2-512 |
| Configuring SSH to use a set of key exchange algorithms | ssh key-exchange-algorithms | ssh key-exchange-algorithms ecdh-sha2-nistp256 |
| Configuring SSH to use a set of public key algorithms | ssh public-key-algorithms | ssh public-key-algorithms x509v3-ssh-rsa ssh-rsa rsa-sha2-256 |
| Showing the SSH server configuration | show ssh server | show ssh server all-vrfs |
| Showing the active SSH sessions | show ssh server sessions | show ssh server sessions all-vrfs |
| Showing the SSH server host keys | show ssh host-key | show ssh host-key ecdsa |
| Show state of local password-based (for SSH) and SSH public key authentication | show ssh authentication-method | show ssh authentication-method |
| Copying the client SSH public key into the key list | user authorized-key | user admin authorized-key ssh-ed25519 AAAAC3NzaC1lZD...uxn mhubbard@1S1K-G5-5587-2024-07-08 |
| Removing SSH public keys from the key list | user authorized-key | no user admin authorized-key 2 |
| Showing the SSH client public key list | show user | show user admin authorized-key |
| Configuring SSH idle session timeout | cli-session | <ul><li>switch(config)# cli-session</li><li> switch(config-cli-session)# timeout 20</li></ul> |
