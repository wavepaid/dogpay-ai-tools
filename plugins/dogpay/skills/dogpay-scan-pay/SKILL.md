---
name: dogpay-scan-pay
description: Use when integrating, debugging, or reviewing DogPay Scan Pay Open API (/open-api/v1/scan-pay) for local merchant QR payments (VietQR, DuitNow, PromptPay, etc.), standalone payer KYC & ID/selfie image uploads, dynamic/static QR quoting, payment submission, timeout recovery, or scan_pay.order.update webhooks.
---

# DogPay Scan Pay Open API

Use the DogPay Docs MCP server (`https://docs.dogpay.com/mcp`) or `https://docs.dogpay.com/llms.txt` to inspect exact request and response schemas. This skill covers the mandatory integration sequence, state machines, and common pitfalls.

## Official Sources

- Overview & Workflow: https://docs.dogpay.com/docs/scan-pay-open-api-integration-guide.md
- Payer KYC & Image Upload: https://docs.dogpay.com/docs/scan-pay-payer-kyc-and-image-upload.md
- QR Payment Flow: https://docs.dogpay.com/docs/scan-pay-qr-payment-flow.md
- Reconciliation & Error Codes: https://docs.dogpay.com/docs/scan-pay-reconciliation-and-error-codes.md
- Webhook Events (`scan_pay.order.update`): https://docs.dogpay.com/docs/scan-pay.md

## Non-Negotiable Architecture Rules

1. **Primary API Account Only — Never Send `dgp-entity-id`**
   - All `/open-api/v1/scan-pay/*` endpoints authenticate with `Authorization: Bearer <access_token>` from a CaaS credential with `scan_pay` enabled.
   - All payments debit the **primary API account's crypto wallet (`cw`)**, and all orders belong to the primary API account.
   - **Never send the `dgp-entity-id` header** on any Scan Pay endpoint — it is rejected with HTTP `400` / code `100001`.
   - Do **not** create platform personal Entities (`sub_account` is not required).

2. **Token Caching (Avoid 30-Minute IP Block)**
   - `POST /open-api/v1/auth/access_token` is rate-limited (**20 requests / 60s per client IP**; exceeding it can block the IP for **1,800 seconds**).
   - Always cache the Bearer token server-side and refresh proactively before expiry.

3. **Monetary Values & `callId`**
   - All business fields use `camelCase`; all monetary amounts (`merchantAmount`, `fee`, `payAmount`, `rate`, `available`) are **plain decimal strings** — never use floating-point math.
   - Every write call (`POST /decodes`, `POST /decodes/{decodeId}/requirements`, `POST /quotes`, `POST /payments`) requires a caller-generated `callId` (`6–50` chars, `[A-Za-z0-9_-]`).

## Mandatory Integration Sequence

```text
1. GET  /capabilities                             → verify available=true & qrModes
2. PUT  /payers/{externalPayerId}/profile         → pre-register text KYC (once per user)
3. POST /payers/{externalPayerId}/kyc-images      → upload ID_FRONT / ID_BACK / SELFIE (Viet_QR)
4. POST /decodes                                  → pass qrPayload + externalPayerId
5. POST /decodes/{decodeId}/requirements          → only if requirements.status === "action_required"
6. GET  /funding-sources                          → list eligible CW balances (optional if only 1 exists)
7. POST /quotes                                   → bind debit balance, fee, payAmount, rate, expireAt
8. [User Confirmation UI]                         → display final payAmount & countdown to expireAt
9. POST /payments                                 → persist callId BEFORE calling; HTTP 201 = processing
10. Webhook scan_pay.order.update / GET /transactions/{id}
```

## Critical Pitfalls to Prevent

### Payer KYC & Viet_QR Images (Effective 2027-01-01)
- Assign each end user a stable partner-scoped `externalPayerId` (`1–128` chars, `[A-Za-z0-9_.:@-]`).
- For Vietnam (`VIETQR`) payments, upload:
  - `ID_FRONT` (required)
  - `ID_BACK` (**required for Vietnam `NATIONAL_ID`**, not applicable to passports)
  - `SELFIE` (required)
- `fileData` must be **pure Base64** (no `data:image/...;base64,` prefix, no whitespace/newlines), `contentType` must be `jpeg` or `png`, and decoded binary size must be **≤ 5 MB**.
- Never log `fileData` or raw KYC PII.

### Dynamic vs. Static QR Quoting
- **Dynamic QR**: Omit `merchantAmount` and `merchantCurrency` in `POST /quotes` so the server uses its decoded snapshot.
- **Static QR**: Offer amount entry **only** when `GET /capabilities` includes `"static"` in `qrModes` AND `staticQuoteMode === "channel_prepare"`.
- **One preparation per `decodeId`**: A static `decodeId` can create at most one channel preparation order.
  - If `POST /quotes` times out or returns `970012`, **retry with the exact same `callId` and request body**.
  - Never open a new `decodeId` while a previous static preparation outcome is unknown.

### Payment Submission & Timeout Recovery
- **Persist `callId` and the request body BEFORE sending `POST /payments`.**
- **HTTP `201` means accepted (`status = "processing"`), NOT paid.** Show success only when `status === "completed"`.
- On network timeout or `5xx`:
  1. **Never** generate a new `callId` immediately.
  2. Query `GET /open-api/v1/scan-pay/transactions?callId=<original_callId>`.
  3. Replaying the exact same `callId` + `quoteId` is idempotent and returns the original order.

### Failure Compensation & `manual_review`
- `status = "manual_review"`: Outcome is uncertain. **Do not** refund your user or auto-retry payment.
- `status = "failed"` + `fundsStatus = "compensation_pending"`: Automatic refund to your CW balance is in progress. Wait.
- `status = "failed"` + `fundsStatus = "compensated"` (`refundStatus = "completed"`, `type = "scan_pay_refund"`, `preTransactionId` = original payment UUID): Funds are back in your CW balance.

### Webhook Verification (`scan_pay.order.update`)
- Always verify `wh-signature` (HMAC-SHA512 lowercase hex, keyed by your primary API key `appid`) against the **raw HTTP request body** — never re-serialized JSON.
- Deduplicate by `event_id` and return HTTP `200` or `201` only after persisting.
- On out-of-order events, query `GET /open-api/v1/scan-pay/transactions/{id}` as the source of truth.
