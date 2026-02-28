# MachineWallet — OpenClaw Skill

Give your AI agent a real wallet. Send money, collect payments, and manage funds on Philippine Instapay rails — all through natural language.

## Setup

1. **Get an API key** at [machinewallet.ai/apply](https://machinewallet.ai/apply)
2. Set your key in the agent's environment or TOOLS.md:
   ```
   MACHINEWALLET_API_KEY=mk_your_key_here
   ```
3. Your agent can now send payments, check balances, and generate QR codes.

## API Base

```
https://api.machinewallet.ai
```

All requests require the `X-API-Key` header.

## Commands

### Check Balance

```bash
curl -s https://api.machinewallet.ai/wallets \
  -H "X-API-Key: $MACHINEWALLET_API_KEY"
```

Returns all wallets with balances in centavos. Divide by 100 for PHP.

### Send Money (Disbursement)

```bash
curl -s -X POST https://api.machinewallet.ai/api/v1/payments/send \
  -H "X-API-Key: $MACHINEWALLET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "account_no": "09171234567",
    "account_name": "Juan Dela Cruz",
    "bank_name": "G-Xchange / GCash",
    "amount_php": 100.00,
    "reference": "Payment for services"
  }'
```

**Important:**
- `bank_name` must be the full official name (e.g., "G-Xchange / GCash", not "GCash")
- `amount_php` is in PHP, not centavos
- Transaction is subject to wallet's single_limit and daily_limit
- If amount exceeds approval threshold, returns 202 with `pending_approval` status

### List Transactions

```bash
curl -s "https://api.machinewallet.ai/wallets/{wallet_id}/transactions?limit=20" \
  -H "X-API-Key: $MACHINEWALLET_API_KEY"
```

Query params: `limit`, `offset`, `type` (send/receive/fund/transfer), `status` (completed/pending/failed)

### Generate Dynamic QR (Collect Payment)

```bash
curl -s -X POST https://api.machinewallet.ai/api/v1/payments/qr/dynamic \
  -H "X-API-Key: $MACHINEWALLET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wallet_id": "your_wallet_id",
    "amount_php": 299.00,
    "description": "Invoice #1234"
  }'
```

Returns `qr_string` for rendering and `order_no` for tracking.

### Generate Static QR (Reusable)

```bash
curl -s -X POST https://api.machinewallet.ai/api/v1/payments/qr/static \
  -H "X-API-Key: $MACHINEWALLET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wallet_id": "your_wallet_id",
    "device_info": "TERM0001",
    "label": "Store Counter"
  }'
```

### Get QR Code Image

```bash
curl -s https://api.machinewallet.ai/api/v1/payments/qr/{qr_id} \
  -H "X-API-Key: $MACHINEWALLET_API_KEY"
```

Returns `qr_image_base64` (PNG) for display.

### Check StarPay Balance (Admin)

```bash
curl -s https://api.machinewallet.ai/api/v1/payments/balance \
  -H "X-API-Key: $MACHINEWALLET_API_KEY"
```

### Wallet Contacts

```bash
# List contacts
curl -s https://api.machinewallet.ai/wallets/{wallet_id}/contacts \
  -H "X-API-Key: $MACHINEWALLET_API_KEY"

# Add contact
curl -s -X POST https://api.machinewallet.ai/wallets/{wallet_id}/contacts \
  -H "X-API-Key: $MACHINEWALLET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Rose Sumang",
    "bank": "G-Xchange / GCash",
    "account_no": "09171234567",
    "account_name": "Rose",
    "account_last": "Sumang"
  }'
```

### Send to Contact

```bash
curl -s -X POST https://api.machinewallet.ai/wallets/{wallet_id}/send \
  -H "X-API-Key: $MACHINEWALLET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contact": "Rose Sumang",
    "amount": 50000,
    "attach": "Weekly allowance"
  }'
```

Note: `amount` here is in **centavos** (50000 = ₱500.00).

## Amounts

- **Wallet API** (`/wallets/*/send`, `/wallets/*/fund`): amounts in **centavos** (₱1 = 100)
- **Payment API** (`/api/v1/payments/send`): amounts in **PHP** (`amount_php`)
- **QR API** (`/api/v1/payments/qr/dynamic`): amounts in **PHP** (`amount_php`)

## Error Handling

| Code | Meaning |
|------|---------|
| 401 | Invalid API key |
| 403 | Access denied (wrong merchant) |
| 404 | Wallet/contact not found |
| 422 | Insufficient funds or limit exceeded |
| 423 | Wallet frozen |
| 429 | Rate limit (100 req/min) |

## Supported Banks (Common)

Use the **full name** exactly:
- `G-Xchange / GCash`
- `Maya Philippines, Inc.`
- `BDO Unibank, Inc.`
- `Bank of the Philippine Islands`
- `Metropolitan Bank & Trust Co.`
- `Land Bank of the Philippines`
- `Philippine National Bank`
- `Union Bank of the Philippines`

100+ banks supported via Instapay.

## Agent Behavior Guidelines

When your agent uses MachineWallet:

1. **Always confirm before sending** — Show the user: recipient, amount, bank before executing
2. **Check balance first** — Don't attempt sends that will fail
3. **Log everything** — Record transaction IDs for reconciliation
4. **Handle 202 gracefully** — If approval is required, tell the user to check the dashboard
5. **Use contacts** — Add frequent recipients as contacts to avoid typos

## Example: Agent Paying a Supplier

```
User: Pay Rose ₱500 for the leather delivery

Agent thinking:
1. Check balance → ₱5,000 available ✓
2. Find contact "Rose" → Rose Sumang, GCash 0917... ✓  
3. Amount ₱500 < single limit ₱5,000 ✓
4. Confirm with user → "Send ₱500 to Rose Sumang (GCash)?"
5. User confirms → Execute send
6. Return: "Sent ₱500 to Rose. Reference: tx_8f3a... Status: processing"
```

## Links

- **Dashboard**: [app.machinewallet.ai](https://app.machinewallet.ai)
- **API Docs**: [machinewallet.ai/docs](https://machinewallet.ai/docs)
- **Apply**: [machinewallet.ai/apply](https://machinewallet.ai/apply)
- **Support**: support@machinewallet.ai
