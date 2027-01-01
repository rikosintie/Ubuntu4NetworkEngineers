# SSH

![screenshot](../img/Tux-SSH9-2.png)

----------------------------------------------------------------

:arrow_forward: KEY TAKEAWAYS

- Ubuntu has the latest version of the OpenSSH client installed by default.
- All the tools needed to secure and customize the SSH daemon are built in.
- You can use terminal tools like tmux and screen to log into devices and manage SSH sessions.
- You can use GUI tools like [SecureCRT](https://www.vandyke.com/products/securecrt/), [Termius](https://termius.com/), and putty. See [SSH GUI clients](gui-clients.md)

----------------------------------------------------------------

I highly recommend buying a copy of [SSH Mastery](https://mwl.io/nonfiction/tools#ssh) by Michael Lucas. It’s available at [SSH Mastery](https://mwlucas.gumroad.com/l/CngLH) or [Amazon](https://www.amazon.com/) as an ebook for about $10.

When I switched to Linux my only experience with SSH was Putty. Basically just opening putty, putting in an ip address and connecting. I knew that Putty had a separate program, puttygen, to create ssh keys and other functionality but I really just used it to do a simple ssh connection. There is so much more to SSH and Michael explains all of it in SSH Mastery.

For a network engineer the biggest benefit of Ubuntu is that you have an SSH client and server that can be used from the terminal without installing proprietary software. It gets updated automatically when Ubuntu is updated.

As I moved more and more to NetDevOps and started working with Linux servers in the cloud I started to appreciate the benefits of having an ssh client and server integrated with the operating system.

----------------------------------------------------------------

## History of SSH

Secure Shell (SSH) has always been an open source project. It was originally released in 1995 by a Finnish computer scientist Tatu Ylönen. Before SSH, telnet was the most popular remote access protocol but it doesn't support encryption.

OpenSSH was released in 1999 by the [OpenBSD](https://en.wikipedia.org/wiki/OpenBSD) project. Most network devices supports SSH V1 and V2. V1 has been deprecated and V2 was released in 2006. On network devices if you do a `show ip ssh` command you might see `SSH Enabled - version 1.99` which means both V1 and V2 are enabled. What you want to see is `SSH Enabled - version 2.0` meaning V1 is disabled.

The open source communities for ssh and ssl are moving rapidly to drop support for legacy ciphers. OpenSSH 9.9p1 and above dropped support for `Hostkey Algorithm` `ssh-dss`. Any legacy switch that only has `ssh-dss` will not connect to a machine running OpenSSH 9.9p1 or later. I have a [table of cryptography terms](crypto-explained.md) if this is new to you.

!!! Warning
    Ubuntu 25.04 includes openSSH 9.9p1 which dropped support for ssh-dss! Any device that uses ssh-dss for the Host Key Algorithm will not connect.

I upgraded to Ubuntu 25.04 on my laptop because I wanted some features in Gnome 48. The openSSH 9.9p1 update turns out to be a problem for older network devices like an HPE Procurve 2920, a Cisco IOS-XE device running 3.6.7 or older or a Ubiquiti M5 NanoStation. It was a good reminder that you need to read the release notes and understand what changes are made to OpenSSH/OpenSSL if you connect to old network devices.

I tried to recompile openSSH using flags but they were serious and there isn't a way to add ssh-dss back. This means that you cannot open a terminal and ssh to an older network device using Ubuntu 25.04 or newer.

----------------------------------------------------------------

### References SSH History { #ssh-history }

- [Secure Shell Wikipedia](https://en.wikipedia.org/wiki/Secure_Shell)
- [Top 20 OpenSSH Server Best Security Practices](https://www.cyberciti.biz/tips/linux-unix-bsd-openssh-server-best-practices.html)
- [Aruba CX SSH ciphers](https://www.arubanetworks.com/techdocs/AOS-CX/10.13/HTML/security_83xx-8400-9300-10000/Content/Chp_SSH_serv/SSH_serv_cmds/ssh-cip.htm)
- [IOS-XE SSH Best Practices](https://mrncciew.com/2023/08/28/ios-xe-ssh-best-practices/)
- [Configuring IOS XE for Strong Security SSH Sessions](https://community.cisco.com/t5/networking-knowledge-base/configuring-ios-xe-for-strong-security-ssh-sessions/ta-p/4556490#toc-hId--889430449)
