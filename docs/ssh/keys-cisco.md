# Using SSH keys with a Cisco IOS switch

Unfortunately it's not quite as easy to enable key based login on network devices but it's just a process. You can include it in your basic security template for example and automate it.

I'm using a WS-C3850-48U running 16.12.3a CAT3K_CAA-UNIVERSALK9 for this example.

----------------------------------------------------------------

## Configure a Time Server

Accurate time is required to use ssh keys. The first step is to configure a time server.

```c#
no ntp allow mode control 3
ntp server ip time-b.nist.gov
ntp server 192.168.10.222 prefer
```

The `no ntp allow mode control 3` is a Cisco recommended best practice to prevent DOS attacks.

- ntp allow mode control 3 --> causes the device to respond to mode 6 packet with a delay of 3 seconds, hence rate limiting and being considered not vulnerable (recommended)

### Check NTP server config with nmap

nmap has two built in scripts for checking the NTP server configuration.

```c#
sudo nmap -sU -p 123 -n --script=ntp-monlist  192.168.10.253
sudo nmap -sU -p 123 --script ntp-info 192.168.10.253
```

The first one is for verifying that your ntp server doesn't support the "Monitor List" command that led to serious DDoS attacks back in 2014. Here I ran it against the ntp server on the Cisco 3850:

```c# linenums="1" hl_lines="1"
sudo nmap -sU -p 123 -n --script=ntp-monlist  192.168.10.253
Starting Nmap 7.94 ( https://nmap.org ) at 2024-07-12 13:50 PDT
Nmap scan report for 192.168.10.253
Host is up (0.0052s latency).

PORT    STATE SERVICE
123/udp open  ntp
MAC Address: F8:7B:20:34:A3:C6 (Cisco Systems)

Nmap done: 1 IP address (1 host up) scanned in 5.34 seconds
```

Notice the only output is that the port is open. If the switch supported "monitor list" it would have returned a list of devices that have requested time.

The second is very useful when you are having time issues. You can run it against the configured time server and see if you get response. I have an alias setup for this script:

```c# linenums="1" hl_lines="2"
#Run the nmap ntp-info script. $1 is the ip of the ntp server.
alias mw-ntp='(){sudo nmap -sU -p 123 --script ntp-info $1}'
mw-ntp 192.168.10.253
```

Here I ran it against my Cisco 3850 after I configured it for time.

```c# linenums="1" hl_lines="1"
sudo nmap -sU -p 123 --script ntp-info 192.168.10.253
Starting Nmap 7.94 ( https://nmap.org ) at 2024-07-12 13:50 PDT
Nmap scan report for 3850.pu.pri (192.168.10.253)
Host is up (0.0032s latency).

PORT    STATE SERVICE
123/udp open  ntp
| ntp-info:
|_  receive time stamp: 2024-07-12T20:51:09
MAC Address: F8:7B:20:34:A3:C6 (Cisco Systems)

Nmap done: 1 IP address (1 host up) scanned in 10.35 seconds
```

To verify that the switch is syncing with the ntp server I configured:

```c# linenums="1" hl_lines="1"
show ntp association

  address         ref clock       st   when   poll reach  delay  offset   disp
+~129.6.15.29     .NIST.           1    369   1024   377 68.998  -1.408  1.066
*~192.168.10.222  129.6.15.28      2    109   1024   377  0.989   0.619  1.037
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

----------------------------------------------------------------

## Add a Domain Name, create the key, set SSH v2

To enable ssh on the switch you have to create an SSH key pair. I used a modulus of 4096, the maximum. It took 113 seconds to generate!  We will copy our RSA public key to the switch's pubkey-chain in the next section. That public key will be used with our private key to secure the SSH session.

```bash
ip domain name pu.pri
crypto key generate rsa modulus 4096 exportable label RSA-SSH-Key
ip ssh version 2
ip ssh rsa keypair-name RSA-SSH-Key !associate keys to SSH
```

!!! Note "Optional but informational"
    The "exportable" parameter. This isn't required but I wanted to point that out that you can make the keys exportable. It's not so important in this case but if you have setup GetVPN on a router you absolutely want to export the keys used for the tunnels. If you don't and the router fails you will have to touch EVERY tunnel once you replace the hardware. If you have exported the keys you just reload them on the new hardware and call it a day.

----------------------------------------------------------------

### Display the key

```bash
show crypto key mypubkey rsa RSA-SSH-Key
% Key pair was generated at: 14:15:39 PDT Jul 21 2024
Key name: RSA-SSH-Key
Key type: RSA KEYS
 Storage Device: not specified
 Usage: General Purpose Key
 Key is exportable. Redundancy enabled.
 Key Data:
  30820222 300D0609 2A864886 F70D0101 01050003 82020F00 3082020A 02820201
  009EB39F 14DF98CA 96D74597 E3056C4B A1DD37B3 71019ADC D8FD0AD7 81335E21
  D14CC267 79409A66 FD687EA3 312D65A5 E6D14A22 0EE598BC 0991E5FB 91261101
  B29BDF85 05058257 8373F9B6 83093E65 ABBCF25C 422965EB 5D84A07D 9E97F8D1
  E834BE4B 74970547 42F5C48C BFA3A968 00569467 FA65080B A0F5F8DC 27AFC43C
  B00FBAE6 899C8B5C 3B5F6A6A 9F8EC065 C7A50455 6B5D4345 F3CD9B74 C55D0180
  F8870094 55A86FDF A514C4BA 74FC2E21 B7F3D7F4 1924847C B420BF2C 4FD14250
  C7D40209 914F3FF6 67F2EEEA F4674BDF FF692E36 C73BC4DF 597261D2 80B7FFC3
  DAF6E93C C167F196 D1A3B7AE A4B8EFC3 1FB3DA2C 681C1A9F 601F096E 1E73534F
  CCE25F9E DC753531 98DADDB1 C6C127E9 033EF061 7EB1DD44 33186410 15D23500
  A5569BE0 B1FB1C5F 83C017C2 8C223DD5 C07B3759 816E84B7 D9D6E503 C0A3DDD3
  5B3323AE 485744F9 B131422F 45E8DAED CF595280 F8ACE13A E2DFF9BE A75EA8ED
  78AB6DB3 52FC940C 40D4AC25 CF976D72 47E51F67 6EC05E8F CB6BEE99 53318C0D
  076880F0 A6AE0FD6 950AE9ED B17C5CCE D95209EA CA74B09B 83B103A9 510357CB
  D5514EA8 DD71BFC4 C57E7FD6 8EFE80E1 FA6CAADD 751EA11B 7D179394 791CE1BC
  71660659 E59E9FA0 9D0A3A0C 078C569D FF3CCB4D 4D6191E6 1A627C1E 64BC9649
  C25476B0 610EA0BC 1A124B93 FD6B61BC F5B09D38 427019FD D8D7B5D8 AB0AF723
  B5020301 0001
```

----------------------------------------------------------------

### Export the Key

This is a `config mode` command

```bash
crypto key export rsa RSA-SSH-Key pem terminal 3des Sup3rS3crt
```

```bash title='Command Output'
% Key name: RSA-SSH-Key
   Usage: General Purpose Key
   Key data:
-----BEGIN PUBLIC KEY-----
MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAnrOfFN+YypbXRZfjBWxL
od03s3EBmtzY/QrXgTNeIdFMwmd5QJpm/Wh+ozEtZaXm0UoiDuWYvAmR5fuRJhEB
spvfhQUFgleDc/m2gwk+Zau88lxCKWXrXYSgfZ6X+NHoNL5LdJcFR0L1xIy/o6lo
AFaUZ/plCAug9fjcJ6/EPLAPuuaJnItcO19qap+OwGXHpQRVa11DRfPNm3TFXQGA
+IcAlFWob9+lFMS6dPwuIbfz1/QZJIR8tCC/LE/RQlDH1AIJkU8/9mfy7ur0Z0vf
/2kuNsc7xN9ZcmHSgLf/w9r26TzBZ/GW0aO3rqS478Mfs9osaBwan2AfCW4ec1NP
zOJfntx1NTGY2t2xxsEn6QM+8GF+sd1EMxhkEBXSNQClVpvgsfscX4PAF8KMIj3V
wHs3WYFuhLfZ1uUDwKPd01szI65IV0T5sTFCL0Xo2u3PWVKA+KzhOuLf+b6nXqjt
eKtts1L8lAxA1Kwlz5dtckflH2duwF6Py2vumVMxjA0HaIDwpq4P1pUK6e2xfFzO
2VIJ6sp0sJuDsQOpUQNXy9VRTqjdcb/ExX5/1o7+gOH6bKrddR6hG30Xk5R5HOG8
cWYGWeWen6CdCjoMB4xWnf88y01NYZHmGmJ8HmS8lknCVHawYQ6gvBoSS5P9a2G8
9bCdOEJwGf3Y17XYqwr3I7UCAwEAAQ==
-----END PUBLIC KEY-----
-----BEGIN RSA PRIVATE KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: DES-EDE3-CBC,067C3CC2D69C7213

TQ6ytl7+uSw/P4lHdpykCnJux8hAfT3LnC7OPcUE0hRjVPhP0+dPC4AlYhZ9AuPw
  Output Truncated
n6FpY2CsvK9R5cDrjLWMjjHCC4Y+adD3pS1g4CQWH3saQH1PmbSQ9ul/K8fYYe2v
-----END RSA PRIVATE KEY-----
```

Copy the key stating at `BEGIN PUBLIC KEY` until `END PRIVATE KEY`, save it to a file and store it in a secure place.

----------------------------------------------------------------

## Configure AAA authentication

The aaa new-model command causes the local username and password on the router to be used in the absence of other AAA statements. Once you enter "aaa new-model" you will not be able to enter "login local" on vty line configuration. If you had login local configured it will be removed.

When you create the username be sure to include a secret. If you don't, anyone will be able to login with just the username. As always, create a strong secret and use a password manager to store it.

These are `config mode` commands

```ios
username mhubbard privilege 15 algorithm-type scrypt secret ^8(nn-!#who
aaa new-model
aaa authentication login default local
aaa authorization exec default local
```

**Authentication through the line password is not possible with SSH**

----------------------------------------------------------------

### Configure the vty lines

This is a `config mode` command

```bash
line vty 0 4
transport input ssh
logging sync (prevents console messages from interfering with your inputs)
```

----------------------------------------------------------------

## Add your PUBLIC key to the device

Open the public key file you created earlier in a text editor (not a word processor). Copy the text between the comments.

!!! Note
  If you generated a 2048/4096 bit key you will need to break it into smaller pieces or you may see "%SSH: Failed to decode the Key Value" when you exit. I break it into 72 characters per line.

**Wrap the public key into 72-character lines:**

  ```text linenums="1" hl_lines="1"
  fold -b -w 72 ~/.ssh/hubbard.pub
  ```

  ```bash title='Command Output'
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCZ/1dtbHYggNpwAKQazPUwoyfMdJK5POdq
udUaNuFBO+hjZRIc6Zl0kPeKLBrJsKruIiH6s35rKPbh0vgWZ4J6chIt6y09WgLi6VD1266b
F6aOm8WkdRphHGKgNLF6Xcd317VRDUWGjd1N5ESiG5FNuN9YEz/enuBis58kDz97CBxZ9Srf
pF7npG6llLObFtxbjR0sAD08CGtRsOocSN6gsx58dE33jQThdRTV7epKORItiCIouiYTfW/q
G1UwkprfxMgZuN6mZkfUK3Wel9ELituip+ThuCQkSbs9BvhFYGZvuBOO1JwsvjwebL6k7nXz
vmoLRhT+7juHjvGQlmLpQlcnVDfZVN/3ZmkKyJicGeB43XxKOP6PPjpk7DkFVvsMn8iUKQvz
aQFIgaEUbBLrP+yhgHLgawEy2Bv6+ld3ryyYn1pN4mhOebwRTvNdx7ngzne80h6UhmRe0T8w
vXll1Umhz1El1cXkw3FwJ46ZdjLVZlF4ksAsK5Cct+ko0UE= mhubbard@HP8600-4.local
  ```

**Paste the key into the device**

```bash  linenums="1" hl_lines="1 2 3 12 13"
ip ssh pubkey-chain
(conf-ssh-pubkey)#username mhubbard
(conf-ssh-pubkey-user)#key-string
(conf-ssh-pubkey-data)#AAAAB3NzaC1yc2EAAAADAQABAAACAQDhgWxFej4ybQHAEtMHo9gYL6zU5t7HeQE0vy3IFONK9JFsM0HSoxZPK18nh26
(conf-ssh-pubkey-data)#58l+i8FonksmnhhjX+VOn6dkPwdedEHAOZeSPNGbPdCwQeMZhRZSgE+NCxCesgp3wOOlYLvIaBYFnpF3TbXG8SGSjPmXvupvl75
(conf-ssh-pubkey-data)#6Obax6cxi/o5MvnRi0aA4kmQYkoDHm/3SDc/fkeEJ3Cqljsc4kTJOGOLiFvfik+wDFILt630J/2cKV/iGhk98cYxVUsPVtlV254
(conf-ssh-pubkey-data)#ayu8x1aUxTzIhdj11T7Yw20H/+2NHbGbwLRyNn2xMPgFz6UmqnPMreNBWspR0xGcmCjqIxsI73UNZjA0YMm7ob1wTDPHRbJU7Yn
(conf-ssh-pubkey-data)#j1Oyiqo4fISNtc6nI+MY0t95JEKBcpt653Bq//h/319pzI2h0FAh4UL2XgV581TWMZWtAe2gFQmh5wLyUhxkPyZpwdZomxS58An
(conf-ssh-pubkey-data)#ZbxQtO8YaSJTGbWzd06lPaWYKYQ+6CMmfGTdPMPS3LsG17rfWUoE4T9ot8uWvD/+ZfteGId+gftva8kxl0rX3VW4lmOG5Vf0FNG
(conf-ssh-pubkey-data)#HoVRNyQ00xj/rRRo6zgfzJQe7rpjp1nEWmftc2ZouTHtidGCtJ2fmfFS09A+kUHdY51gS1FeJLCySSz+2HIkZpaOVOqlhqz//xa
(conf-ssh-pubkey-data)#g9QIk4RSWAfpKt+TqB5R+iBCpWYoQ==
(conf-ssh-pubkey-data)#exit
(conf-ssh-pubkey-user)#end

```

Make sure to press `enter` after `key-string` before you paste the key in. You have to use `exit` to end the key-string input. Then use `end` to exit configuration mode.

----------------------------------------------------------------

## Verify the ssh configuration

```bash  linenums="1" hl_lines="1"
show run | sec ssh
ip ssh source-interface Vlan10
ip ssh rsa keypair-name RSA-SSH-Key
ip ssh logging events
ip ssh version 2
ip ssh dh min size 4096
ip ssh pubkey-chain
  username mhubbard
   key-hash ssh-rsa 5D24EA1D261C1836E437F4E67E2CEBEB
   key-hash ssh-rsa CCA79DBB37A7EA060C781DA2767509C0
ip ssh server algorithm mac hmac-sha2-256 hmac-sha2-512
ip ssh server algorithm encryption aes256-ctr aes192-ctr aes128-ctr
ip ssh server algorithm kex diffie-hellman-group14-sha1
 transport input ssh
 transport output ssh
```

!!! Note "Use the hash for setting up the rest of the switches"
    You can use the HASH instead of the key for the next devices you setup. Instead of using "Key-string" in the ip ssh pubkey-chain statement use `key-hash ssh-rsa 5D24EA1D261C1836E437F4E67E2CEBEB`.

If you need to remove a key use the `no` keyword with the key-hash keyword. I needed to remove the old 2096 bit RSA key after I changed the `ip ssh dh min key size` to 4096.

```bash linenums="1" hl_lines="3"
ip ssh pubkey-chain
username mhubbard
no key-hash ssh-rsa 4682578A0267D583568FCDCD1229B62C
```

----------------------------------------------------------------

## Login using the SSH Keys

Continuing in the theme of network devices having legacy crypto, you will have to add `PubkeyAcceptedKeyTypes +ssh-rsa` to the `~/.ssh/config` file for the host.

`ssh -i ~/.ssh/id_rsa.pub 192.168.10.253`

Remember that you can add -vvvv to the command to get verbose debugging. I had to do that because the key was failing. In the debugs I saw `send_pubkey_test: no mutual signature algorithm` which reminded me to add  `PubkeyAcceptedKeyTypes +ssh-rsa` to the config file for this host.

You can also use `ssh 192.168.10.253` and the SSH client will try all the keys. I prefer to explicitly call the key, but it doesn't matter if you don't.

Here is the complete configuration and debug to log into the Cisco 3850 using the id_rsa key:

```c# linenums="1" hl_lines="1 10 16"
gnome-text-editor ~/.ssh/config
Host 192.168.10.253
        Protocol 2
        HostKeyAlgorithms +ssh-rsa,ssh-dss
        MACs hmac-sha2-512,hmac-sha2-256
        KexAlgorithms diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
        PubkeyAcceptedKeyTypes +ssh-rsa
        IdentityFile ~/.ssh/id_rsa

ssh -vvvv 192.168.10.253
Next authentication method: publickey
Offering public key: /home/mhubbard/.ssh/id_rsa.pub RSA SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E explicit agent
send packet: type 50
we sent a publickey packet, wait for reply
receive packet: type 60
Server accepts key: /home/mhubbard/.ssh/id_rsa.pub RSA SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E explicit agent
sign_and_send_pubkey: using publickey with RSA SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E
sign_and_send_pubkey: signing using ssh-rsa SHA256:0WF9uxNBCPeeHzMAGsYJy2wrsOXNrhPxJ+3lp2PxI+E
send packet: type 50
receive packet: type 52
Authenticated to 192.168.10.253 ([192.168.10.253]:22) using "publickey".
```

Once you have entered the passphrase it will be added to the ssh agent and you won't be prompted again until you close the terminal and open a new one. If you want to remove the key from the agent without closing the terminal use:

`ssh-add -D ~/.ssh/id_rsa`

If you want to change the password on the key use:

`ssh-keygen -p -f ~/.ssh/id_rsa`

----------------------------------------------------------------

## Using keys with Putty

If you want to connect from a Windows computer with Putty I have a blog with a tutorial on how to create keys and connect using putty/puttygen - [Authenticating to Cisco devices using SSH and your RSA Public Key](https://mwhubbard.blogspot.com/2015/07/authenticating-to-cisco-devices-using_92.html).

### Can users still login who don't have keys configured?

Yes, the key-chain must be configured for each user.

```bash linenums="1" hl_lines="1"
sh run | sec pubkey
ip ssh pubkey-chain
  username mhubbard
   key-hash ssh-rsa 5D24EA1D261C1836E437F4E67E2CEBEB
   key-hash ssh-rsa CCA79DBB37A7EA060C781DA2767509C0
```

Here are the users I have configured on this switch:

```bash linenums="1" hl_lines="1"
show run | sec user
username thubbard privilege 15 secret 9 $9$95tTO1OC4HNmIE$bt1Z4.7aw/EBUQHl3NmLUNMacw4hRPI.742Kbs2r4jA
username mhubbard privilege 15 secret 9 $9$y4j0lAgHcDtV3.$sH6LI79G3qmdpVdICokss8dzjGUC3u7we4.wcPnwNQ.
  username mhubbard
   key-hash ssh-rsa 5D24EA1D261C1836E437F4E67E2CEBEB
   key-hash ssh-rsa CCA79DBB37A7EA060C781DA2767509C0
```

You can see that `thubbard` has to use a password but `mhubbard` can use a password or SSH keys. User `mhubbard` has two keys listed because I generated keys on my Ubuntu machine and my M1 MacBook Air. I could have copied my private key from Ubuntu to the MacBook but I wanted to show two keys.

!!! Note
    IOS only allows two keys in the key-chain.

You can see in the ouput the user's secret is hashed as type 9. In Cisco speak that is scrypt. Scrypt is a `memory` hard hash so having hardware GPUs doesn't speed up reversing the hash. To create a users with scrypt:

`username thubbard privilege 15 algorithm-type scrypt secret Sup3rS3cr3t`
