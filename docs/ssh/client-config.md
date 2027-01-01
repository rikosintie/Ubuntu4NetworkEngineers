# Connecting to Network Devices

:arrow_forward: KEY TAKEAWAYS

- Ubuntu makes it easy to use SSH from the terminal
- You can create custom entries in the ssh config file for each device if needed
- You can use password authentication or public key authentication with the ssh client
- You can easily create a jump host and secure your network devices even further.

----------------------------------------------------------------

**To connect using ssh:**

- Open the terminal
- Enter the following command.

`ssh mhubbard@192.168.10.253`

Change the username and IP address to fit your device.

----------------------------------------------------------------

## Run network commands remotely

You can run commands remotely on the network device using ssh. For example, to execute `show running-configuration` use:

```c# linenums="1" hl_lines="1"
ssh 192.168.10.253 show run
(mhubbard@192.168.10.253) Password:
DECOM___MCI-KSC-SW1 line 2

Building configuration...

Current configuration : 17541 bytes
!
! Last configuration change at 23:34:18 PDT Thu Jul 4 2024 by mhubbard
! NVRAM config last updated at 16:19:00 PDT Tue Jul 9 2024
.
.
.
end
```

You can also use shell commands to get just what you need. For example, let's say I want to know what `ip ssh` commands are in the running configuration.

```c# linenums="1" hl_lines="1"
ssh 192.168.10.253 show run | grep "ip ssh"
(mhubbard@192.168.10.253) Password:
ip ssh source-interface Vlan10
ip ssh rsa keypair-name SSH-KEYS
ip ssh version 2
ip ssh dh min size 4096
ip ssh server algorithm mac hmac-sha2-256 hmac-sha2-512
ip ssh server algorithm encryption aes256-ctr aes192-ctr aes128-ctr
ip ssh server algorithm kex diffie-hellman-group14-sha1
Connection to 192.168.10.253 closed by remote host.
```

----------------------------------------------------------------

## Network Devices with legacy ciphers { #legacy-ciphers }

One problem for a network engineer is that newer versions of the OpenSSH client don’t allow weak crypto by default and most network devices have weak ciphers by default. If you are connecting to network devices from a modern version of Mac/Linux you will probably get an error and the connection will fail. You will have to customize the `~/.ssh/config` file to add the ciphers needed.

This is an example trying to connect to a Cisco 3850 IOS XE switch running 16.12.3a:

```text
Unable to negotiate with 192.168.10.253 port 22:
no matching key exchange method found. Their offer: diffie-hellman-group14-sha1
```

Here is the entry I added to `~/.ssh/config`:

Open the file using `gnome-text-editor ~/.ssh/config` and add the following:

```c# linenums="1"
Host 192.168.10.253
    KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
    MACs +hmac-sha1,hmac-sha2-256,hmac-sha2-512
    HostKeyAlgorithms +ssh-rsa
```

The `+` sign is important. It means `add the following`. Otherwise you lose the newer ciphers. More important when setting up the default host with `*`.

```bash
Host *
    KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
    MACs +hmac-sha1,hmac-sha1-96
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
```

!!! warning
    If you create a default like that you are opening up your laptop to a `downgrade attack` because it will offer any legacy ciphers that your version of OpenSSH offers! See [Secure by Default](secure-by-default.md)for a way around this.

----------------------------------------------------------------

You can add an SSH key file and a custom port for ssh if needed:

```c# linenums="1" hl_lines="5 6"
Host 192.168.10.253
    KexAlgorithms +diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
    MACs +hmac-sha1,hmac-sha2-256,hmac-sha2-512
    HostKeyAlgorithms +ssh-rsa
    IdentityFile ~/.ssh/id_rsa
    Port 45005
```

To use a specific key on the fly:
`ssh -i ~/.ssh/customer1/id_rsa  192.168.10.253`

I have run across network devices that required the ancient `dss` HostKeyAlgorithm. Add that with:
`HostKeyAlgorithms +ssh-rsa,ssh-dss`

----------------------------------------------------------------

## Using a wildcard in the config file

If you have 100s or 1000s of devices with legacy crypto it gets painful to create an entry in `~/.ssh/config` for every device. You can use a wildcard in the configuration file that will pass the same configuration to every connection. Keep in mind that the wildcard configuration applies to all devices that match the wildcard, not just network devices.

If you have a dedicated management network, for example, 192.168.10.0/24:

```c# linenums="1" hl_lines="1"
Host 192.168.10.*
    Protocol 2
    KexAlgorithms +diffie-hellman-group14-sha1,diffie-hellman-group1-sha1,diffie-hellman-group-exchange-sha1
    HostKeyAlgorithms +ssh-rsa
    MACs +hmac-sha1,hmac-sha2-256,hmac-sha2-512
    PubkeyAcceptedKeyTypes +ssh-rsa
```

The `+` sign adds the legacy ciphers but leaves the new ciphers in place. So a device that only has legacy ciphers can connect but a new device should still negotiate new ciphers.

You can use the `?` as wildcard placeholders. For example, `192.168.10.??` would match any host address with 2 digits.

You can also put multiple hosts on the same line, separated by spaces.

`host 192.168.10.* 172.16.1.*`

You can use an `*` to cover any hosts. The `~/.ssh/config` file is read top to bottom so you can place this at the bottom and have specific devices defined above it.

```bash linenums="1" hl_lines="2"
gnome-text-editor ~/.ssh/config
Host *
    Protocol 2
    KexAlgorithms +diffie-hellman-group14-sha1,diffie-hellman-group1-sha1,diffie-hellman-group-exchange-sha1
    HostKeyAlgorithms +ssh-rsa
    MACs +hmac-sha1,hmac-sha2-256,hmac-sha2-512
    PubkeyAcceptedKeyTypes +ssh-rsa
```

## Create an ssh config file for testing purposes

You can use a different configuration if you want to test changes without modifying `~/.ssh/config`. Use `-F` option, for example:

`ssh -F test-config 192.168.10.253`

## Use a different username for network access

Let's say that your laptop's username is `mhubbard` but the customer uses `vector` on all network devices. You can add the username to your config file:

```c# linenums="1" hl_lines="7"
Host 192.168.10.*
    Protocol 2
    KexAlgorithms +diffie-hellman-group14-sha1,diffie-hellman-group1-sha1,diffie-hellman-group-exchange-sha1
    HostKeyAlgorithms +ssh-rsa
    MACs +hmac-sha1,hmac-sha2-256,hmac-sha2-512
    PubkeyAcceptedKeyTypes +ssh-rsa
    User vector
```

Now list the username on my laptop

```bash linenums="1" hl_lines="2"
~/.ssh ⌚ 21:33:59
$ whoami
mhubbard
```

Log into the switch and run who:

```c# linenums="1" hl_lines="6"
$ ssh 192.168.10.253
(vector@192.168.10.253) Password:
DECOM___MCI-KSC-SW1 line 2
DECOM___MCI-KSC-SW1#who
    Line       User       Host(s)              Idle       Location
*  2 vty 0     vector     idle                 00:00:00 ubuntu.pu.pri
```

This is very convenient even if you are not using ssh keys.

## Display the configuration that will be used

Using `-G` Causes ssh to print its configuration after evaluating Host and Match blocks and exit. You can review your settings to verify you’re getting what you need.

In this example I removed a lot of detail but you can see the key that will be used, the ciphers, and other important details. The `-G` switch will save you a lot of time preparing you config file.

```C# linenums="1" hl_lines="10 15 16 17 18 19 21 22 23 25 26"
ssh -G 192.168.10.253
host 192.168.10.253
user mhubbard
hostname 192.168.10.253
port 22
addressfamily any
canonicalizehostname false
fingerprinthash SHA256
hashknownhosts yes
pubkeyauthentication true
stricthostkeychecking ask
tcpkeepalive yes
updatehostkeys true
requiredrsasize 1024
ciphers aes128-ctr,aes192-ctr,aes256-ctr,aes128-cbc,3des-cbc
hostkeyalgorithms ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-rsa,ssh-dss
hostbasedacceptedalgorithms ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256
kexalgorithms diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
casignaturealgorithms ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256
loglevel INFO
macs hmac-sha2-512,hmac-sha2-256
securitykeyprovider internal
pubkeyacceptedalgorithms ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-rsa
xauthlocation /usr/bin/xauth
identityfile ~/.ssh/id_rsa
addkeystoagent true
syslogfacility USER
```

## SSH Jump hosts

A jump host is a device that you connect to and then connect to other devices. This is done to limit administrative access to just the jump host. This is very easy to do with Linux. Spin up an Ubuntu server VM with a NIC that has access to the network devices, hardened per your company security policy and then add `ProxyJump` to the ssh config file.

In this example I have an Ubuntu server at 192.168.10.223:

```c# linenums="1" hl_lines="9"
Host 192.168.10.* !192.168.10.223
        Protocol 2
        HostKeyAlgorithms +ssh-rsa,ssh-dss
        MACs hmac-sha2-512,hmac-sha2-256
        KexAlgorithms diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
        PubkeyAcceptedKeyTypes +ssh-rsa
        IdentityFile ~/.ssh/id_rsa
        AddKeysToAgent yes
        ProxyJump 192.168.10.223
```

The `!192.168.10.223` parameter means `not 192.168.10.223`. Without this entry there would be a loop and the jump would fail.

Now use the - J option:

```c# linenums="1" hl_lines="2"
~/.ssh ⌚ 17:00:00
$ ssh -J mhubbard@192.168.10.223 mhubbard@192.168.10.253
DECOM___MCI-KSC-SW1 line 2

DECOM___MCI-KSC-SW1#
```

None of your keystrokes reach the jump host. The only thing the jump host can see is an encrypted data stream between your client and the destination server.

!!! note
    Keep in mind that if the jump box is down you will not be able to log into the network devices. If you use `ssh -v` you will see these messages:
    - debug1: Reading configuration data /Users/mhubbard/.ssh/config
    - debug1: /Users/mhubbard/.ssh/config line 4: Skipping Host block because of negated match for 192.168.10.223
    - debug1: /Users/mhubbard/.ssh/config line 18: Applying options for *
    You can comment out the ProxyJump 192.168.10.223 line in the configuration with a # symbol until the jump box is back online.

## Host Wild Cards

[SSH config wildcard on expanded Hostname](https://superuser.com/questions/469329/ssh-config-wildcard-on-expanded-hostname)
