# 🔗 08 Lab: Stored XSS into Anchor href Attribute with Double Quotes HTML-Encoded

> **Lab URL:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-double-quotes-html-encoded)
> **Category:** Cross-site scripting (XSS)
> **Difficulty:** 🟢 Apprentice
> **Status:** ✅ Solved

---

## 📋 Lab Description

This lab's comment function lets visitors submit a **Website** field, which the application stores and later renders as the `href` of the commenter's name, like so:

```html
<a id="author" href="VALUE_OF_WEBSITE_FIELD">name</a>
```

Double quotes in the Website field **are** HTML-encoded, so an attacker cannot break out of the `href="..."` attribute to inject a new tag or event handler. However, the application places the field's value **entirely** inside the attribute without validating that it's a safe URL scheme. Since `href` accepts a `javascript:` URI, an attacker can set the whole attribute value to a `javascript:` payload, which executes when a victim clicks the link.

To solve the lab, post a comment whose **Website** field contains a `javascript:` URI that calls `alert(document.domain)`.

> **Scope:** This walkthrough is for the intentionally vulnerable PortSwigger training lab only. Do not test these techniques against systems you do not own or have explicit authorization to test.

---

## 🔍 Reconnaissance

### Step 1: Open a blog post and inspect the comments

Browse to a blog post (`/post?postId=2`) and scroll to the **Comments** section. Each comment shows the commenter's name as a clickable link.

<img width="2559" height="1251" alt="Screenshot_2026-12-02_18_31_36" src="https://github.com/user-attachments/assets/e1921baa-e9e6-4560-851b-5ef5817450ad" />

<img width="2559" height="1251" alt="Screenshot_2026-12-02_18_32_35" src="https://github.com/user-attachments/assets/ee8261da-fa74-4f09-adc1-ab570f894b51" />


### Step 2: Confirm the Website field becomes the link's href

Using the browser DevTools **Network** tab, inspect the raw HTML response for the post. The commenter's name is wrapped in an anchor tag whose `href` is taken directly from the **Website** field submitted with the comment, with no scheme validation:

```html
<a id="author" href="http://hack.com">test</a>
<a id="author" href="https://google.com">test</a>
```

This confirms that whatever URL is submitted in **Website** becomes the link's destination verbatim.

<img width="2559" height="1251" alt="Screenshot_2026-12-02_18_36_26" src="https://github.com/user-attachments/assets/1ff6c211-972e-4d52-8042-3e0b590df0fd" />


---

## 🚀 Exploitation

### Step 3: Submit a comment with a `javascript:` URI as the Website

On the blog post's comment form, fill in:

```
Comment:  we have to learn basic html before solving this lab.
Name:     seclists
Email:    normal@example.com
Website:  javascript:alert(1)
```

Since double quotes are encoded but the scheme itself isn't validated, the rendered link becomes:

```html
<a id="author" href="javascript:alert(1)">seclists</a>
```

<img width="2559" height="1251" alt="Screenshot_2026-12-02_18_49_28" src="https://github.com/user-attachments/assets/4ff766f5-0daa-407f-96d3-6cf59634aeb9" />


### Step 4: Submit and confirm

Click **Post Comment**. The confirmation page shows "Your comment has been submitted," and the lab banner flips to **Solved** with the message "Congratulations, you solved the lab!" (the simulated victim clicking the malicious author link is what triggers the `alert`).

<img width="2559" height="1251" alt="Screenshot_2026-12-02_18_49_39" src="https://github.com/user-attachments/assets/764dfe69-5c56-422d-8437-6b7e195bd4b2" />


---

## 🔄 Attack Flow Summary

| Step | Action | Expected result |
|---|---|---|
| 1 | Open a blog post and view its comments | Commenter names are rendered as links |
| 2 | Inspect the raw response in DevTools | The Website field's value is placed directly into the `href` attribute |
| 3 | Submit a comment with `Website = javascript:alert(1)` | The rendered link's `href` becomes the `javascript:` URI |
| 4 | Post the comment | The payload fires when the link is clicked; lab marked as solved |

---

## 🧠 Key Takeaways

### 1. Root cause

The application correctly HTML-encodes double quotes in the Website field, which prevents breaking out of the `href="..."` attribute. However, it fails to validate the URL **scheme** of the value it places inside that attribute. Because `href` accepts `javascript:` URIs, attribute-escaping alone isn't enough — the entire attribute value is attacker-controlled and executable.

### 2. Impact

A stored XSS payload here persists for every visitor who views the comment and clicks the crafted author link, enabling cookie/session theft, account takeover, or further attacks in the victim's browser session — all without the attacker needing to break out of any HTML tag.

### 3. Mitigation strategies

| Defense | Recommendation |
|---|---|
| **Validate URL schemes** | Only allow `http:`/`https:` (and other known-safe schemes) for user-supplied URLs; reject `javascript:`, `data:`, `vbscript:`, etc. |
| **Use an allowlist, not a blocklist** | Explicitly allow known-safe schemes rather than trying to block known-bad ones. |
| **Context-aware output encoding isn't enough alone** | Encoding quotes prevents attribute breakout, but doesn't stop scheme-based attacks — both defenses are needed together. |
| **Content Security Policy (CSP)** | A strict CSP can prevent inline/`javascript:` URI execution even if a payload is injected. |
| **Sanitize on input and output** | Validate and sanitize user-supplied URLs both when stored and when rendered. |
| **Test with non-standard URL schemes** | Include `javascript:`, `data:`, and similar payloads in XSS test suites, not just `<script>` and quote-breakout attempts. |

---

## 📚 References

- [PortSwigger — Cross-site scripting (XSS)](https://portswigger.net/web-security/cross-site-scripting)
- [PortSwigger — Stored XSS into anchor href attribute with double quotes HTML-encoded (lab)](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-double-quotes-html-encoded)
- [OWASP — XSS Filter Evasion Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html)

---

## 📸 Screenshots

All screenshots:

1. `01-blog-post-comments.png` — the blog post's comment section, with author names shown as links
2. `02-devtools-author-href-unescaped.png` — DevTools response showing the Website field value placed directly into the `href` attribute
3. `03-comment-form-javascript-payload.png` — the comment form with `javascript:alert(1)` entered in the Website field
4. `04-lab-solved-comment-confirmation.png` — the comment confirmation page with the lab marked as solved

> 📝 **Author:** Hasan Abu Saber
> 📅 **Date solved:** 2026-12-06
