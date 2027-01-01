# The OpenSSH Server

:arrow_forward: KEY TAKEAWAYS

- OpenSSH is a powerful collection of tools for remotely controlling networked computers and transferring data between them.
- OpenSSH includes SCP so you can copy files to and from a network device.
- OpenSSH can use passwords or public keys to authenticate.

Ubuntu comes with an SSH client. If you want to be able to ssh back into your laptop or send files to network devices using SCP you need to install and configure the OpenSSH server. Run these commands to enable the SSH server:

```bash
sudo apt update
sudo apt install openssh-server
```

----------------------------------------------------------------

## Useful SSH system commands

- sudo systemctl start ssh - Start the SSH server
- sudo systemctl stop ssh - Stop the SSH server
- systemctl status ssh - Show server status
- sudo systemctl disable ssh – disables SSH server after next reboot
- sudo systemctl enable ssh – enables SSH after the next reboot.

Example with OpenSSH installed but not started:

```bash linenums="1" hl_lines="1"
 systemctl status ssh
○ ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /etc/systemd/system/ssh.service.d
             └─00-socket.conf
     Active: inactive (dead)
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
```

Notice the Active status is `inactive (dead)`.

Example with OpenSSH installed and started:

```bash linenums="1" hl_lines="1 3"
sudo systemctl start ssh

systemctl status ssh
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /etc/systemd/system/ssh.service.d
             └─00-socket.conf
     Active: active (running) since Mon 2024-07-15 09:38:12 PDT; 4s ago
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 3410496 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 3410497 (sshd)
      Tasks: 1 (limit: 38055)
     Memory: 1.4M
        CPU: 28ms
     CGroup: /system.slice/ssh.service
             └─3410497 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Jul 15 09:38:12 1S1K-G5-5587 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Jul 15 09:38:12 1S1K-G5-5587 sshd[3410497]: Server listening on :: port 22.
Jul 15 09:38:12 1S1K-G5-5587 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
```

Notice the Active status is `active (running) since Mon 2024-07-15 09:38:12 PDT; 4s ago`

You can see the daemon starting, listening on port 22, and then the status of the daemon changes to `Started ssh.service - OpenBSD Secure Shell server`

I don't use the `sudo systemctl enable ssh` command because I don't need SSH running all the time. I start and stop it as needed for added security.

----------------------------------------------------------------

## Edit the OpenSSH configuration file

The OpenSSH server configuration file is located at `/etc/ssh/ssh_config`. To edit the configuration file use the following command:

`sudo nano /etc/ssh/ssh_config` to edit in the terminal
or
`sudo gnome-text-editor /etc/ssh/ssh_config` if you want a GUI

Tip:
Before editing the configuration file, you should make a copy of the original /etc/ssh/sshd_config file and protect it from writing so you will have the original settings as a reference and to reuse as necessary. You can do this with the following commands:

```bash
    sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.original
    sudo chmod a-w /etc/ssh/sshd_config.original
```

----------------------------------------------------------------

## Check the OpenSSH server version

To check the version of the OpenSSH daemon installed:

```text linenums="1" hl_lines="1"
sshd -V
OpenSSH_9.3, OpenSSL 3.0.10 1 Aug 2023
```

----------------------------------------------------------------

## Open the SSH port on the Firewall

If you need to have a switch connect to your laptop to copy files over SCP or you want to ssh back into the laptop you will need to allow SSH through the firewall.

The following command will allow SSH through the firewall from any IP address.
`sudo ufw allow 22/tcp comment 'Open port ssh tcp port 22'`

If you want to lock down to a specific IP and subnet, in this example the host 192.168.10.100 and subnet 192.168.20.0/24:

```c#
sudo ufw allow from 192.168.10.100 to any port 22
sudo ufw allow from 192.168.20.0/24 to any port 22 proto tcp
```

----------------------------------------------------------------

## Verify the UFW firewall configuration

```bash linenums="1" hl_lines="1"
sudo ufw status numbered
[sudo] password for mhubbard:
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 514/udp                    ALLOW IN    Anywhere
[ 2] 1716:1764/tcp              ALLOW IN    Anywhere
[ 3] 1716:1764/udp              ALLOW IN    Anywhere
[ 4] 514/udp (v6)               ALLOW IN    Anywhere (v6)
[ 5] 1716:1764/tcp (v6)         ALLOW IN    Anywhere (v6)
[ 6] 1716:1764/udp (v6)         ALLOW IN    Anywhere (v6)
```

You can see that I have an IPv6 stack running. I use IPv6 in my home lab. I also have the syslog daemon installed on port 514 and I use GSConnect to communicate with my iPhone and Android phone on ports 1716-1764. Obviously I don't have a rule for SSH so let's add a UFW rule allowing SSH from any address.

```bash linenums="1" hl_lines="1 5"
sudo ufw allow 22/tcp comment 'Open ssh tcp port 22'
Rule added
Rule added (v6)

sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 514/udp                    ALLOW IN    Anywhere
[ 2] 1716:1764/tcp              ALLOW IN    Anywhere
[ 3] 1716:1764/udp              ALLOW IN    Anywhere
[ 4] 22/tcp                     ALLOW IN    Anywhere                   # Open port ssh tcp port 22
[ 5] 514/udp (v6)               ALLOW IN    Anywhere (v6)
[ 6] 1716:1764/tcp (v6)         ALLOW IN    Anywhere (v6)
[ 7] 1716:1764/udp (v6)         ALLOW IN    Anywhere (v6)
[ 8] 22/tcp (v6)                ALLOW IN    Anywhere (v6)              # Open port ssh tcp port 22
```

----------------------------------------------------------------

## When finished with SSH

You can either disable SSH and remove the rule or just disable SSH if you use it on a regular basis.

From the output above ssh is on lines 4 and 8. Once rule 4 is deleted, rule 8 will become rule 7!

```bash linenums="1" hl_lines="1 7 13"
sudo ufw delete 4
Deleting:
 allow 22/tcp comment 'Open port ssh tcp port 22'
Proceed with operation (y|n)? y
Rule deleted

sudo ufw delete 7
Deleting:
 allow 22/tcp comment 'Open port ssh tcp port 22'
Proceed with operation (y|n)? y
Rule deleted (v6)

sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 514/udp                    ALLOW IN    Anywhere
[ 2] 1716:1764/tcp              ALLOW IN    Anywhere
[ 3] 1716:1764/udp              ALLOW IN    Anywhere
[ 4] 514/udp (v6)               ALLOW IN    Anywhere (v6)
[ 5] 1716:1764/tcp (v6)         ALLOW IN    Anywhere (v6)
[ 6] 1716:1764/udp (v6)         ALLOW IN    Anywhere (v6)
```

----------------------------------------------------------------

## An alias to start ssh and add the UFW rule

```bash linenums="1" hl_lines="2"
# start the ssh daemon and display the status
alias mw-ssh='sudo systemctl start ssh && sudo ufw allow 22/tcp comment "Open ssh tcp port 22" && sudo systemctl status ssh && sudo ufw status numbered'
```

Here is the output of the alias command:

```text linenums="1" hl_lines="1"
mw-ssh
Rule updated
Rule updated (v6)
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /etc/systemd/system/ssh.service.d
             └─00-socket.conf
     Active: active (running) since Mon 2024-07-15 09:38:12 PDT; 3h 53min ago
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 3410496 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 3410497 (sshd)
      Tasks: 1 (limit: 38055)
     Memory: 1.4M
        CPU: 28ms
     CGroup: /system.slice/ssh.service
             └─3410497 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Jul 15 09:38:12 1S1K-G5-5587 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Jul 15 09:38:12 1S1K-G5-5587 sshd[3410497]: Server listening on :: port 22.
Jul 15 09:38:12 1S1K-G5-5587 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 514/udp                    ALLOW IN    Anywhere
[ 2] 1716:1764/tcp              ALLOW IN    Anywhere
[ 3] 1716:1764/udp              ALLOW IN    Anywhere
[ 4] 22/tcp                     ALLOW IN    Anywhere                   # Open port ssh tcp port 22
[ 5] 514/udp (v6)               ALLOW IN    Anywhere (v6)
[ 6] 1716:1764/tcp (v6)         ALLOW IN    Anywhere (v6)
[ 7] 1716:1764/udp (v6)         ALLOW IN    Anywhere (v6)
[ 8] 22/tcp (v6)                ALLOW IN    Anywhere (v6)              # Open port ssh tcp port 22
```

----------------------------------------------------------------

## An alias to stop ssh and remove the ufw rule

```bash linenums="1" hl_lines="2"
# stop the ssh daemon and display the status
alias mw-ssh-stop='sudo systemctl stop ssh && sudo ufw delete allow 22/tcp && sudo systemctl status ssh && sudo ufw status numbered'
```

Here is the output of the alias command:

```text linenums="1" hl_lines="1"
mw-ssh-stop
Warning: Stopping ssh.service, but it can still be activated by:
  ssh.socket
Rule deleted
Rule deleted (v6)
○ ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /etc/systemd/system/ssh.service.d
             └─00-socket.conf
     Active: inactive (dead) since Mon 2024-07-15 13:37:02 PDT; 403ms ago
   Duration: 3h 58min 50.090s
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 3410496 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
    Process: 3410497 ExecStart=/usr/sbin/sshd -D $SSHD_OPTS (code=exited, status=0/SUCCESS)
   Main PID: 3410497 (code=exited, status=0/SUCCESS)
        CPU: 30ms

Jul 15 09:38:12 1S1K-G5-5587 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Jul 15 09:38:12 1S1K-G5-5587 sshd[3410497]: Server listening on :: port 22.
Jul 15 09:38:12 1S1K-G5-5587 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Jul 15 13:37:02 1S1K-G5-5587 sshd[3410497]: Received signal 15; terminating.
Jul 15 13:37:02 1S1K-G5-5587 systemd[1]: Stopping ssh.service - OpenBSD Secure Shell server...
Jul 15 13:37:02 1S1K-G5-5587 systemd[1]: ssh.service: Deactivated successfully.
Jul 15 13:37:02 1S1K-G5-5587 systemd[1]: Stopped ssh.service - OpenBSD Secure Shell server.
```

## Brute Forcing SSH

I mentioned in the creating ssh keys section that usernames and passwords are easier to brute-force than keys are. You can use `nmap` to brute force ssh. In this example I created a file named users.lst and a file named pass.lst with valid user and passwords for the switch.

----------------------------------------------------------------

!!! Info
    If you don't have `nmap` installed use
    ```bash
    sudo apt update
    sudo apt install nmap
    sudo apt install zenmap
    ```

----------------------------------------------------------------

Obviously an attacker would be using a breach list or a social engineered list of names and passwords. But for demo purposes I didn't want to spend hours running nmap. I have a list of all the passwords that customers have given me over the years that I use in real situations.

I have had to use this method more than once at small school districts and other customers that don't have ISE or Clearpass and have used local credentials. I also had to use this once at a Community College that had the network team arrested!

This should make it clear that you should set a limit on the number of login attempts!

```c# linenums="1" hl_lines="1"
nmap -p 22 --script ssh-brute --script-args userdb=./users.lst,passdb=./pass.lst 192.168.10.253
Starting Nmap 7.95 ( https://nmap.org ) at 2024-07-24 23:36 PDT
NSE: [ssh-brute] Trying username/password pair: mhubbard:R00tIsTheG0al
NSE: [ssh-brute] Trying username/password pair: thubbard:Sup3rS3cr3t
Nmap scan report for 3850.pu.pri (192.168.10.253)
Host is up (0.0046s latency).

PORT   STATE SERVICE
22/tcp open  ssh
| ssh-brute:
|   Accounts:
|     mhubbard:R00tIsTheG0al - Valid credentials
|     thubbard:Sup3rS3cr3t - Valid credentials
|_  Statistics: Performed 4 guesses in 9 seconds, average tps: 0.4

Nmap done: 1 IP address (1 host up) scanned in 11.07 seconds
```

----------------------------------------------------------------

## References - OpenSSH Server

- [How to Set Up and Use SSH in Linux](https://www.maketecheasier.com/setup-enable-ssh-ubuntu/)
- [How to open ssh 22/TCP port using ufw on Ubuntu](https://www.cyberciti.biz/faq/ufw-allow-incoming-ssh-connections-from-a-specific-ip-address-subnet-on-ubuntu-debian/)
- [How to delete a UFW firewall rule on Ubuntu](https://www.cyberciti.biz/faq/how-to-delete-a-ufw-firewall-rule-on-ubuntu-debian-linux/)
