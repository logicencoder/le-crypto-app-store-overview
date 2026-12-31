# Logic Encoder Crypto App Store

![Logic Encoder Crypto App Store in Telegram, five screens of one purchase side by side: the catalogue with four apps, the cart, the payment screen with the exact amount, the block confirmations, and Files Delivered](assets/crypto-app-store-catalogue-basket-payment-delivery.png)

Try it: [in the browser](https://logicencoder.com/app/) · [in Telegram](https://t.me/v52cfgr5452dbot/cryptoshop)

I did not set out to sell things. I wanted to find out what it takes to sell digital products at all. They are paid for in crypto, so I had to solve all kinds of problems, including the security around payments. It was demanding, and I learned a lot from it. I could not find anything like it anywhere, so I designed the whole architecture myself. It was also my test bed for security: a place to try out protections and test them.

Logic Encoder Crypto App Store (in Telegram: Le Crypto App Store) is a small shop with applications that lives right inside Telegram, and it opens in a normal browser too. You pick an app, pay in USDC or ETH from any wallet, and as soon as the payment is confirmed on the blockchain, the files come to you by themselves. Nobody has to send them by hand. It runs on the Ethereum **Sepolia test network**, so you pay with test tokens, not with real money.

> **About the screenshots:** the names, orders, transactions and wallet addresses in them are invented. The store itself is fully working.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Node.js, Fastify 5 |
| Data | DuckDB |
| Telegram | Telegram Mini App, Telegraf bot |
| Payments | ethers 6; USDC and ETH |
| Store page | HTML, CSS and JavaScript; QR code with an EIP-681 payment link; MetaMask button |
| Catalogue | WordPress plugin ([LE Shop](https://github.com/logicencoder/le-shop-plugin-overview)) or the store's own product list |

## Catalogue and cart

Every app has its card: what version it is, whether it is Live, Beta or still Unstable, how big the file is, what it needs to run, when it was last updated and what it costs. Some carry a badge such as HOT or NEW. You can also send somebody a link that opens Telegram straight on one product.

<img src="assets/crypto-app-store-catalogue.png" width="420" alt="Store catalogue: Awesamo, Tölök Rambo and MEXC Orderbook Full, each with version, status, size, requirements, update date, price and an Add button">

The cart is what you would expect: the apps you chose, their prices and the total. Changed your mind? Take anything out before you pay.

<img src="assets/crypto-app-store-cart.png" width="360" alt="Cart with two apps at 1.29 and 1.09 dollars, total 2.38 dollars, Proceed to Payment button">

## Payment

Once you check out, the order waits **15 minutes** for your payment. The payment screen gives you all you need:

- the order ID and what you are buying
- the exact amount to send (for example 2.380000 USDC for $2.38)
- the address of the store's wallet, with copy buttons for both
- a QR code that opens your wallet with the amount already filled in, and a MetaMask button

The owner can switch USDC and ETH on or off separately, and sets the rate for turning dollars into ETH.

<img src="assets/crypto-app-store-payment.png" width="360" alt="Send Payment screen on Sepolia testnet: 14:50 countdown, order ID, items, exact amount 2.380000 USDC, store wallet address and copy buttons">

Then the store watches the blockchain for you. On the screen "watching for your transaction" changes to "transaction detected", and a bar fills up with every confirmed block. How many blocks are enough is the owner's choice.

<img src="assets/crypto-app-store-confirming.png" width="360" alt="Payment screen after the transfer was found: Transaction detected, block confirmations 0 of 5, order ID and amount">

Here is one and the same moment from three places. On the left the bot reports a new order and the payment it found, in the middle the buyer looks at the payment screen, and on the right the owner's Blockchain Watcher is already counting confirmations for that order.

![One payment seen from three places: Telegram messages New order and Payment detected, the buyer's Send Payment screen with a countdown, and the owner's Blockchain Watcher with the order at 0 of 5 confirmations](assets/crypto-app-store-payment-and-blockchain-watcher.png)

## Delivery

When the payment is confirmed, the bot sends the zip file of every app you bought into your Telegram chat and the store shows **Files Delivered!** If you bought in the browser, you get download links instead. Things can go wrong too, and the owner hears about it: when an order is paid but its file is missing, or when a payment arrives after the order has already expired.

<img src="assets/crypto-app-store-delivered.png" width="360" alt="Files Delivered screen: green check, message that the files were sent to the Telegram chat, order ID and Back to Store button">

In Telegram you can read the whole purchase back as a conversation: payment detected, payment confirmed, the file and a summary. The owner sees the same order with the time of every step.

![A finished delivery: the Telegram chat with the zip file and order messages, the Files Delivered screen in the shop, and the owner's order detail with payment, item and the audit trail Created, Paying, Paid, Delivered](assets/crypto-app-store-telegram-delivery-and-audit-trail.png)

## Owner dashboard

This is the back room of the shop. Everything about the orders, the goods and the wallet is here in one place.

### Orders

All orders in one live list, with totals on top and a filter for every state they can be in: pending, paying, paid, delivered, expired, cancelled and more. Click an order and it opens where it is, with who bought it, what was paid, the transaction, the files that belong to it and its whole story from creation to delivery.

![Orders view: totals and status filters on top, the order table, and one delivered order opened with its order info, payment, two items and audit trail](assets/crypto-app-store-admin-orders.png)

On a narrow screen the table turns into cards and the menu moves to the bottom, so you can look after the shop from a phone.

![The shop catalogue in Telegram next to the owner's dashboard in its narrow layout, with one delivered order opened and the menu at the bottom](assets/crypto-app-store-shop-and-order-detail.png)

### Warehouse

Here are the products with their prices and versions. They can come from WordPress or from the store's own list, and you can switch between the two, import and export. The warehouse also keeps an eye on the files themselves: if one goes missing or somebody changes it, you see it here.

![Warehouse view: four products with price, version, zip on disk and status, the list of files and the file checker](assets/crypto-app-store-admin-warehouse.png)

### Wallet and Chain

What is in the wallet, what came in, what went out and how far the blockchain has got. While an order is being paid, you can see how many blocks it still has to wait for.

![Chain view: network, current block and token, one order at 3 of 5 block confirmations, the table of incoming payments and one outgoing send](assets/crypto-app-store-admin-chain.png)

### System, Logs and DB

System shows how the server is doing and how the orders ended. Logs are live. In DB you can look at the numbers of the store your own way.

![System view: uptime, memory and order figures and how the orders ended](assets/crypto-app-store-admin-system-overview.png)

### Settings

Which currencies the shop takes, the basket, downloads and the connection to the blockchain.

---

Private code: [le-crypto-app-store](https://github.com/logicencoder/le-crypto-app-store)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
