# Logic Encoder Crypto App Store

<img src="assets/crypto-app-store-catalogue.png" width="420" alt="Store catalogue: Awesamo, Tölök Rambo and MEXC Orderbook Full, each with version, status, size, requirements, update date, price and an Add button">

[Logic Encoder Crypto App Store](https://logicencoder.com/app/) (in Telegram: Le Crypto App Store) sells downloadable applications for crypto inside Telegram and in a normal browser. The buyer picks apps and pays in USDC or ETH from any wallet. The files are sent automatically once the payment is confirmed on the blockchain. The store runs on the Ethereum **Sepolia test network**, so purchases use test tokens. The project is also a testbed for security protections in a working shop: signed Telegram data, session fingerprints, rate limits and role-based admin access.

Open it in [Telegram](https://t.me/v52cfgr5452dbot/cryptoshop) or in the [browser](https://logicencoder.com/app/).

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Node.js, Fastify 5 |
| Data | DuckDB |
| Telegram | Telegram Mini App, Telegraf bot |
| Payments | ethers 6; one watcher for USDC transfers and plain ETH payments over a WebSocket to an Ethereum node, with a fallback provider |
| Store page | HTML, CSS and JavaScript; QR code with an EIP-681 payment link; MetaMask button |
| Catalogue | WordPress plugin ([LE Shop](https://github.com/logicencoder/le-shop-plugin-overview)) or the store's own product list |

## Catalogue and cart

Each app card shows the version, status (for example Live, Beta or Unstable), file size, requirements, last update, price and an optional badge such as HOT or NEW. A link of the form `t.me/<bot>/<app>?startapp=<product>` opens Telegram directly on one product. The cart lists the chosen apps with their prices and total. Any item can be removed before checkout.

<img src="assets/crypto-app-store-cart.png" width="360" alt="Cart with two apps at 1.29 and 1.09 dollars, total 2.38 dollars, Proceed to Payment button">

## Payment

Checkout creates an order that waits **15 minutes** for its payment. The payment screen shows:

- the order ID and the items
- the exact amount to send (for example 2.380000 USDC for $2.38)
- the store's wallet address, with copy buttons for both
- a QR code that opens a wallet with the amount already filled in, and a MetaMask button

USDC and ETH can each be switched on or off. ETH prices are converted from dollars at a rate the owner sets.

<img src="assets/crypto-app-store-payment.png" width="360" alt="Send Payment screen on Sepolia testnet: 14:50 countdown, order ID, items, exact amount 2.380000 USDC, store wallet address and copy buttons">

The server watches the chain and matches each incoming transfer of the exact amount to the oldest open order for that amount. The buyer sees it move from "watching for your transaction" to "transaction detected", then a bar that fills with each block confirmation. The number of confirmations is set by the owner.

<img src="assets/crypto-app-store-confirming.png" width="360" alt="Payment screen after the transfer was found: Transaction detected, block confirmations 0 of 5, order ID and amount">

## Delivery

When the payment is confirmed, the bot sends the zip file of each purchased app into the buyer's Telegram chat, and the store shows **Files Delivered!** A buyer in the browser gets download links instead. Each link works 3 times and for 48 hours. An order that is paid but has a missing file is marked as such for the owner. A payment that arrives after its order expired also raises an alert.

<img src="assets/crypto-app-store-delivered.png" width="360" alt="Files Delivered screen: green check, message that the files were sent to the Telegram chat, order ID and Back to Store button">

## Owner dashboard

The shop is run from a password-protected dashboard with four roles: owner, admin, operator and viewer.

- **Orders**: the live queue with status filters (pending, paying, paid, delivered, expired, cancelled). Each order has its items, payment and transaction link, and a timeline from creation to delivery.
- **Warehouse**: products, prices and versions, imported from WordPress or edited locally. Every deliverable file is checked on the disk against its SHA-256 hash.
- **Wallet** and **Chain**: balances, incoming and outgoing payments, the latest block and the confirmations in progress.
- **Logs**, **System** and **DB**: live logs, runtime figures and a read-only query window over the store database.
- **Settings**: payment currencies, confirmations, basket and download limits, and the provider order.

---

Private code: [le-crypto-app-store](https://github.com/logicencoder/le-crypto-app-store)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
