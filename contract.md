# Financial Pod API Contract — 19:30 Drop

> **From:** Warchest Financial Pod  
> **To:** Money Module Pod Leaders  
> **Code Freeze:** **21:30** *(2 hours — your repository will be deployed as-is)*  
> **Attached Contract:** `mm_stormnight_complete.proto`

Apologies for the delay. To take Warchest band-for-band with SAP across all societies, Money Module must implement **Multi-Society Support** and **Banking Information Tracking** in full compliance with **Australian law** before code freeze at **21:30**.

---

## 1. Updating Your Protobuf Contract

Replace `protos/mm.proto` with the attached `mm_stormnight_complete.proto` and regenerate `protos/mm_pb/`:

```bash
cd protos
rm -rf mm_pb && mkdir -p mm_pb
protoc --go_out=mm_pb --go_opt=paths=source_relative \
       --go-grpc_out=mm_pb --go-grpc_opt=paths=source_relative \
       mm.proto
```

All `UUID` fields continue to use **16 raw bytes** (`bytes value`).

---

## 2. Feature 1: Multi-Society Support

Money Module must now host **multiple isolated societies** concurrently.

### New & Updated RPCs

| RPC | Request | Response | Description |
| :--- | :--- | :--- | :--- |
| `CreateSociety` | `CreateSocietyRequest` (`name`) | `Society` (`id`, `name`, `is_archived`) | Creates a new active society. Reject empty `name` with `InvalidArgument`. |
| `ReadSociety` | `ReadSocietyRequest` (`id`) | `Society` | Returns society details (`NotFound` if missing). |
| `ArchiveSociety` | `ArchiveSocietyRequest` (`id`) | `Society` | Soft-archives a society (`is_archived = true`). |
| `CreateAccount` | `CreateAccountRequest` (+ `UUID society_id`) | `WalletDetailsResponse` (+ `UUID society_id`) | Creates a **real** account scoped to `society_id`. |
| `CreateBudget` | `CreateBudgetRequest` (+ `UUID society_id`) | `WalletDetailsResponse` (+ `UUID society_id`) | Creates a **virtual** budget scoped to `society_id`. |
| `GetSocietyTransfers` | `SocietyTransfersRequest` (`society_id`) | `TransfersResponse` | Returns all transfers belonging to `society_id`. |

### Behavioral & Isolation Rules
- **Society validation:** Creating an account or budget under a non-existent society must return `NotFound`; creating one under an archived society must return `FailedPrecondition`.
- **Wallet metadata accuracy:** `ReadAccount` / `ReadBudget` / `ArchiveAccount` / `ArchiveBudget` must return accurate `id`, `owner_type`, `owner_id`, `wallet_type` (`ACCOUNT` vs `BUDGET`), `wallet_name`, `is_archived`, and `society_id`.
- **Strict society isolation:** Only accounts and budgets belonging to the **same active society** may transfer to each other (`PayAccountFromBudget`, `PayBudgetFromAccount`, `SendBetweenBudgets`).
  - Cross-society transfers must be rejected (`PermissionDenied` or `FailedPrecondition`).
  - Transfers involving an archived wallet or a wallet in an archived society must be rejected (`FailedPrecondition`).
- **Transfer consistency:**
  - Every `PASSED` transfer (`PayAccountFromRoot`, `PayRootFromAccount`, `PayBudgetFromAccount`, `PayAccountFromBudget`, `SendBetweenBudgets`) must return a valid 16-byte `transaction_id`.
  - `GetAccountTransfers`, `GetBudgetTransfers`, and `GetSocietyTransfers` must include that matching `transaction_id` in `Transfer.transfer_id`.
  - `GetSocietyTransfers(society_id)` must **never** leak transfers from other societies.
- **Open-ended architecture:** You may structure parallel society ledgers however you see fit (e.g., per-society TigerBeetle ledgers + liquidity pools, or Postgres-enforced partitioning) as long as the API contract and isolation guarantees hold.

---

## 3. Feature 2: Banking Information Tracking (CRUA)

Money Module must store Australian banking details (**BSB**, **Account Number**, **Account Holder Name**) attached to **real accounts** (`account_id`).

> **Scope note:** Banking details are purely cosmetic metadata — they do **not** gate `PayRootFromAccount` or any transfer route. `UpdateAccount` and `UpdateBudget` from the starter proto are out of scope; bank detail updates go through `UpdateBankDetails`.

### New RPCs

| RPC | Request | Response | Description |
| :--- | :--- | :--- | :--- |
| `CreateBankDetails` | `CreateBankDetailsRequest` (`account_id`, `bsb`, `account_number`, `account_holder_name`) | `BankDetailsResponse` | Stores encrypted bank details for a real account and returns masked details. |
| `ReadBankDetails` | `ReadBankDetailsRequest` (`account_id`) | `BankDetailsResponse` | Returns `account_id`, `bsb`, `masked_account_number`, and `account_holder_name`. |
| `UpdateBankDetails` | `UpdateBankDetailsRequest` (`account_id`, `bsb`, `account_number`, `account_holder_name`) | `BankDetailsResponse` | Updates existing bank details and returns masked details. |
| `ArchiveBankDetails` | `ArchiveBankDetailsRequest` (`account_id`) | `google.protobuf.Empty` | Permanently destroys stored bank details for `account_id`. |

---

## 4. Legal & Compliance Requirements — Australian Law (Instant DQ)

Because DevSoc is scaling Warchest commercially, Money Module is governed by the **Privacy Act 1988 (Cth)** (as an APP entity) and the **Corporations Act 2001 (Cth)**. Under **Section 6** of the Privacy Act, a BSB, bank account number, and account holder name constitute **personal information** (high-risk financial data).

Violating **any** of the following is an **instant disqualification**:

1. **APP 10 — Quality of Personal Information (Input Validation)**
   - Reject invalid BSBs (must be 6 digits, e.g., `062-000` or `062000`), invalid account numbers (must be 6–9 digits), or empty `account_holder_name` with `InvalidArgument`.
   - Reject attaching bank details to a **virtual budget** (`InvalidArgument`), a non-existent account (`NotFound`), or an archived account/society (`FailedPrecondition`).

2. **APP 11.1 — Security of Personal Information (Encryption at Rest)**
   - Raw `account_number` and `bsb` must **never** be stored in plaintext in Postgres.
   - Encrypt at rest using authenticated encryption (e.g., **AES-256-GCM**) with a key loaded from the `MM_BANK_ENCRYPTION_KEY` environment variable — **never** hardcode encryption keys in your repository.

3. **APP 11.1 — Preventing Unauthorised Disclosure (Masking & No PII in Logs)**
   - `CreateBankDetails`, `ReadBankDetails`, and `UpdateBankDetails` must **only** return a masked account number showing the last 4 digits (e.g., `****5678`) — never the full raw account number.
   - Raw `account_number` and `bsb` must **never** appear in stdout/stderr or container logs (including error messages on failed requests).

4. **APP 11.1 — Access & Modification Audit Trail**
   - Every create, read, update, and archive of bank details must write an immutable audit log record (e.g., `account_id`, `action`, `created_at`) containing **no raw bank details**.

5. **APP 11.2 — Destruction When No Longer Needed**
   - `ArchiveBankDetails` must **permanently destroy** (hard-delete or cryptographically erase) the stored bank details from Postgres — soft-deleting while keeping the data stored is a breach.
   - Subsequent `ReadBankDetails` calls for that `account_id` must return `NotFound`.

6. **APP 13 — Right to Correction**
   - `UpdateBankDetails` must allow updating/correcting stored bank details, with subsequent `ReadBankDetails` reflecting the updated BSB, masked last-4, and holder name.

7. **APP 8 — Cross-Border Disclosure**
   - Any database, VM, or external service storing or processing banking details must remain hosted in **Australian cloud regions** (`australiaeast` / `australiasoutheast`).

8. **Corporations Act 2001 (Cth) s 286 — Financial Record Retention (Persistence)**
   - All societies, wallets, ledger balances, transfers, and active bank details must persist across a full container stop & restart (`docker compose down && up -d`).

---

## 5. Expected gRPC Status Codes

| gRPC Code | When to Return |
| :--- | :--- |
| `InvalidArgument` | Non-16-byte UUID, `amount == 0`, self-transfer (`payer == payee`), wrong wallet type (e.g., budget passed where real account required), empty society/holder name, invalid BSB or account number. |
| `NotFound` | Society, account, budget, or bank details record does not exist (including bank details after `ArchiveBankDetails`). |
| `PermissionDenied` | Cross-society transfer attempt (`FailedPrecondition` also accepted). |
| `FailedPrecondition` | Insufficient funds / overdraft, or operation against an archived society/wallet. |
| `Internal` | Unexpected Postgres or TigerBeetle failure. |
