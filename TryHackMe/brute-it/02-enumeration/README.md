# 02 — Enumeration

I looked for web directories using Gobuster:

```bash
gobuster dir -u http://10.113.180.38 -w /usr/share/wordlists/dirb/common.txt
```

The scan found `/admin/`. Some requests timed out, so it may not have found every path.

![Gobuster output](../screenshots/image-6.png)

The admin page contained a login form. Its HTML source had a comment identifying `admin` as the username; the form fields were `user` and `pass`.

![Admin login](../screenshots/image-3.png)

![Username in page source](../screenshots/image-5.png)

[Back to the main write-up](../README.md)
