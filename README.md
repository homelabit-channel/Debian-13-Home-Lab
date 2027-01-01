# Debian 13 Home Lab: commands

All commands of the free video course **Debian 13 Home Lab** by [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT). 23 episodes in 3 seasons, one file per episode.

The videos go online from 1 to 14 February 2027. Watch them in order: [full playlist](https://www.youtube.com/playlist?list=PLeL4DPoBmJ5k)

## How to use it

1. Open the file of your episode and read it from top to bottom.
2. All names and addresses are lab examples (homelabit.local, 192.168.10.x). Change them to fit your own lab.
3. Make a snapshot before you start. Some labs erase disks, change the network or change the login.
4. Use your own passwords, keys and secrets. Never put them on GitHub.

> **Please note:** the commands come from the slides of the videos. They were not tested step by step on a lab machine yet. If a step works differently in your lab, open an issue with the command and the message you see. Please leave out passwords, public IP addresses and company names.

## The lab

| Name | Address | Job |
|---|---|---|
| DEB01 | 192.168.10.70 | Main server |
| DEB02 | 192.168.10.71 | Second server, from Episode 05 |
| DEB03 | 192.168.10.72 | Third server, from Episode 19 |
| DC01 | 192.168.10.10 | Windows domain controller and DNS |
| LNX01, WIN11-01 | DHCP | Clients |

## Season 1: Foundation

| Episode | Title | Video | Commands |
|---|---|---|---|
| 01 | Download and install | [1 Feb 2027](https://youtu.be/RKim7FSzz94) | [Debian13_EP01_commands.txt](commands/Debian13_EP01_commands.txt) |
| 02 | Initial settings | [2 Feb 2027](https://youtu.be/jnP6QAhNy4k) | [Debian13_EP02_commands.txt](commands/Debian13_EP02_commands.txt) |
| 03 | Packages, updates and sudo | [3 Feb 2027](https://youtu.be/YOcOYxyvUcE) | [Debian13_EP03_commands.txt](commands/Debian13_EP03_commands.txt) |
| 04 | Time and SSH | [4 Feb 2027](https://youtu.be/BaP99myNUDg) | [Debian13_EP04_commands.txt](commands/Debian13_EP04_commands.txt) |
| 05 | SSH advanced | [5 Feb 2027](https://youtu.be/kFPJgaTxBf8) | [Debian13_EP05_commands.txt](commands/Debian13_EP05_commands.txt) |
| 06 | Disks, LVM and RAID | [6 Feb 2027](https://youtu.be/qJT_oKMxQkQ) | [Debian13_EP06_commands.txt](commands/Debian13_EP06_commands.txt) |
| 07 | Logs and web admin tools | [6 Feb 2027](https://youtu.be/zOhUbdft0LU) | [Debian13_EP07_commands.txt](commands/Debian13_EP07_commands.txt) |
| 08 | Desktops and remote access | [7 Feb 2027](https://youtu.be/Pm7QKKe1pJI) | [Debian13_EP08_commands.txt](commands/Debian13_EP08_commands.txt) |

## Season 2: Network and Security

| Episode | Title | Video | Commands |
|---|---|---|---|
| 09 | Firewall and network tools | [7 Feb 2027](https://youtu.be/qlfnmksv_Bw) | [Debian13_EP09_commands.txt](commands/Debian13_EP09_commands.txt) |
| 10 | Certificates and login protection | [8 Feb 2027](https://youtu.be/FgNcHuuebGM) | [Debian13_EP10_commands.txt](commands/Debian13_EP10_commands.txt) |
| 11 | Auditd and AppArmor | [8 Feb 2027](https://youtu.be/pFmg7BJ2XS4) | [Debian13_EP11_commands.txt](commands/Debian13_EP11_commands.txt) |
| 12 | Scan and detect | [9 Feb 2027](https://youtu.be/0Rh81_OTZDA) | [Debian13_EP12_commands.txt](commands/Debian13_EP12_commands.txt) |
| 13 | VPN: WireGuard and OpenVPN | [9 Feb 2027](https://youtu.be/q5MC6EToM5Y) | [Debian13_EP13_commands.txt](commands/Debian13_EP13_commands.txt) |

## Season 3: Core Services

| Episode | Title | Video | Commands |
|---|---|---|---|
| 14 | DNS with BIND, part 1 | [10 Feb 2027](https://youtu.be/M82f8bB0b04) | [Debian13_EP14_commands.txt](commands/Debian13_EP14_commands.txt) |
| 15 | DNS with BIND, part 2 | [10 Feb 2027](https://youtu.be/LZYt1z9GJwQ) | [Debian13_EP15_commands.txt](commands/Debian13_EP15_commands.txt) |
| 16 | DHCP: Kea and Dnsmasq | [11 Feb 2027](https://youtu.be/-r2mbs8UzXg) | [Debian13_EP16_commands.txt](commands/Debian13_EP16_commands.txt) |
| 17 | NFS and iSCSI | [11 Feb 2027](https://youtu.be/1CCOpe7zflk) | [Debian13_EP17_commands.txt](commands/Debian13_EP17_commands.txt) |
| 18 | Samba and FTP | [12 Feb 2027](https://youtu.be/UfsX_mNEEsI) | [Debian13_EP18_commands.txt](commands/Debian13_EP18_commands.txt) |
| 19 | Debian and Active Directory | [12 Feb 2027](https://youtu.be/MAqQeWQbxOo) | [Debian13_EP19_commands.txt](commands/Debian13_EP19_commands.txt) |
| 20 | OpenLDAP | [13 Feb 2027](https://youtu.be/oQXGyOQsw98) | [Debian13_EP20_commands.txt](commands/Debian13_EP20_commands.txt) |
| 21 | File sync and DRBD | [13 Feb 2027](https://youtu.be/Roc-64u7b0g) | [Debian13_EP21_commands.txt](commands/Debian13_EP21_commands.txt) |
| 22 | GlusterFS, part 1 | [14 Feb 2027](https://youtu.be/BL3nKjPmg2g) | [Debian13_EP22_commands.txt](commands/Debian13_EP22_commands.txt) |
| 23 | GlusterFS, part 2 | [14 Feb 2027](https://youtu.be/9aeVKmUmi0g) | [Debian13_EP23_commands.txt](commands/Debian13_EP23_commands.txt) |

## Sources

Lab steps adapted from [Server World](https://www.server-world.info) and the official Debian documentation.

Independent training by Home Lab IT. Not affiliated with or endorsed by the Debian Project. Debian is a registered trademark owned by Software in the Public Interest, Inc.
