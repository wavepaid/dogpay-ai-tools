---
name: dogpay-baas
description: Use when integrating, debugging, or reviewing DogPay BaaS, Sub-Accounts (Individual & Business Entity KYC/KYB, rejection resubmission, document renewal), Virtual Accounts (VA), Payout V2 (/open-api/v2/payout/create), Foreign Exchange (FX), CryptoWallet deposits/withdrawals, or internal/cross-entity transfers.
---

# DogPay BaaS, Onboarding, Payout V2, FX & CryptoWallet

Use `https://docs.dogpay.com/llms.txt` and the official `.md` guides below to inspect exact request and response schemas. This skill covers the mandatory workflows and pitfalls across Sub-Accounts, VA, Payout V2, FX, and CryptoWallet.

## Official Sources

- Business Entity Onboarding & KYC: https://docs.dogpay.com/docs/business-entity-onboarding-and-kyc-guide.md
- Business KYC Rejection & Resubmission: https://docs.dogpay.com/docs/business-kyc-rejection-and-resubmission-guide.md
- Individual Entity Onboarding & KYC: https://docs.dogpay.com/docs/individual-entity-onboarding-and-kyc-guide.md
- Entity Document Renewal: https://docs.dogpay.com/docs/entity-document-renewal-guide.md
- Individual VA Onboarding: https://docs.dogpay.com/docs/individual-account-va-onboarding.md
- Business VA Application: https://docs.dogpay.com/docs/business-virtual-account-va-application-guide.md
- VA Rejection & Resubmission: https://docs.dogpay.com/docs/va-application-rejection-and-resubmission-guide.md
- Payout V2 Integration: https://docs.dogpay.com/docs/payout-v2-integration-guide.md
- Payout Validation Rules: https://docs.dogpay.com/docs/payout-validation-rules.md
- Foreign Exchange (FX): https://docs.dogpay.com/docs/foreign-exchange-integration-guide.md
- CryptoWallet Query & Withdrawal: https://docs.dogpay.com/docs/wallet-query-withdrawal.md
- Webhooks: https://docs.dogpay.com/docs/entity-status-update-events.md · https://docs.dogpay.com/docs/va-account-created-events.md · https://docs.dogpay.com/docs/va-transaction-events.md · https://docs.dogpay.com/docs/cryptowallet-transaction-events.md

## Critical Rules & Pitfalls

### 1. Sub-Accounts & KYC / KYB Onboarding
- Always use the **`dgp-entity-id`** header to scope operations to a sub-account entity; never pass `accountId` in request bodies to override identity.
- **Business KYC V2 flow**: Create business entity → upload files → submit business KYC V2 → query personnel list → complete biometric authentication URLs for required Directors/UBOs.
- **Rejection remediation (`status = "request"`)**: Fetch rejection records first, resubmit only the rejected business/person items, and call mark-done for non-`FACE_BIOMETRIC` records (`FACE_BIOMETRIC` rejections are resolved via a new biometric authentication URL with `rejectionRecordId`).
- Listen to entity status webhooks as the authoritative trigger before applying for a VA.

### 2. Virtual Accounts (VA)
- Apply for a VA only after the entity's KYC/KYB status is approved.
- A single VA can support multiple clearing networks (e.g., SWIFT, ACH, Fedwire, SEPA, FPS). Parse the VA routing details per network before displaying deposit instructions to end users.
- Listen to `va.transaction.update` (`status = "completed"`) as the authoritative settlement trigger; do not settle on `va.transaction.create` (`pending`).

### 3. Payout V2 (`/open-api/v2/payout/create`)
- **Supported debit balance types**: Only `va_group` (fiat) and `cw` (crypto wallet) are supported — **`ca` is not supported**.
- Register the payee first under `/open-api/v1/payout/*`, then submit the payout order via `POST /open-api/v2/payout/create` with a unique `callId` for idempotency.
- Individual accounts may require source-of-funds and channel-specific party fields; check validation rules before submission.

### 4. Foreign Exchange (FX)
- FX swaps assets between two `balanceId`s (e.g., Crypto Wallet `cw` ↔ Virtual Account `va_group`).
- Flow: `Get Balance List` → `POST /fx/quote` (save `quoteId` and check validity window) → execute order before expiry.
- **No FX Webhooks**: FX currently does **not** send asynchronous webhooks — implement active polling on the FX order status endpoint until a terminal state is reached.

### 5. CryptoWallet & Transfers
- **Wallet ID vs. Balance ID**: Use `wallet.id` to request deposit addresses (`GET /open-api/v1/crypto-wallet/wallets/address`) and withdrawals; use `wallet.balance.id` as `balanceId` for FX, Payout V2, and Scan Pay.
- Internal transfers (`POST /open-api/v1/crypto-wallet/transactions/transfer`) only operate within the same entity (`cw_2_budget`, `budget_2_cw`, `ca_2_cw`, `cw_2_ca`). For same-currency transfers across entities (`cw_2_cw`, `va_2_va`, `ca_2_ca`), use the cross-entity transfer endpoint.
- Listen to `cw.transaction.update` for deposit/withdrawal finality and always verify `wh-signature` (HMAC-SHA512 over raw body) + deduplicate by `event_id`.
