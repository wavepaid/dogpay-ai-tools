---
name: dogpay-caas
description: Use when integrating, debugging, or reviewing DogPay CaaS (Card-as-a-Service) APIs (/open-api/v1/cards, /card-holders, /budgets, /account), including virtual and physical card issuance, product capability discovery, issuance preparation, merchant_stock vs platform_delivery fulfillment, card PIN/PAN retrieval, and card webhooks.
---

# DogPay CaaS (Card-as-a-Service) Integration

Use `https://docs.dogpay.com/llms.txt` and the official `.md` guides below to inspect exact request and response schemas. This skill captures the mandatory issuance flows, parameter naming pitfalls, and card lifecycle rules.

## Official Sources

- Product Discovery & Preparation: https://docs.dogpay.com/docs/card-product-and-preparation.md
- Card Issuance Guide: https://docs.dogpay.com/docs/card-issuance.md
- Transaction Authorization: https://docs.dogpay.com/docs/transaction-authorization.md
- Transaction Lifecycle: https://docs.dogpay.com/docs/transaction-lifecycle.md
- Get Card PAN: https://docs.dogpay.com/docs/get-card-pan.md
- Update Card PIN: https://docs.dogpay.com/docs/update-card-pin.md
- Card API Error Codes: https://docs.dogpay.com/docs/card-api-error-code.md
- Pre-check Error Codes: https://docs.dogpay.com/docs/physical-card-and-cardholder-pre-check-error-codes.md
- Card Webhooks: https://docs.dogpay.com/docs/card-events.md · https://docs.dogpay.com/docs/card-transaction-events.md

## Mandatory Issuance Sequence

```text
1. GET  /open-api/v1/cards/bins          → discover products & issuance capabilities
2. POST /open-api/v1/card-holders        → create or reuse local cardholder (save cardHolderId)
3. [If requiresPreparation === true]     → GET /cards/preparation → complete steps until isPrepared=true
4. POST /open-api/v1/cards               → issue virtual or physical card (save cardId)
5. GET  /open-api/v1/cards               → poll authoritative card state; subscribe to card webhooks
```

## Critical Rules & Pitfalls

1. **Product Capability Discovery (`GET /open-api/v1/cards/bins`)**
   - Always inspect `issuance.virtual` or `issuance.physical` for the selected product:
     - `null`: that card form is not supported — pick another product.
     - `requiresPreparation === false`: skip preparation and call `POST /cards` directly.
     - `requiresPreparation === true`: complete `GET /cards/preparation` until `isPrepared === true` before calling `POST /cards`.
   - **Field name pitfall**: the product's `id` is named `cardChannelId` in preparation/physical-quote requests, but `channelId` in `POST /open-api/v1/cards`.

2. **Sub-Account Header (`dgp-entity-id`)**
   - When issuing for a child/sub-account, send the **same** `dgp-entity-id` header consistently across discovery, cardholder creation, preparation, issuance, and queries.
   - Never pass `accountId` in the request body to select an account.

3. **Local Cardholder Is Not Bank Approval**
   - `POST /open-api/v1/card-holders` only creates a local holder record (`cardHolderId`).
   - Always supply valid names, email, phone number, and calling code before running preparation.

4. **Physical Cards: `merchant_stock` vs. `platform_delivery`**
   - Inspect `fulfillmentModes` on `issuance.physical`:
     - **`platform_delivery`**: Request a shipping quote first → `POST /cards` → review/shipment → bind → activation-code webhook → activate.
     - **`merchant_stock`** (pre-purchased physical card stock): No shipping quote needed. Pass `fulfillmentMode: "merchant_stock"` and **omit** `amount`, `shippingAddress`, and `physicalApplicationId` → `POST /cards` creates a placeholder → bind → activate.

5. **Card State & Webhooks**
   - A returned `cardId` from `POST /cards` only means the local record exists; always verify active status via `GET /open-api/v1/cards` (or by `callId` after a timeout).
   - Subscribe to `card.status.update`, `card.transaction.update`, and `card.account.transaction.update` webhooks, verifying `wh-signature` (HMAC-SHA512 over raw body) and deduplicating by `event_id`.
   - Keep `POST /open-api/v1/auth/access_token` cached server-side (rate limit: 20 requests / 60s per IP).
