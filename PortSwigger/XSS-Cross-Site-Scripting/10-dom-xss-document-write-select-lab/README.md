# 📘 10 Lab: DOM XSS in document.write Sink Using Source location.search Inside a Select Element

> **Lab URL:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink-write-sink-select-element)
> **Category:** Cross-site scripting (DOM-based)
> **Difficulty:** 🟢 Apprentice
> **Status:** ✅ Solved

---

## 📋 Lab Description

This lab's product page includes a "Check stock" form that lets a user pick a store from a `<select>` dropdown. The dropdown's options are built entirely client-side: a script reads the `storeId` query parameter straight out of `location.search` and writes it into the page using `document.write`, with no encoding or sanitization.

Because the attacker-controlled value is written directly into the HTML via `document.write`, it's possible to break out of the generated markup entirely and inject arbitrary HTML/JavaScript — a classic DOM-based XSS vulnerability.

To solve the lab, craft a URL whose `storeId` parameter escapes the `<select>`/`<option>` context and injects a new element that triggers `alert(1)`.

> **Scope:** This walkthrough is for the intentionally vulnerable PortSwigger training lab only. Do not test these techniques against systems you do not own or have explicit authorization to test.

---

## 🔍 Reconnaissance

### Step 1: Explore the "Check stock" feature

On a product page, the stock-check form submits to `/product/stock` as a standard `POST` with `productId` and `storeId` parameters:

```
POST /product/stock HTTP/2
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

productId=1&storeId=London
```

This confirms the dropdown's selected value is just a plain string passed along with the request — nothing unusual yet from the server's side.

<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_17_37" src="https://github.com/user-attachments/assets/1be6e9fc-cfc9-4fa7-81f7-5b32724abdf5" />


### Step 2: Inspect how the dropdown is actually built

Viewing the page's network response / DevTools **Network** tab reveals the dropdown isn't rendered server-side at all — it's constructed on the client by an inline script:

```javascript
var stores = ["London","Paris","Milan"];
var store = (new URLSearchParams(window.location.search)).get('storeId');
document.write('<select name="storeId">');
if(store) {
    document.write('<option selected>'+store+'</option>');
}
for(var i=0;i<stores.length;i++) {
    if(stores[i] === store) {
        continue;
    }
    document.write('<option>'+stores[i]+'</option>');
}
document.write('</select>');
```

This is the vulnerable sink: `store` is read directly from `location.search` (the `storeId` query parameter) and concatenated straight into a `document.write()` call with **no HTML-encoding** whatsoever.

<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_21_46" src="https://github.com/user-attachments/assets/128c3cd3-a4c0-4364-a79a-0af44380ac82" />


### Step 3: Confirm the reflection

Navigate to:
```
/product?productId=1&storeId=Bangladesh
```

The dropdown now shows "Bangladesh" as a selected option — even though it's not one of the hardcoded store names — confirming the parameter is reflected unencoded directly into the page.

<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_17_25" src="https://github.com/user-attachments/assets/69271a19-87c8-4173-aa7e-4fcab386a8cb" />

<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_25_06" src="https://github.com/user-attachments/assets/a5bcb5e0-bd90-4dbd-ae5c-418bce043049" />


---

## 🚀 Exploitation

### Step 4: Break out of the `<option>` element

Since the value is written with no encoding, closing the `<option>` and `<select>` tags early allows injecting arbitrary markup after them. Craft the following payload:

```
"></select><img src=1 onerror=alert(1)>
```

URL-encoded as the `storeId` parameter:
```
/product?productId=1&storeId=%22%3E%3C%2Fselect%3E%3Cimg%20src%3D1%20onerror%3Dalert(1)%3E
```

Breaking down why this works:
- `">` closes the injected `<option selected>` tag early
- `</select>` closes the dropdown markup cleanly
- `<img src=1 onerror=alert(1)>` is a new element with a deliberately broken image source, so its `onerror` handler fires immediately, executing `alert(1)`

### Step 5: Trigger the payload

Navigating to the crafted URL fires the `alert(1)` popup immediately on page load, and the lab banner flips to **Solved**.

<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_29_00" src="https://github.com/user-attachments/assets/5aeb8750-5313-4836-ac5d-99c29a9404e9" />
<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_28_04" src="https://github.com/user-attachments/assets/ac4deabd-ba79-45cf-8659-7d0226611c37" />



### Step 6: Confirm solved state

Returning to the site's home page confirms the lab has been solved.

<img width="2559" height="1251" alt="Screenshot_2026-12-26_08_28_15" src="https://github.com/user-attachments/assets/cbcc9ab9-b371-435c-a389-0a28cda1eb5e" />

---

## 🔄 Attack Flow Summary

| Step | Action | Expected result |
|---|---|---|
| 1 | Submit the normal "Check stock" form | Confirms `storeId` is a plain client-supplied parameter |
| 2 | Inspect the inline script in DevTools | Reveals `location.search`'s `storeId` is written unencoded via `document.write` |
| 3 | Navigate with `?storeId=Bangladesh` | Confirms the parameter is reflected directly into the dropdown, unencoded |
| 4–5 | Inject `">"></select><img src=1 onerror=alert(1)>` as `storeId` | Breaks out of the `<option>`/`<select>` context; `alert(1)` fires |
| 6 | Reload the page | Lab marked as **Solved** |

---

## 🧠 Key Takeaways

### 1. Root cause

The application takes a value directly from the URL (`location.search`) — a source fully controlled by whoever crafts the link — and writes it into the DOM via `document.write()` without any HTML-encoding. `document.write` is a classic **DOM XSS sink**: anything passed to it is parsed and rendered as raw HTML, not safely inserted as text.

### 2. Impact

Because the vulnerability is entirely client-side, an attacker only needs to get a victim to click a crafted link (no server interaction or stored payload required) to execute arbitrary JavaScript in the victim's browser session — enabling session hijacking, credential theft, or any other client-side attack XSS typically allows.

### 3. Mitigation strategies

| Defense | Recommendation |
|---|---|
| **Avoid `document.write` entirely** | Prefer safe DOM APIs like `textContent`, `createElement`, and `appendChild` which don't parse their input as HTML. |
| **Always encode untrusted data before inserting into HTML** | If dynamic HTML generation is unavoidable, HTML-encode any value taken from `location.search`, `location.hash`, or any other client-controlled source before concatenating it into markup. |
| **Treat all URL-derived data as untrusted input** | `location.search`/`location.hash` are attacker-controlled by design (an attacker crafts and shares the link) — never trust them implicitly, even though they "come from the same site." |
| **Use a strict Content Security Policy (CSP)** | A well-configured CSP can prevent inline `onerror`/`onload` handlers and inline scripts from executing, providing defense-in-depth even if an injection point exists. |
| **Use templating/rendering libraries with automatic escaping** | Modern frameworks (React, Vue, etc.) auto-escape by default; avoid manual string concatenation into HTML wherever possible. |

---

## 📚 References

- [PortSwigger — DOM-based vulnerabilities](https://portswigger.net/web-security/dom-based)
- [PortSwigger — DOM XSS in document.write sink using source location.search inside a select element (lab)](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink-write-sink-select-element)
- [OWASP — DOM-based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)

---

## 📸 Screenshots

All screenshots:

1. `01-post-product-stock-request.png` — baseline `POST /product/stock` request with a legitimate `storeId`
2. `02-vulnerable-inline-script.png` — DevTools showing the vulnerable `document.write` sink reading `location.search`
3. `03-storeid-reflected-unencoded.png` — confirming arbitrary `storeId` values are reflected into the dropdown
4. `04-alert-fired-lab-solved.png` — final payload executing `alert(1)`, lab marked as solved
5. `05-lab-solved-homepage.png` — confirmation of solved status back on the shop homepage

> 📝 **Author:** Saber Hasan Swoyon
> 📅 **Date solved:** 2026-12-26
