# Crypto Checkpoint

A small crypto payment gateway. Merchants sign up, create a payment or donation link for an amount, and share it. Each link gets its own fresh wallet address and QR code, and the app checks the Polygon network to see whether the payment has arrived. An admin side keeps an eye on merchants, links and the commission rate.

## What it does

**For merchants**

- Sign up and log in
- Create payment links and donation links with an amount, currency and note
- Every link gets a new wallet address and a QR code to scan
- See pending and completed links on a dashboard
- Generate API keys to look up payments from their own systems

**For the admin**

- See counts of merchants, pending links and paid links
- View, edit and delete merchants, their API keys and their links
- Set the commission rate

## How a payment works

1. The merchant creates a link. The server generates a new wallet and stores the address with the link.
2. The customer opens the link, sees the amount and the QR code, and pays to that address.
3. The server checks the address on Polygon through a QuickNode RPC endpoint and marks the link as done once the funds are there.

## Stack

- **Frontend:** React, Redux, Material UI, ethers.js, Axios
- **Backend:** Node.js, Express, MongoDB with Mongoose, ethereumjs-wallet, qrcode, Nodemailer
- **Network:** Polygon via QuickNode

## Running it

You need Node.js and a MongoDB database. The two halves run separately.

```bash
# API
cd Backend
npm install
npm start

# Web app, in a second terminal
cd Frontend
npm install
npm start
```

Before starting the API, point `Backend/DB/connection.js` at your own MongoDB database and use your own Polygon RPC endpoint.

## What I'd change next

- Move every connection string and RPC key into environment variables (some are still in the code)
- Hash passwords and protect the admin routes with proper sessions or tokens
- Split the single large routes file into smaller modules
- Watch for payments with a background job instead of on request
