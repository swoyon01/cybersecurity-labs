# 01 Lab: Excessive Trust in Client-Side Controls

> **Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/logic-flaws/external/lab-excessive-trust-in-client-side-controls)
> **Track:** Business Logic Vulnerabilities
> **Difficulty:** Apprentice
> **Status:** ✅ Solved

---

## 🎯 Objective

The shop application accepts the product price directly from the client when an item is added to the cart. By intercepting the `POST /cart` request and changing the `price` parameter to a much lower value, we can buy the expensive leather jacket for a fraction of its real cost and complete the order — solving the lab.

---

## 🛠️ Tools

- Burp Suite Community Edition (Proxy + Repeater)
- Firefox (Burp Browser)
- PortSwigger Web Security Academy lab instance

---

## 🔍 Vulnerability Background

When a user clicks **Add to cart**, the browser sends a request like this:

```http
POST /cart HTTP/2
Content-Type: application/x-www-form-urlencoded

productId=1&redir=PRODUCT&quantity=1&price=133700
```

The `price` value (`133700`, i.e. $1337.00 in cents) is taken **from the client** and stored in the cart server-side without being checked against the real product price. Because the application trusts this client-supplied value, an attacker can simply change it to anything they want — for example `100` ($1.00) — and the server will happily use that price at checkout.

This is a classic **business logic flaw**: the price is a security-sensitive value that should be determined by the server from its own product database, never supplied by the user.

---

## 🔍 Step-by-Step Methodology

### Step 1 — Browse the Shop and Note the Target

Opened the lab storefront. The account has **$100.00 store credit**, and the target item — *Lightweight "l33t" Leather Jacket* — costs **$1337.00**, which is far more than the available credit.

<img width="2559" height="1251" alt="Screenshot_2026-12-31_04_59_07" src="https://github.com/user-attachments/assets/99bf30de-6541-43c9-932c-f45dd20c949f" />


---

### Step 2 — Add the Jacket to the Cart

Opened the product page and clicked **Add to cart**. The cart now shows the jacket at its full price of **$1337.00** with a total of **$1337.00** — well over our budget.

<img width="2559" height="1251" alt="Screenshot_2026-12-31_05_00_07" src="https://github.com/user-attachments/assets/b79f24bf-962a-4b0b-a229-44528dd640af" />


---

### Step 3 — Intercept the Add-to-Cart Request

With Burp Proxy intercepting traffic, clicked **Add to cart** again and captured the `POST /cart` request. The request body revealed the price being sent from the client:

```http
POST /cart HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<your-session-cookie>
Content-Type: application/x-www-form-urlencoded

productId=1&redir=PRODUCT&quantity=1&price=133700
```

The server responded with `302 Found` → `/product?productId=1`, and the item was added to the cart at $1337.00.

<img width="2559" height="1251" alt="Screenshot_2026-12-31_05_00_51" src="https://github.com/user-attachments/assets/3c1823ad-71c4-4b31-82cf-8b97551e7f6b" />


---

### Step 4 — Tamper with the `price` Parameter

Sent the request to **Burp Repeater** and changed the `price` value from `133700` to `100`:

```http
productId=1&redir=PRODUCT&quantity=1&price=100
```

Forwarded the request. The server again responded with `302 Found`, confirming it accepted the modified price without any validation.

<img width="2559" height="1251" alt="Screenshot_2026-12-31_05_01_08" src="https://github.com/user-attachments/assets/4fa9c4a4-6001-4b60-883a-947d4d318d1a" />


---

### Step 5 — Confirm the Cart Now Shows the Tampered Price

Reloaded the cart in the browser. The jacket now shows a price of **$1.00**, and with a quantity of **3** the total is **$3.00** — well within our $100.00 store credit.

<img width="2559" height="1251" alt="Screenshot_2026-12-31_05_01_28" src="https://github.com/user-attachments/assets/f1e8ae60-39dd-4e06-ab53-096f771b621e" />


---

### Step 6 — Place the Order and Solve the Lab

Clicked **Place order**. The order was confirmed at a total of **$3.00**, the store credit dropped from $100.00 to **$97.00**, and the lab was marked as **Solved**. 🎉
<img width="2559" height="1251" alt="Screenshot_2026-12-31_05_01_41" src="https://github.com/user-attachments/assets/9f717cce-c4ed-41bc-baef-0e14bd62c636" />


---

## 📝 Attack Flow Summary

| Step | Action | Tool | Purpose |
|------|--------|------|---------|
| 1 | Browse the shop | Browser | Note the $1337.00 jacket vs. $100.00 credit |
| 2 | Add jacket to cart | Browser | See the normal cart total of $1337.00 |
| 3 | Intercept `POST /cart` | Burp Proxy | Observe the client-supplied `price=133700` |
| 4 | Change `price` to `100` | Burp Repeater | Tamper with the price the server trusts |
| 5 | Reload cart | Browser | Confirm the item is now $1.00 (total $3.00) |
| 6 | Place order | Browser | Buy the jacket cheaply and solve the lab |

---


## 🎯 Key Takeaways

1. **Never trust client-supplied prices** — any value that affects money (price, quantity discount, shipping cost, coupon amount) must be computed or validated server-side.
2. **Hidden fields are not protection** — the `price` parameter was in the request body, but nothing stops an attacker from editing it in Burp.
3. **Business logic flaws live outside the scanner's reach** — no payload, no injection; the application is simply doing what it was told.
4. **Repeater is ideal for tampering** — it lets you replay the exact request with a single value changed and compare responses.
5. **Check for the same pattern everywhere** — cart totals, order confirmation, refunds, and gift cards often repeat the same mistake.

---

## 🛡️ How This Is Fixed (Defender View)

- Look up the product price **server-side** from the database using `productId`; ignore any price sent by the client.
- Validate all monetary values on the server and reject requests where the client-supplied price doesn't match the catalog price.
- Sign or hash any client-side data that must round-trip, so tampering is detectable.
- Recalculate the cart total on the server at checkout, not in the browser.

---

## 🧩 Fixed Code — API Function (Mitigation)

The vulnerable endpoint trusted the `price` sent by the browser. The fixed version ignores that value entirely and resolves the price from the server-side product catalog using `productId`.

```js
// routes/cart.js — FIXED add-to-cart handler
const express = require('express');
const router = express.Router();
const { getProductById, addItemToCart } = require('../services/store');

/**
 * POST /cart
 * Body: productId, quantity, redir
 * NOTE: any client-supplied `price` is ignored on purpose.
 */
router.post('/cart', async (req, res) => {
  try {
    const productId = Number.parseInt(req.body.productId, 10);
    const quantity = Math.max(1, Number.parseInt(req.body.quantity, 10) || 1);

    if (!Number.isInteger(productId) || productId <= 0) {
      return res.status(400).json({ error: 'Invalid productId' });
    }

    // 1. Look up the product and its real price on the server.
    const product = await getProductById(productId);
    if (!product) {
      return res.status(404).json({ error: 'Product not found' });
    }

    // 2. Use ONLY the server-side price — never req.body.price.
    const serverPrice = product.price; // cents, from the database

    // 3. Store the authoritative price with the cart item.
    await addItemToCart(req.session.id, {
      productId: product.id,
      quantity,
      price: serverPrice,
    });

    return res.redirect(`/product?productId=${productId}`);
  } catch (err) {
    console.error('add-to-cart failed:', err);
    return res.status(500).json({ error: 'Internal server error' });
  }
});

module.exports = router;
```

```js
// services/store.js — price lookup + cart write
const db = require('../db');

async function getProductById(id) {
  // Parameterised query: returns { id, name, price } from the catalog
  return db.get('SELECT id, name, price FROM products WHERE id = ?', [id]);
}

async function addItemToCart(sessionId, item) {
  // Always persist the price resolved from the catalog, never the request body
  return db.run(
    'INSERT INTO cart_items (session_id, product_id, quantity, price) VALUES (?, ?, ?, ?)',
    [sessionId, item.productId, item.quantity, item.price]
  );
}

module.exports = { getProductById, addItemToCart };
```

**What changed:**

- `req.body.price` is **removed from the trust boundary** — the handler never reads it.
- The price comes from `getProductById()` (the catalog), so tampering with the request cannot change it.
- The cart total is computed server-side from the stored `price` values at checkout.

---


## 🛡️ How This Is Fixed (Defender View)

- Look up the product price **server-side** from the database using `productId`; ignore any price sent by the client.
- Validate all monetary values on the server and reject requests where the client-supplied price doesn't match the catalog price.
- Sign or hash any client-side data that must round-trip, so tampering is detectable.
- Recalculate the cart total on the server at checkout, not in the browser.

---

## ⚠️ Disclaimer

This repository is for **educational purposes only**. The techniques demonstrated here should only be practiced in authorized environments such as the PortSwigger Web Security Academy. Unauthorized testing on systems you do not own or have explicit permission to test is **illegal and unethical**.

---

## 🔗 References

- [PortSwigger Business Logic Vulnerabilities](https://portswigger.net/web-security/logic-flaws)
- [Excessive Trust in Client-Side Controls — Lab](https://portswigger.net/web-security/logic-flaws/external/lab-excessive-trust-in-client-side-controls)
- [Burp Repeater Documentation](https://portswigger.net/burp/documentation/desktop/tools/repeater)
- [Burp Proxy Documentation](https://portswigger.net/burp/documentation/desktop/tools/proxy)

---

*Happy Hacking! 🐱‍💻*
