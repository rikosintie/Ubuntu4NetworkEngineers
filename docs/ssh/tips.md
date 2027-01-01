# Tips

## Colorizing the ssh output

There is a github project called chromaterm that allows you to colorize the linux `screen` command which allows you to use a USB serial cable with color. Unfortunately that project was discontinued in 2022. It is still available on github if you want to try it out [chromaterm](https://github.com/hSaria/ChromaTerm)

Luckily a new project is available called chromaterm-- and works great with the latest version of Ubuntu. Here is the link [chromaterm--](https://github.com/Houseman303/ChromaTerm--)

On macOS, it's available from brew using `brew install hSaria/tap/chromaterm`

For Ubuntu we will clone the repository and install it. I have a directory 04_tools that I use for networking tools. You should make a directory for tools, cd into it and then run:

```bash
git clone https://github.com/hSaria/ChromaTerm--.git
cd ChromaTerm--/src/
./configure
sudo make install
```

Copy the chromatermrc config file into ~/.chromatermrc. The configuration is written in Perl Compatable Regular Expression v2. You can test new regexes using [Regex101](https://regex101.com/). Set the FLAVOUR to PCRE2 (PHP >=7.3).

You can also use chatGPT to help you create new regexes. Just tell it you need PCRE v2 regexes and it will create a regex. It will probably be an interactive deal to get the regex just right.

I found a good starting configuration file [fully-loaded .chromatermrc config for ChromaTerm-](https://gist.github.com/vista-/88c90110dd320be4c78da4f55783b41a) and then added several Cisco IOS XE regexes.

My config file is at [Ubuntu4NetworkEngineers](https://raw.githubusercontent.com/rikosintie/Ubuntu4NetworkEngineers/main/.chromatermrc). You can click on the linnk, and copy it. Save it to `~/.chromatermrc`

You can use chromaterm with a lot of Linux commands, to use it with ssh simply pipe the output to ct.

`ssh 192.168.10.253 | ct`

Here is an [asciinema recording](https://asciinema.org/a/670211) of chromaterm-- in action.

----------------------------------------------------------------

## Yubico Authenticator

Yubico is one of the companies that makes Physical Security keys. These allow you to copy your private key to the Yubico and have access no matter what laptop you are on with just one key. It's beyond the scope of this guide but here are links to Yubico.

- [Highest assurance authentication that’s fast and easy](https://www.yubico.com/products/yubikey-5-overview/)
- [Securing SSH Authentication with FIDO2](https://developers.yubico.com/SSH/Securing_SSH_with_FIDO2.html)
