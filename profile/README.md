# BuxAPI

**A crypto payment gateway and API.** Accept Bitcoin, Litecoin, and USDC, USDT
and DAI on Base, Ethereum, Polygon, BNB Chain and Solana, with invoices and a
hosted checkout, deposit addresses of your own, and on-chain sends from the
same wallet.

A wallet is a keypair made with one API call, so there is nothing to sign up
for. The fee is 0.5% per payment.

[Website](https://buxapi.com) | [Documentation](https://buxapi.com/docs) | [Create a wallet](https://buxapi.com/create) | [Contact](https://buxapi.com/contact)

## Two calls to a first payment

Make a wallet. The answer holds its private key, its webhook secret and its
recovery phrase, shown once:

```bash
curl -X POST https://buxapi.com/v1/wallets
```

Create an invoice for 25.00 USD and send your customer to the `checkout_url`
in the answer:

```bash
curl -X POST https://buxapi.com/v1/invoices \
  -H "authorization: Bearer $BUX_SEC" \
  -H 'content-type: application/json' \
  -d '{"amount": 2500, "currency": "usd", "order_id": "order_10412"}'
```

The rest is in the [documentation](https://buxapi.com/docs): webhooks, deposit
addresses, sends and transfers.

## Repositories

| Repository | What it is |
|---|---|
| [buxapi-mcp](https://github.com/buxapi-org/buxapi-mcp) | MCP server. Gives an AI coding assistant real tools against your wallet. On npm as `@buxapi/mcp`. |
| [buxapi-woocommerce](https://github.com/buxapi-org/buxapi-woocommerce) | Crypto payment gateway for WooCommerce |
| [buxapi-prestashop](https://github.com/buxapi-org/buxapi-prestashop) | Crypto payment module for PrestaShop 1.7 and 8 |
| [buxapi-opencart](https://github.com/buxapi-org/buxapi-opencart) | Crypto payment extension for OpenCart 4 |
