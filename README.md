[README.md](https://github.com/user-attachments/files/35539185/README.md)
# IT-RESEARCH# ShopBot: full-stack prototype

Customer chat, shopkeeper workbench (orders, stock and expiry, reconciliation) and a live AI, for duka, pharmacy and hardware shops in Mukono town.

```
shopbot/
├── server.js          Backend: HTTP server, JSON API, PIN login, AI proxy (no dependencies)
├── public/index.html  Frontend: customer chat + shopkeeper screens (plain HTML, CSS, JavaScript)
├── data/db.json       Created automatically on first run (orders and stock)
├── test/api.test.js   API tests
├── .env.example       Settings template
└── package.json
```

## Run it on your computer

1. Install Node.js 18 or newer (https://nodejs.org).
2. Copy `.env.example` to `.env` and set at least `SHOP_PIN`. Add `ANTHROPIC_API_KEY` for the live AI and `WHATSAPP_NUMBER` for the WhatsApp button.
3. In this folder run: `node server.js`
4. Open http://localhost:3000 (customer) and http://localhost:3000/#shopkeeper (shopkeeper, asks for the PIN).

There is nothing to install: the server uses only what Node.js already includes.

## How the two sides connect

- **Customers** open the plain address. They only see the chat, the bill and the shop directory.
- **The shopkeeper** opens the address ending in `#shopkeeper` and enters the PIN. New orders appear within about 5 seconds, from any customer's phone.
- Prices and totals are always calculated on the server, so a customer cannot change a price. Stock is checked when an order is placed and again when it is confirmed.
- The AI runs on the server, so the API key is never sent to the browser. It can calculate totals and place orders. If no key is set (or the daily limit is reached) the bot falls back to its built-in answers.

## Put it online

Use any host that runs Node.js (Render, Railway, Fly.io, a VPS). On Render: create a **Web Service** from your Git repo, set the start command to `node server.js`, and add the settings from `.env.example` as environment variables.

Free hosts often reset the disk when the service restarts, which would erase orders and stock. For a real pilot attach a persistent disk and point `DB_FILE` at it, or replace the JSON store with a database (see "Next steps").

Then make the poster QR code point to your public address (the plain one, without `#shopkeeper`). Anyone can scan it with no account.

## API

Public:

| Method and path | Purpose |
|---|---|
| `GET /api/shops` | Shops with products, prices and stock |
| `GET /api/config` | WhatsApp number and whether AI is on |
| `POST /api/orders` | Place an order: `{shop, items:[{name, qty}]}` |
| `POST /api/ai` | Chat with the AI: `{shop, message, history}` |

Shopkeeper only (send the PIN in the `x-shop-pin` header):

| Method and path | Purpose |
|---|---|
| `GET /api/orders` | All orders |
| `POST /api/orders/:id/confirm` | Confirm, record payment `{pay}`, deduct stock |
| `POST /api/orders/:id/decline` | Decline an order |
| `POST /api/stock` | Add or restock a product `{shop, name, unit, price, qty, expiry}` |
| `POST /api/stock/restock` | Add stock `{shop, name, qty}` |
| `DELETE /api/stock?shop=&name=` | Remove a product |

## Tests

Start a throwaway server, then run the tests:

```
SHOP_PIN=4321 PORT=3111 DB_FILE=/tmp/test-db.json node server.js
node test/api.test.js
```

## Security notes

- Change the default PIN before going live. The PIN is a simple shared secret, fine for a pilot. For several staff, add real accounts.
- Orders, AI calls and PIN attempts are rate limited per visitor. If you host behind a proxy, keep it configured to set `x-forwarded-for`.
- Customer phone numbers and names are not collected. If you add them later, follow Uganda's Data Protection and Privacy Act and tell customers what you store.

## Next steps

- Customer order status updates (the customer's page cannot yet see "confirmed").
- A database (Postgres or Supabase) instead of `db.json`, and staff accounts.
- Real Mobile Money checks (MTN MoMo and Airtel APIs) instead of recording the method by hand.
