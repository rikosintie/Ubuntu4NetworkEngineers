# Using the keys with JunOS and HPE Procurve

## Using the keys with a JunOS switch

Setting up the JunOS switch is similar to setting up the Cisco switch.

```bash linenums="1" hl_lines="1"
ssh -i ~/.ssh/juniper_ed25519_key root@192.168.10.162
Authorized access only! Violators will be violated!
Enter passphrase for key '/home/mhubbard/.ssh/juniper_ed25519_key':
Last login: Fri Jul 12 14:01:28 2024 from 192.168.10.143
--- JUNOS 18.2R1.9 Kernel 64-bit  JNPR-11.0-20180614.6c3f819_build
root@TEST-Router:~ #
```

----------------------------------------------------------------

## Using the keys with an HPE Procurve switch
