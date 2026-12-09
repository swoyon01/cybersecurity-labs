# 📘 01 Lab: Exploiting an API Endpoint Using Documentation

> **Lab URL:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation)
> **Category:** API testing
> **Difficulty:** 🟢 Apprentice
> **Status:** ✅ Solved

---

## 📋 Lab Description

This lab's **My Account** page doesn't submit its email-change form to the usual `/my-account/change-email` endpoint. Instead, the form calls a JavaScript function that sends the request to an internal REST API at `/api/user`. This hints that a broader API exists behind the normal web UI — one that may expose more functionality than the UI ever uses.

The API's own documentation, served at `/api/`, is reachable without authentication and lists **every** endpoint the API supports — including a `DELETE` method on `/user/[username]` that the web application's UI never calls or links to anywhere.

To solve the lab, use the API's own documentation to find and call the undocumented-in-the-UI `DELETE` endpoint, and delete the user `carlos`.

> **Scope:** This walkthrough is for the intentionally vulnerable PortSwigger training lab only. Do not test these techniques against systems you do not own or have explicit authorization to test.

---

## 🔍 Reconnaissance

### Step 1: Discover the hidden API from the page source

Inspect the response for **My Account** in Burp. The email-change form doesn't post to the expected endpoint — it calls a JS handler that posts to a REST API instead:

```html
<form class='login-form' name='email-change-form' onsubmit='changeEmail(this, event)' action='/api/user'>
    ...
</form>
<script src='/resources/js/api/changeEmail.js' type='application/javascript'></script>
```

This reveals that the application is backed by a separate `/api/user` endpoint, not just the page-based form handler used elsewhere in the app.

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_35_52" src="https://github.com/user-attachments/assets/e17705e1-02be-4cd8-b52e-deb6ebd8180e" />


### Step 2: Probe the API directly

Send a request to the API endpoint without a username in the path, to see how it responds:

```
PATCH /api/user/ HTTP/2
Content-Type: text/plain;charset=UTF-8

{"email":"hello@go.com"}
```

```
HTTP/2 400 Bad Request
{"error":"Malformed URL: expecting an identifier"}
```

This confirms the endpoint expects a username as part of the URL path (`/api/user/<username>`).

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_38_27" src="https://github.com/user-attachments/assets/372f7ba4-0ab0-4f0c-8c20-45c08244e6ff" />


### Step 3: Read the API's own documentation

Browse to `/api/` directly. The API serves its own documentation, with no authentication required, listing every supported verb, endpoint, and parameter:

| Verb | Endpoint | Parameters | Response |
|---|---|---|---|
| `GET` | `/user/[username: String]` | `{}` | `200 OK`, User |
| `DELETE` | `/user/[username: String]` | `{}` | `200 OK`, Result |
| `PATCH` | `/user/[username: String]` | `{"email": String}` | `200 OK`, User |

The `DELETE` method is never used or linked to by the application's actual UI — the only way to discover it is by reading the API documentation directly.

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_40_59" src="https://github.com/user-attachments/assets/ac83a48a-19fb-45fe-91b6-89b031b6f9cc" />

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_40_53" src="https://github.com/user-attachments/assets/18d82643-cd64-47de-882a-e9a06b84f031" />


---

## 🚀 Exploitation

### Step 4: Call the undocumented-in-the-UI DELETE endpoint

The documentation page includes an interactive test console ("Toolkit") for each endpoint. Using the `DELETE` panel, enter `carlos` as the username, which generates the equivalent request:

```bash
curl -X DELETE 'https://<lab-id>.web-security-academy.net/api/user/carlos' -d '{}'
```

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_43_26" src="https://github.com/user-attachments/assets/3626a931-2846-4cc1-8eed-0e250e53e8a4" />


### Step 5: Send the request

Clicking **Send Request** returns:

```
Status: 200

{
  "status": "User deleted"
}
```

The lab banner flips to **Solved**.

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_43_41" src="https://github.com/user-attachments/assets/2469a78c-0219-4dfb-b73a-34257d55a304" />


### Step 6: Confirm the deletion

Using the `GET` panel to look up `carlos` again confirms the account no longer exists:

```
Status: 400

{
  "type": "ClientError",
  "code": 404,
  "error": "User not found"
}
```

<img width="2559" height="1251" alt="Screenshot_2026-12-09_21_44_40" src="https://github.com/user-attachments/assets/c38b72d2-4f33-47b4-9c35-2bd38b42b623" />


---

## 🔄 Attack Flow Summary

| Step | Action | Expected result |
|---|---|---|
| 1 | Inspect My Account's form | Reveals it posts to a hidden `/api/user` REST API |
| 2 | Send a malformed request to the API | `400 Bad Request`, confirms a username path segment is expected |
| 3 | Browse to `/api/` | The API's own documentation lists every endpoint, including an unused `DELETE` method |
| 4–5 | Use the documentation's Toolkit to send `DELETE /api/user/carlos` | `200 OK`, "User deleted"; lab marked as solved |
| 6 | `GET /api/user/carlos` again | `404 Not Found`, confirming the account was deleted |

---

## 🧠 Key Takeaways

### 1. Root cause

The API exposes significantly more functionality (including destructive operations like `DELETE`) than the application's own front end ever uses, and that extra functionality is discoverable simply by reading documentation the API serves to anyone, with no authentication or authorization check on who can view it or call the endpoints it describes.

### 2. Impact

An attacker who finds (or is handed) API documentation gains a map of every capability the backend exposes — including ones the UI was never built to call, and which may have been given little to no access-control scrutiny since "no one uses them from the UI." Here it results in unauthorized account deletion; in a real system, it could expose far more dangerous unused functionality.

### 3. Mitigation strategies

| Defense | Recommendation |
|---|---|
| **Don't expose API documentation publicly without reason** | Documentation intended for internal/developer use should require authentication, or be hosted somewhere not reachable by the public internet at all. |
| **Enforce access control per endpoint, not per UI flow** | Every API endpoint needs its own authorization check, regardless of whether the UI currently calls it — "unused by the front end" is not a security boundary. |
| **Minimize exposed functionality** | Don't ship endpoints (especially destructive ones like `DELETE`) that aren't actually needed by any client, and remove dead/unused endpoints during cleanup. |
| **Treat the API surface as the real attack surface** | Security review and testing should cover the full API as documented or discoverable, not just the subset of calls the web UI happens to make. |
| **Rate-limit and log sensitive operations** | Destructive endpoints like account deletion should be monitored and rate-limited regardless of how they're reached. |

---

## 📚 References

- [PortSwigger — API testing](https://portswigger.net/web-security/api-testing)
- [PortSwigger — Exploiting an API endpoint using documentation (lab)](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

---

## 📸 Screenshots

All screenshots :

1. `01-burp-my-account-reveals-api-endpoint.png` — My Account's form revealing the hidden `/api/user` endpoint
2. `02-burp-api-malformed-url.png` — a malformed request confirming the API expects a username path segment
3. `03-api-documentation-page.png` — the API's own documentation listing GET, DELETE, and PATCH endpoints
4. `04-toolkit-delete-carlos-request.png` — the documentation's interactive Toolkit, DELETE request for carlos, before sending
5. `05-toolkit-delete-success-solved.png` — the DELETE request succeeding, lab marked as solved
6. `06-toolkit-get-carlos-not-found.png` — confirming carlos no longer exists after deletion

> 📝 **Author:** Saber Hasan Swoyon
> 📅 **Date solved:** 2026-12-09
