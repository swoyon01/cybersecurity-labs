# TryHackMe: Brute It — Write-up

A walkthrough of my experience completing the [Brute It room on TryHackMe](https://tryhackme.com/room/bruteit). This repository documents the steps visible in my screenshots, from web enumeration to gaining root access.

> **Spoiler warning:** This write-up and its screenshots reveal room findings, credentials, and flags. Try the room yourself first!
>
> **For educational use only:** These techniques were performed against an authorized TryHackMe lab. Only test systems you own or have explicit permission to assess.

## Repository structure

```text
brute-it-writeup/
├── 01-reconnaissance/       # Target overview
├── 02-enumeration/          # Directory and page-source findings
├── 03-exploitation/         # Admin panel and SSH key
├── 04-post-exploitation/    # SSH access and user flag
├── 05-privilege-escalation/ # Sudo finding and root access
├── 06-flags/                # Links to flag screenshots
├── screenshots/             # All 18 original screenshots
├── scripts/                 # Notes about scripts
├── .gitignore
└── README.md
```

Browse the numbered folders for separate notes on each phase. The full summary is also below.

## Room overview

| Item | Details |
| --- | --- |
| Platform | TryHackMe |
| Room | Brute It |
| Lab target in screenshots | `10.113.180.38` |
| Attacking system | Kali Linux |
| Topics | Directory enumeration, web authentication, SSH keys, password auditing, Linux privilege escalation |

The target IP was specific to my lab session. Replace it with your assigned machine IP when reproducing the steps.

## Tools used

- **Gobuster** — discover web directories.
- **Browser developer tools / page source** — inspect the login page.
- **Hydra** — test credentials against SSH in the lab.
- **John the Ripper and ssh2john** — audit the encrypted SSH private key's passphrase.
- **SSH and standard Linux commands** — access and explore the target.

## 1. Web enumeration

The target displayed the Apache2 Ubuntu default page. I used Gobuster with the `common.txt` wordlist to look for additional paths:

```bash
gobuster dir -u http://10.113.180.38 -w /usr/share/wordlists/dirb/common.txt
```

The results included `/admin/`, which redirected to an admin login page. Some requests timed out during the scan, so the results should not be treated as necessarily exhaustive.

![Gobuster discovers the admin directory](screenshots/image-6.png)

## 2. Inspect the admin login page

Visiting `/admin/` revealed a login form. An incorrect attempt returned `Username or password invalid`.

![Admin login page](screenshots/image-3.png)

I inspected the page source and found a comment containing a useful clue: the admin username was `admin`. The form used the fields `user` and `pass`.

![Page source reveals the admin username](screenshots/image-5.png)

I also tried a Hydra wordlist attack against the **SSH service** using the username `admin`. The screenshot shows attempts in progress, not a successful SSH login. It does not show how the web admin password was obtained.

![SSH password attempts in progress](screenshots/image-8.png)

The next relevant screenshot shows the authenticated admin panel, which contained a web flag and a link to John's RSA private key. The exact steps used to obtain the web admin credentials were not captured in the supplied screenshots.

![Admin panel with a link to the RSA private key](screenshots/image-9.png)

## 3. Audit the SSH private key

After obtaining the RSA private key, I checked its header and confirmed that it was encrypted. I converted it to a format John the Ripper could process and tested its passphrase against the `rockyou.txt` wordlist:

```bash
head -n 2 id_rsa
/usr/share/john/ssh2john.py id_rsa > key.hash
john key.hash --wordlist=/usr/share/wordlists/rockyou.txt
```

John recovered the key passphrase in the lab. I then restricted the private key's file permissions:

```bash
chmod 600 id_rsa
```

![Auditing the encrypted private key](screenshots/image-11.png)

## 4. SSH access and user flag

I used the private key to connect as `john`, entering the recovered passphrase when prompted:

```bash
ssh -i id_rsa john@10.113.180.38
```

After logging in, I found and read `user.txt`:

```bash
ls
cat user.txt
```

![SSH access and the user flag](screenshots/image-14.png)

## 5. Privilege escalation

The sudo privileges shown in the screenshot allowed `john` to run `/bin/cat` as root without a password. I used that permission to read the system's shadow file and inspect the root account's password hash:

```bash
sudo cat /etc/shadow | grep root
```

![Sudo privileges and reading the shadow file](screenshots/image-17.png)

The final root screenshot shows a successful switch to the root account using `su root`, followed by reading `root.txt`:

```bash
su root
whoami
cd /root
cat root.txt
```

![Root access and root flag](screenshots/image-1.png)

**Note:** The supplied screenshots do not show the intermediate steps used to recover the root password, so I have not reconstructed or assumed them. Add those commands here if you have your notes.

## 6. Room completed

![TryHackMe room completion screen](screenshots/image-2.png)

## Key takeaways

- Directory enumeration can reveal application endpoints not linked from the default page.
- HTML source comments can unintentionally disclose usernames or other sensitive information.
- Exposed private keys and weak key passphrases can lead to unauthorized access.
- Allowing a general-purpose file-reading tool to run as root can expose sensitive files and create a privilege-escalation path.
- Protect admin authentication, use strong unique credentials and passphrases, restrict sensitive files, and grant only the sudo permissions users need.

## Screenshots

All 18 original screenshots are included in [`screenshots/`](screenshots/). Some are similar or show intermediate steps; the most relevant ones are embedded above. They include challenge spoilers, lab IP addresses, passphrases and password hashes. Review and redact them before publishing if you do not want those details visible.
