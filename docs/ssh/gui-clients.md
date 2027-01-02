# SSH GUI Clients

Here are three different GUI SSH clients for Linux.

## Putty

If you are coming from Windows you have probably used Putty. There is a Linux version of putty that is free to use.

### Installation

You can install putty using the [flatpak package manager](https://flathub.org):

```bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub uk.org.greenend.chiark.sgtatham.putty
```

You have to log out and back in to activate the `Flatpak` if `flatpak` wasn't already installed.

----------------------------------------------------------------

```bash
Looking for matches…

uk.org.greenend.chiark.sgtatham.putty permissions:
    ipc   network   fallback-x11   ssh-auth   wayland   devices



        ID                                               Branch            Op            Remote            Download
 1. [✓] uk.org.greenend.chiark.sgtatham.putty            stable            i             flathub           3.1 MB / 3.6 MB

Installation complete.
```

----------------------------------------------------------------

**Before running it for the first time**

Create the `~/.putty` directory on your host system first, because Flatpak only mounts an overridden --filesystem path into the sandbox if that directory already exists.

----------------------------------------------------------------

```bash
mkdir -p ~/.putty/sessions
```

----------------------------------------------------------------

Grant filesystem access to ~/.putty:

Run the following command to allow the PuTTY Flatpak to read and write directly to ~/.putty:

----------------------------------------------------------------

```bash
flatpak override --user --filesystem=~/.putty uk.org.greenend.chiark.sgtatham.putty
```

----------------------------------------------------------------

Additional Useful Overrides

- SSH Key Access. If you store .ppk private keys inside ~/.ssh rather than ~/.putty, the Flatpak will not be able to see them unless you also expose ~/.ssh as read-only:

----------------------------------------------------------------

```bash
flatpak override --user --filesystem=~/.ssh:ro uk.org.greenend.chiark.sgtatham.putty
```

----------------------------------------------------------------

Verify Active Permissions. You can confirm that your overrides are applied by running:

```bash hl_lines='1'
flatpak override --user --show uk.org.greenend.chiark.sgtatham.putty
```

----------------------------------------------------------------

This gives you automatic updates via flatpak update without needing to compile from source.

Key Package Details

- Maintenance & Source. It is an unverified community-maintained package built directly from Simon Tatham's official Git repository (git.tartarus.org), not officially maintained by the PuTTY author. You can inspect the build recipe on the Flathub PuTTY GitHub manifest or view the listing on Flathub.
- Included Utilities. Along with the main putty GUI, the package exports puttygen, psftp, pageant, and pscp.
- Sandbox Permissions & Caveats. The Flatpak manifest includes --device=all (allowing access to `/dev/ttyUSB*` or `/dev/ttyS*` for serial console connections) and --socket=ssh-auth. Because it runs in a sandbox, it does not have unrestricted access to your entire home directory by default, and saved sessions are stored inside ~/.var/app/uk.org.greenend.chiark.sgtatham.putty/.putty rather than ~/.putty.

----------------------------------------------------------------

Tap the Super key and type `putty` to run it.

----------------------------------------------------------------

![putty](../img/putty.png)

----------------------------------------------------------------

Copy behavior

If you want the familiar "copy on highlight" do this on the first run:

- Open Putty
- Click `Default Settings`
- Click `Load`
- Click `Selection
- Check the `Auto-copy selected text to CLIPBOARD`
- Click `Session`
- Click `Default Settings`
- Click `Save`

![Putty Copy](../img/putty-copy.png)

----------------------------------------------------------------

## Termius

Termius is a modern SSH client and terminal that works on:

- Windows
- Mac OS
- Linux
- IOS
- Android

Which makes it a great option. I personally use it on all of those except Windows. It syncs to the cloud so no matter what device I am on I have all of my hosts, keys, etc. It also has color coding for most network devices and a lot of themes.

I bought it years ago when it was in beta. It's now a $10.00 per month subscription. I think it's worth $10 per month but you will have to decide for yourself.

### Termius Install

go to [download](https://termius.com/download/windows) and select `Download .DEB` then open a terminal and run `sudo dpkg -i Termius.deb`

----------------------------------------------------------------

## SecureCRT

This is the 800lb Gorilla of SSH clients. If your company pays for a license for Windows users, you should be able jump on that plan. If not it's $209 for a three year subscription or $129 for a 1 year subscription.

I have never used SecureCRT so I am just going to put a link to the download here and you can research it yourself.

### Installation SecureCRT

[SecureCRT Downloads](https://www.vandyke.com/cgi-bin/releases.php?product=securecrt)
