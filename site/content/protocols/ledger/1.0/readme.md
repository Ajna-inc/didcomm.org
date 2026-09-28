---
title: Ledger
publisher: vinaysingh8866
license: MIT
piuri: https://didcomm.org/ledger/1.0
status: Proposed
summary: A DIDComm v2 protocol for shared, tamper-evident ledgers between agents — peer-to-peer shared expense tracking with settlement via Payments 1.0, and full double-entry bookkeeping (chart of accounts, balanced vouchers, taxes, inventory, period close) — built on hash-chained, signed entries with deterministic ordering, configurable finality, and computed balances.
tags: [ledger, expenses, settlement, splitwise, p2p, payments, accounting, double-entry, bookkeeping, audit-trail]
authors:
  - name: Vinay Singh
    email: vinay@ajna.inc

---

## Summary

The Ledger Protocol enables DIDComm agents to maintain shared, tamper-evident ledgers without a central server. Every change is a signed entry in a hash chain that all participants converge on deterministically. Balances and reports are always computed from confirmed entries, never stored.

The protocol has two **profiles** over one chain mechanism:

- **`expense`**: shared expense tracking between people. Participants record expenses, split costs, track net balances and settle debts through the Payments 1.0 protocol. This is the profile's original behaviour, and it remains the default.
- **`books`**: double-entry bookkeeping for an organisation or individual. It has a chart of accounts, balanced vouchers (payments, receipts, journals, sales, purchases, credit and debit notes, stock movements), tax computation, bill-wise receivables and payables, inventory, cost centres, gapless voucher numbering, period locks, amendments with a complete edit history, and financial statements (trial balance, profit and loss, balance sheet) defined normatively so that every participant computes identical figures.

Key capabilities:

- Bilateral or group ledgers with agreed rules.
- Hash-chained entries with separate content and position commitments.
- Configurable finality: countersignature by every participant, or by a single designated **keeper**, or single-writer.
- Maker-checker **approvals**, independent of finality.
- Deterministic canonical ordering of concurrent entries, with no coordinator.
- Expense splits (equal, exact, percentage, shares) with a normative rounding rule.
- Double-entry vouchers that balance by construction, with bill allocations, cost-centre allocations, tax components and inventory lines.
- Settlement via Payments 1.0, including group settlement plans and partial settlement.
- Offline-tolerant, paged sync and signed checkpoints for fast joining of large ledgers.
- Mutual balance confirmation between two independent ledgers.

---

## Motivation

Agents need a way to keep a shared financial record without an intermediary. There are two recurring shapes.

- **Shared costs between people** (rent, trips, subscriptions). Balances change constantly and settlement happens periodically. Both sides must agree on every entry.
- **The books of an organisation.** Several people (owners, accountants, approvers, auditors) maintain one set of accounts. The record must be complete and append-only, with a verifiable edit history, and it must produce the same financial statements for every authorised viewer. Many jurisdictions require accounting records to keep an audit trail of every change that cannot be disabled; a signed hash chain provides that by construction.

Both shapes need the same core: a signed, append-only, convergent log whose balances are derived rather than stored. This protocol defines that core once. It then defines the two profiles that give entries their meaning.

---

## Goals

- Maintain a shared, tamper-evident, append-only record between agents.
- Converge every participant on the same chain, statuses and balances without a central server.
- Support flexible cost-splitting and settlement for shared expenses.
- Support complete double-entry bookkeeping, including taxes, inventory, receivables and payables, and period close.
- Define computed balances and financial statements normatively so that independent implementations agree to the atomic unit.
- Tolerate offline operation and very large ledgers (paged sync, checkpoints).
- Provide non-repudiation for every change and a complete edit history.

## Non-Goals

- On-rail fund movement (delegated to Payments 1.0).
- Filing tax returns with, or submitting documents to, any authority. The protocol computes and records tax. Producing filing formats is an application concern.
- Foreign-exchange rate discovery. Where multiple currencies are used, rates are recorded, never looked up.
- Payroll computation and statutory payroll rules.
- Presentation formats (report layouts, print templates).

---

## Version Change Log

### 1.0 (Proposed)
- Initial shared-expense protocol: hash chain, dual signatures, splits, balances, settlement, sync, close.
- Added during the Proposed period:
  - **Profiles** (`expense`, `books`).
  - **Finality modes** (`all-participants`, `keeper`, `solo`).
  - **Approvals** (`approve`) and **member roles** for the books profile.
  - The complete **books** profile: accounts, vouchers, taxes, inventory, cost centres, numbering, periods, computed statements, checkpoints.
  - `settle-cancel`, partial settlement, multi-line settlement tracking and a settlement TTL.
  - Paged sync and checkpoint-based joining.
  - Balance confirmation between ledgers (`confirm-balance-request` / `confirm-balance-response`).
  - A published **`state`** of the finalised books, for readers who are not participants.
  - **Keeper rotation by a majority** of owners and admins, with a voting window and a recovery rule that keeps the ledger moving when the keeper is gone.
- Clarifications to existing rules:
  - An ack is valid only for the position it signs, and is discarded if that position changes.
  - An adjustment voids its target when the adjustment is **confirmed**, not when it is received.
  - Disputed entries do not block confirmation of later entries.
  - Settle verification uses entries up to `as_of_seq`, and the settlement plan must net to the snapshot.
  - Timestamp skew bounds.
  - A `declined` ledger state.

Ledgers created without a `profile` field are `expense` ledgers. Their entries hash and verify exactly as before.

---

## Roles

**Expense profile**
- `participant`: any member of the ledger. All participants are equal peers. Any participant can add entries, propose settlements or request sync.

  Transient behavioural roles:
  - **creator**: the agent that proposes the ledger.
  - **payer**: the participant who paid an expense (per entry).
  - **debtor**: a participant who owes money (derived from balance).
  - **creditor**: a participant who is owed money (derived from balance).

**Books profile.** Every participant holds one or more roles. Permissions are listed in [Authorization](#authorization).
- `owner`: full control; the default keeper.
- `admin`: configuration, membership, periods, keeper rotation.
- `poster`: creates, amends and cancels vouchers and master records.
- `approver`: provides approval signatures where the approval policy requires them.
- `reviewer`: flags vouchers for review (for example, an auditor).
- `viewer`: read-only.
- **keeper**: the participant named in `finality.keeper`, who finalises entry positions in `keeper` mode (see [Finality](#finality)). The keeper is a function, not a permission set. The keeper MUST also hold `owner` or `admin`.

---

## Profiles

| Profile | Purpose | Entry `type`s | Default finality |
|---|---|---|---|
| `expense` | Shared expenses between people | `expense`, `settlement`, `adjustment` | `all-participants` |
| `books` | Double-entry bookkeeping | the catalogue in [Books entry types](#books-entry-types) | `keeper` |

The profile is fixed at creation and cannot change. An entry whose `type` is not defined for the ledger's profile MUST be rejected with `problem-report(entry-type-invalid)`.

---

## Composition

| Protocol | How Ledger Uses It |
|----------|-------------------|
| Payments 1.0 | Settlement of net balances (expense profile), and recording payments made or received (books profile). Ledger `settle` triggers a Payments `handshake-request` with `pthid` linking back to the ledger thread. Payments `confirm(settled)` is referenced in `settle-confirm`. |
| Signing 1.0 | Optional. Entry signatures, countersignatures and approvals for non-repudiation; complex approval flows. |
| Vaults 1.0 | Optional. Store encrypted checkpoints, archives or attachments (receipts, invoices). `ContentRef` can point to them from `attachments`. |
| Workflow 1.0 | Optional. Model complex settlement or approval flows as workflow templates. |
| Discover Features 2.0 | Advertise profiles, finality modes, split types, tax regimes and optional features. |
| BasicMessage 2.0 | Optional. Discussion about specific entries via `pthid`. |
| Report Problem 2.0 | All error signalling. |

---

## Discoverability

Agents SHOULD advertise via Discover-Features 2.0:

- Protocol: `https://didcomm.org/ledger/1.0`
- Capabilities:
  - Profiles: `profile:expense`, `profile:books`.
  - Finality modes: `finality:all-participants`, `finality:keeper`, `finality:solo`.
  - Split types: `split:equal`, `split:exact`, `split:percentage`, `split:shares`.
  - Settlement: `settle:payments-1.0`, `settle:partial`.
  - Books features: `books:inventory`, `books:multi-currency`, `books:cost-centres`, `books:bill-wise`.
  - Tax regimes: `tax:generic`, `tax:in-gst` (and further regimes as they are specified).
  - Sync: `sync:paged`, `sync:checkpoint`.
  - Balance confirmation: `confirm-balance`.
  - Limits: `max-participants:<n>`, `max-page:<n>`.

An agent MUST NOT accept a `create` for a profile, finality mode or tax regime it does not support. It responds with `problem-report(profile-unsupported)`, `problem-report(finality-unsupported)` or `problem-report(tax-regime-unsupported)`.

---

## Data Conventions

### Amounts
- `quantity`: atomic units as a base-10 unsigned integer string, and canonical for all computation. Fiat uses the smallest denomination (for example `"1250"` = USD 12.50, or `"1250"` = INR 12.50 in paise).
- `display`: UI-only object `{ "currency": "<code>", "value": "<decimal string>" }`. It MUST NOT be used in computation.
- `decimals`: the number of decimal places of the ledger currency (`2` for USD or INR, `6` for USDC).

Agents MUST use `quantity` for all computation. Implementations MUST use integer arithmetic with overflow checking (at least 128-bit). Floating-point arithmetic MUST NOT be used for any quantity, rate or balance.

### Signed quantities
Balances, snapshots and checkpoint values use signed base-10 integer strings (`"1250"`, `"-1250"`). Entry amounts and voucher line quantities are always unsigned. Direction is carried separately, by `side` or by the entry's semantics.

### Rates
- Percentages and tax rates are expressed in **basis points** as integers: `rate_bp: 1800` = 18.00%.
- Where finer precision is needed, a rate MAY be given as a rational `{ "num": "<int>", "den": "<int>" }`.
- Exchange rates are always rationals.

### Stock quantities
Stock quantities are base-10 signed or unsigned integer strings scaled by the unit's `scale` (0–6 decimal places). With `scale: 3`, `"12500"` means 12.500 units.

### Rounding
Whenever a quantity is computed by multiplying and dividing, the result MUST be rounded to an integer by the ledger's configured rounding mode (`rules.rounding.mode`).

| Mode | Rule |
|---|---|
| `half-up` (default) | Round half away from zero |
| `half-even` | Banker's rounding |
| `floor` | Toward negative infinity |

Expense-profile splits always use the Deterministic Rounding rule and are not affected by this setting.

### Dates and time
- `timestamp`: entry creation time, milliseconds since the Unix epoch (UTC).
- Accounting dates (`date`, `effective_date`, `through`, `due`) are **calendar dates** `YYYY-MM-DD` in the ledger's `timezone` (an IANA name, for example `Asia/Kolkata`). They are never derived by converting a UTC instant without applying that timezone.
- Instants (`created_at`, `occurred_at`) are ISO 8601 with offset.

### Identifiers
Identifiers are opaque strings, unique within their ledger and scoped by kind (`ldg_…`, `ent_…`, `acc_…`, `grp_…`, `vch_…`). Predefined records use reserved identifiers with a `sys:` prefix. Participants MUST NOT create identifiers with that prefix.

### Assets
- For cryptocurrency-denominated ledgers, use CAIP-19 asset identifiers (as in Payments 1.0).
- For fiat, use ISO 4217 codes.

### Hashing

Content and chain position are committed **separately**, so that re-ordering an entry during conflict resolution (see [Concurrent Appends](#concurrent-appends)) never invalidates the creator's signature.

- **`entry_hash`** (content commitment): SHA-256 over the JCS (RFC 8785) canonicalization of the entry, excluding `seq`, `prev_hash`, `chain_hash`, `signature`, `ack_signatures`, `approvals`, `status` and `entry_hash` itself; base64url without padding.
  - Optional fields that are absent MUST be omitted, not serialized as `null`, unless this specification shows them as `null`.
  - Fields excluded from the content commitment that an entry does not carry (for example `approvals` on expense entries) have no effect on the hash.
- **`chain_hash`** (position commitment): SHA-256 over the JCS canonicalization of `{ "entry_hash": <entry_hash>, "prev_hash": <prev_hash>, "seq": <seq> }`; base64url without padding.
- **`prev_hash`**: the `chain_hash` of the previous entry, regardless of that entry's status. The first entry uses `prev_hash: null`.

### Signatures
All signatures are DID-JWS in compact serialization, `alg` `EdDSA` (other algorithms MAY be negotiated via Discover Features), with `kid` identifying the signer's DID.

| Signature | By | Payload |
|---|---|---|
| `signature` | entry creator (`created_by`) | the `entry_hash` string |
| `ack_signatures[did]` | a finalising participant | the `chain_hash` string |
| `approvals[did]` | an approver (books) | the string `"approve:" + entry_hash` |
| checkpoint `signature` | the keeper | the string `"checkpoint:" + state_digest` |

- The prefixes separate the signing domains, so an approval can never be replayed as a creator signature or a checkpoint.
- Verifiers MUST resolve the signer's DID to its current verification method using that DID method's resolution rules. Extracting keys from the DID string is only valid for methods that define it (for example `did:key`).
- Sign-then-encrypt is RECOMMENDED for `entry`, `settle` and `settle-confirm`.

### Timestamps and clock skew
- A receiver MUST reject (`problem-report(timestamp-invalid)`) an entry whose `timestamp` is more than 300 seconds ahead of the receiver's clock.
- Entries with old timestamps are legitimate, for example entries created offline. They are ordered by the rules in [Concurrent Appends](#concurrent-appends) and can never be placed before a final entry.

---

## Data Model

### LedgerDescriptor

Shared metadata agreed upon at creation.

**Expense profile example:**

```json
{
  "ledger_id": "ldg_7f9a2b...",
  "name": "Apartment Expenses",
  "profile": "expense",
  "participants": [
    { "did": "did:peer:alice", "alias": "Alice" },
    { "did": "did:peer:bob", "alias": "Bob" }
  ],
  "currency": {
    "code": "USD",
    "decimals": 2
  },
  "asset": null,
  "rules": {
    "default_split": "equal",
    "require_ack": true,
    "settle_threshold": null,
    "settle_ttl_hours": 168,
    "entry_ttl_days": 30,
    "auto_settle": false
  },
  "created_at": "2026-01-15T10:00:00Z",
  "created_by": "did:peer:alice"
}
```

**Books profile example:**

```json
{
  "ledger_id": "ldg_b00c5e...",
  "name": "Acme Traders — Books",
  "profile": "books",
  "finality": { "mode": "keeper", "keeper": "did:example:owner" },
  "participants": [
    { "did": "did:example:owner", "alias": "Owner", "roles": ["owner"] },
    { "did": "did:example:accountant", "alias": "Accountant", "roles": ["poster"] },
    { "did": "did:example:cfo", "alias": "CFO", "roles": ["approver", "admin"] },
    { "did": "did:example:auditor", "alias": "Auditor", "roles": ["reviewer"] }
  ],
  "currency": { "code": "INR", "decimals": 2 },
  "rules": {
    "entry_ttl_days": 30,
    "rounding": { "mode": "half-up", "tax": "per-line", "invoice_round_off": "100" },
    "approval_policy": [
      { "vtypes": ["sys:vt:payment"], "min_quantity": "10000000", "approvals": 1 }
    ]
  },
  "books": {
    "entity_name": "Acme Traders Private Limited",
    "timezone": "Asia/Kolkata",
    "fiscal_year_start": "04-01",
    "books_begin": "2026-04-01",
    "tax_regime": "in-gst",
    "tax_registration": { "id": "27AAACA1234A1Z5", "region": "27" },
    "features": {
      "bill_wise": true,
      "cost_centres": false,
      "inventory": false,
      "multi_currency": false
    }
  },
  "created_at": "2026-04-01T09:00:00+05:30",
  "created_by": "did:example:owner"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | Unique ledger identifier |
| `name` | string | Yes | Human-readable label |
| `profile` | enum | No | `expense` (default) or `books` |
| `finality` | object | No | See [Finality](#finality). The default depends on the profile. |
| `participants` | array | Yes | Participant objects: `did`, optional `alias`, and for books `roles` |
| `currency` | object | Yes | Ledger (base) currency: ISO 4217 `code` and `decimals` |
| `asset` | object | No | CAIP-19 asset identifier for crypto-denominated ledgers |
| `rules` | object | Yes | Ledger behaviour rules (below) |
| `books` | object | Books only | Books configuration (below) |
| `created_at` | string | Yes | ISO 8601 creation timestamp |
| `created_by` | string | Yes | DID of the creator |

**Rules:**

| Field | Default | Profile | Description |
|-------|---------|---------|-------------|
| `default_split` | `"equal"` | expense | Default split type for new entries |
| `require_ack` | `true` | expense | `false` is equivalent to `finality.mode = "solo"` |
| `settle_threshold` | `null` | expense | Prompt settlement when any \|balance\| exceeds this quantity |
| `settle_ttl_hours` | `168` | expense | A pending settlement not confirmed within this time MAY be cancelled by any plan party |
| `auto_settle` | `false` | expense | Automatically trigger settlement when the threshold is reached |
| `entry_ttl_days` | `30` | both | Days an entry can remain `pending` before auto-void |
| `rounding` | `{ "mode": "half-up", "tax": "per-line", "invoice_round_off": null }` | books | Rounding mode; tax rounding per line or per voucher; invoice round-off unit in atomic units (`"100"` = to the nearest whole unit), or `null` for none |
| `approval_policy` | `[]` | books | Rules requiring approvals before finality (see [Approvals](#approvals)) |

**Books configuration (`books`):**

| Field | Required | Description |
|-------|----------|-------------|
| `entity_name` | Yes | Legal or display name of the entity whose books these are |
| `timezone` | Yes | IANA timezone for all accounting dates |
| `fiscal_year_start` | Yes | `MM-DD` on which each fiscal year begins |
| `books_begin` | Yes | Date from which the books are kept. Opening balances are as at this date. |
| `tax_regime` | No | Tax regime identifier (see [Taxes](#taxes)), or absent for no tax computation |
| `tax_registration` | No | `{ "id": "<registration number>", "region": "<regime region code>" }` |
| `features` | No | Booleans enabling optional features: `bill_wise`, `cost_centres`, `inventory`, `multi_currency` |

The descriptor is immutable after creation. Books configuration changes after creation are made by `book.config` entries (see [Books entry types](#books-entry-types)). Membership changes in the books profile are made by `member.*` entries. The expense profile's participant set is fixed at creation.

### Entry

An entry is one record in the ledger's hash chain. All entries share a common header. The rest depends on the profile.

**Common header:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `entry_id` | string | Yes | Unique entry identifier |
| `ledger_id` | string | Yes | Parent ledger |
| `seq` | number | Yes | Chain position (provisional until final) |
| `prev_hash` | string | Yes | `chain_hash` of the previous entry (`null` for the first entry) |
| `type` | string | Yes | Entry type, defined by the profile |
| `created_by` | string | Yes | DID of the creator. `signature` verifies against it. On direct receipt it MUST equal the message's `from` DID or the authenticated sender of the group transport. |
| `timestamp` | number | Yes | Creation time (ms since epoch). The first key of canonical ordering. |
| `signature` | string | Yes | Creator DID-JWS over `entry_hash` |
| `ack_signatures` | object | No | `did → DID-JWS` over `chain_hash` |
| `approvals` | object | No | Books only: `did → DID-JWS` over `"approve:" + entry_hash` |
| `status` | enum | Yes | See [Entry States](#entry-states) |
| `entry_hash` | string | Yes | Content commitment |
| `chain_hash` | string | Yes | Position commitment |

**Expense entry.** This is the original entry shape, unchanged.

```json
{
  "entry_id": "ent_3c68ca...",
  "ledger_id": "ldg_7f9a2b...",
  "seq": 5,
  "prev_hash": "base64url(chain_hash of previous entry)",
  "type": "expense",
  "created_by": "did:peer:alice",
  "paid_by": "did:peer:alice",
  "amount": {
    "quantity": "3500",
    "display": { "currency": "USD", "value": "35.00" }
  },
  "split": {
    "type": "equal",
    "among": ["did:peer:alice", "did:peer:bob"]
  },
  "description": "Groceries",
  "category": "food",
  "occurred_at": "2026-01-20T18:30:00Z",
  "timestamp": 1737398400000,
  "attachments": [],
  "ref_entry_id": null,
  "signature": "<DID-JWS by created_by over entry_hash>",
  "ack_signatures": {},
  "status": "pending",
  "entry_hash": "base64url(SHA-256 of JCS-canonicalized entry content)",
  "chain_hash": "base64url(SHA-256 of {entry_hash, prev_hash, seq})"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | enum | Yes | `expense`, `settlement`, `adjustment` |
| `paid_by` | string | Yes | DID of who paid (expense) or who sent payment (settlement) |
| `amount` | object | Yes | Total amount with `quantity` and `display` |
| `split` | object | Yes | How the amount is divided (see [Split Types](#split-types)) |
| `description` | string | Yes | Human-readable description |
| `category` | string | No | Category tag |
| `occurred_at` | string | No | When the expense occurred |
| `attachments` | array | No | Receipt references (ContentRef or base64 data) |
| `ref_entry_id` | string | No | The entry this adjustment corrects, or the entry this settlement relates to |

**Books entry.** The common header plus a typed `body`. Books entries MAY carry `authz_ref` (see [Authorization](#authorization)).

```json
{
  "entry_id": "ent_91d0...",
  "ledger_id": "ldg_b00c5e...",
  "seq": 812,
  "prev_hash": "base64url(...)",
  "type": "voucher.post",
  "created_by": "did:example:accountant",
  "timestamp": 1790150400000,
  "body": { "...": "type-specific; see Books entry types" },
  "signature": "<DID-JWS over entry_hash>",
  "ack_signatures": { "did:example:owner": "<DID-JWS over chain_hash>" },
  "approvals": {},
  "status": "confirmed",
  "entry_hash": "base64url(...)",
  "chain_hash": "base64url(...)"
}
```

### Split Types

These apply to the expense profile.

#### Equal
Divide equally among the specified participants, or among all participants if `among` is omitted.

```json
{ "type": "equal", "among": ["did:peer:alice", "did:peer:bob"] }
```

#### Exact
Explicit amounts per participant. They MUST sum to the entry's `amount.quantity`.

```json
{
  "type": "exact",
  "amounts": {
    "did:peer:alice": "2000",
    "did:peer:bob": "1500"
  }
}
```

#### Percentage
Percentage per participant. The values MUST sum to `"100"`.

```json
{
  "type": "percentage",
  "percentages": {
    "did:peer:alice": "60",
    "did:peer:bob": "40"
  }
}
```

#### Shares
Ratio-based split. Each participant's share = `their_shares / total_shares * amount`.

```json
{
  "type": "shares",
  "shares": {
    "did:peer:alice": 2,
    "did:peer:bob": 1
  }
}
```

#### Deterministic Rounding

`equal`, `percentage` and `shares` splits can produce fractional atomic units. Every agent MUST allocate identically, or balances diverge and the sum-to-zero invariant breaks. The following rule is normative:

1. Compute each participant's raw share in atomic units and round **down** (floor).
2. Let `r = amount.quantity - sum(floored shares)`. It is always true that `0 <= r < participant count`.
3. Give the `r` remaining units one each to the first `r` participants in ascending lexicographic (byte) order of their DIDs.

`exact` splits are unaffected, because they MUST already sum exactly. Two agents computing the split for the same entry MUST produce bit-identical allocations.

### Balance (expense profile)

Balance is **computed, not stored**. It is derived from all `confirmed` entries.

For each confirmed expense entry:
- The `paid_by` participant is **credited** the full `amount.quantity`.
- Each participant in the `split` is **debited** their portion.

For each confirmed settlement entry:
- The `paid_by` (debtor) is **credited** the settlement amount.
- The recipient (creditor) is **debited** the settlement amount.

Net balance per participant = total credits − total debits. Positive means the participant is owed money; negative means they owe money. The sum of all balances MUST always equal zero. The Deterministic Rounding rule guarantees that every agent computes the same allocations and therefore the same balances.

Balance values and `balance_snapshot` fields use signed quantities, for example `"1250"` for a positive balance and `"-1250"` for a negative one.

---

## Finality

An entry's content is fixed when its creator signs it. Its **position** is fixed when it becomes **final**. Only final, confirmed entries affect balances.

The ledger's `finality.mode` determines who finalises positions.

| Mode | Finalised by | Intended use |
|---|---|---|
| `all-participants` | countersignatures (`ack`) over `chain_hash` from **every participant other than the creator** | expense ledgers, small bilateral books |
| `keeper` | the countersignature of the single participant named in `finality.keeper` | books with several members |
| `solo` | the creator's own signature (no countersignature) | a single writer |

- **`all-participants`** is the expense profile's default. `rules.require_ack: false` is equivalent to `solo`.
- **`keeper`** is the books profile's default:
  - The keeper countersigns every entry it finalises, **including its own**.
  - Acks from anyone other than the keeper have no effect on finality in this mode.
- **`solo`**:
  - The ledger MUST have exactly one participant permitted to create entries. With several concurrent writers, replicas can finalise different orders and diverge.
  - No single party is prevented from fabricating entries in this mode. Use it only where that is acceptable.

### The finality frontier
The chain is divided into a **final region** (a prefix) and a **pending region**.

- The frontier advances monotonically. An entry becomes final only when every entry before it is final.
- In `all-participants` and `keeper` mode, an entry is final when it holds every required countersignature, **each of which verifies over its current `chain_hash`**.
- When the frontier passes a `disputed`, `rejected` or `voided` entry, that entry's position becomes final with it (its status is unchanged, and it does not count toward balances). Such an entry never blocks the frontier.
- In `keeper` mode, a keeper countersignature commits every earlier position. A pending entry that lacks the keeper's countersignature but lies before an entry that carries a valid one was passed over by the keeper. It MUST be treated as `rejected`, even if the agent never received the corresponding `reject`. This lets agents that join later converge on the same statuses.

### Ack validity
- An ack commits to content **and** position.
- Whenever an entry's position changes (see [Concurrent Appends](#concurrent-appends)), every ack whose payload does not equal the entry's new `chain_hash` MUST be discarded.
- An agent MAY buffer acks for positions beyond the frontier. It MUST count an ack only if it still verifies over the entry's `chain_hash` at the time the frontier reaches that entry.

### Keeper duties (keeper mode)
The keeper finalises pending entries in chain order. Before countersigning an entry, the keeper MUST verify all of the following:

1. The creator's signature and the content hash.
2. The creator's authorization for the entry type at that position (see [Authorization](#authorization)).
3. That any approvals required by `rules.approval_policy` are present and valid.
4. The entry's full validity against the ledger state computed from all final entries before it (see [Books Validation](#books-validation)).

If an entry is invalid, the keeper MUST NOT countersign it. It sends `reject` with a books reason code, and the entry becomes `rejected`. The keeper MUST NOT countersign two different `chain_hash` values at the same `seq`.

### Keeper equivocation
- Two keeper countersignatures that verify over different `chain_hash` values at the same `seq` prove equivocation.
- An agent that observes this MUST stop accepting new entries, respond with `problem-report(chain-diverged)` carrying both signed values as evidence, and treat the ledger as read-only until the participants reconcile. A reconciliation is normally a `keeper.rotate` followed by a manual review.

### Keeper rotation
`keeper.rotate` (see [Books entry types](#books-entry-types)) changes the keeper. It takes effect for all positions after it. No single participant other than the keeper can move the keeper role.

- **Handover.** A `keeper.rotate` created by the current keeper is finalised by the keeper's own countersignature, like any other entry.
- **Proposal.** A `keeper.rotate` created by any other `owner` or `admin` is a proposal. It becomes final only when it holds countersignatures over its `chain_hash` from a **strict majority** of the participants holding `owner` or `admin` at its position. The current keeper counts as one of them if it holds either role. The keeper MUST NOT finalise a proposal with its countersignature alone.
- **Voting.** Owners and admins vote by countersigning the proposal's position with an `ack` message. The keeper does not countersign entries after an open proposal while the vote is open. A proposal that has not reached the majority within 24 hours of its `timestamp` is refused by the keeper with `reject(not-authorized)`, and the ledger continues.
- **Recovery.** When the keeper is unavailable, the same majority finalises a proposal. Its majority countersignature commits every earlier position exactly as a keeper countersignature does: pending entries before it that the previous keeper never countersigned are refused, so the ledger does not stall behind them. The new keeper then reviews every later pending entry.
- A `keeper.rotate` MUST name a participant holding `owner` or `admin` who is not already the keeper.
- If the previous keeper concurrently finalised a different entry at the proposal's position, the ledger has diverged and the participants MUST reconcile manually.

### Approvals
Approvals implement maker-checker control and are independent of finality.

- An approval is a signature by a participant holding the `approver` role over `"approve:" + entry_hash`, collected in the entry's `approvals` map. It is sent with the `approve` message.
- `rules.approval_policy` is an ordered list of rules. Each rule is:

  ```json
  { "vtypes": ["sys:vt:payment"], "min_quantity": "10000000", "approvals": 1 }
  ```

  A rule applies to `voucher.post`, `voucher.amend` and `voucher.cancel` entries whose voucher type (or its base type) is in `vtypes`, and whose voucher total (the sum of debit lines) is at least `min_quantity`.
- An entry that a rule applies to MUST carry at least `approvals` valid approvals, from approvers other than the entry's creator, before it can become final.
- Absent approvals keep the entry pending. They are never a reason to reject it, unless the entry's TTL expires.

---

## States

### Ledger States

```
PROPOSED -> ACTIVE <-> SETTLING
         -> DECLINED
                    -> CLOSED
```

| State | Description |
|-------|-------------|
| `proposed` | `create` sent, waiting for all participants to `accept`. Bilateral ledgers activate on the single `accept`; group ledgers activate when the creator broadcasts `active`. |
| `declined` | A participant responded `accept` with `accepted: false`. Terminal; no entries are accepted. |
| `active` | All participants accepted; entries can be added. |
| `settling` | Expense profile: a settlement is in progress via Payments 1.0. |
| `closed` | Closed by agreement; no further entries. |

In the books profile, the `create` MAY list only the creator as a participant. In that case the ledger is `active` immediately, and further participants are added by `member.add` entries.

### Entry States

```
pending -> confirmed  (final with all required countersignatures)
        -> disputed   (expense: reject received)
        -> rejected   (books: keeper refused the entry)
        -> voided     (adjustment confirmed, TTL expired, or superseded pending entry withdrawn)
disputed -> voided    (a confirmed adjustment references it, or TTL expires)
```

| State | Counts toward balance | Blocks the frontier | Description |
|-------|---|---|-------------|
| `pending` | No | Yes | Awaiting countersignature and/or approvals; position is provisional |
| `confirmed` | Yes | — | Final position, all required signatures present |
| `disputed` | No | No | A participant rejected the entry (expense profile) |
| `rejected` | No | No | The keeper refused the entry, with a reason (books profile) |
| `voided` | No | No | Nullified; remains in the chain for audit |

---

## Books Profile

The books profile turns the chain into a complete double-entry accounting record.

- Master records (groups, accounts, voucher types, tax rates, stock items), vouchers and control records (period locks, membership, configuration) are all entries.
- The ledger **state** is the deterministic fold of confirmed entries in chain order.
- All balances and statements are computed from that state.

### Books entry types

| `type` | Required role | Body (summary) |
|---|---|---|
| `book.config` | admin | Replacement values for mutable books settings: `entity_name`, `features`, `rules.rounding`, `rules.approval_policy`, `tax_registration` |
| `member.add` / `member.update` / `member.remove` | admin | `{ "did", "alias"?, "roles"[] }` / `{ "did" }` |
| `keeper.rotate` | admin | `{ "keeper": "<did>" }` |
| `group.create` / `group.alter` | poster | `{ "group_id", "name", "alias"?, "under", "nature"?, "affects_gross_profit"?, "deleted"? }` |
| `account.create` / `account.alter` | poster | See [Accounts](#accounts) |
| `vtype.create` / `vtype.alter` | admin | See [Voucher Types](#voucher-types) |
| `tax.rate` | admin | See [Taxes](#taxes) |
| `cost-centre.create` / `cost-centre.alter` | poster | `{ "centre_id", "name", "under"?, "category"?, "deleted"? }` |
| `unit.create` / `unit.alter` | poster | See [Inventory](#inventory) |
| `location.create` / `location.alter` | poster | See [Inventory](#inventory) |
| `item.create` / `item.alter` | poster | See [Inventory](#inventory) |
| `currency.create` / `currency.rate` | admin | See [Multiple Currencies](#multiple-currencies) |
| `voucher.post` | poster | `{ "voucher": Voucher }` |
| `voucher.amend` | poster | `{ "voucher_id", "supersedes": "<entry_id>", "voucher": Voucher }` |
| `voucher.cancel` | poster | `{ "voucher_id", "supersedes": "<entry_id>", "reason" }` |
| `period.lock` / `period.unlock` | admin | `{ "through": "YYYY-MM-DD" }` |
| `review.flag` / `review.clear` | reviewer | `{ "voucher_id", "note"? }` |
| `checkpoint` | keeper | See [Checkpoints](#checkpoints) |
| `import.expense` | poster | `{ "voucher": Voucher, "source": { "ledger_id", "entry_id", "entry_hash", "chain_hash" } }`: records an expense-profile entry as a voucher, with provenance |

`owner` implies every role. `admin` implies `poster`. There is no delete entry type: master records are retired with `deleted: true`, and vouchers are cancelled.

### Chart of Accounts

#### Nature
Every group and account has one **nature**: `assets`, `liabilities`, `income` or `expenses`. Nature is set on primary groups and inherited by everything beneath them.

#### Predefined groups
Every books ledger contains the following groups, with reserved identifiers. They cannot be deleted or re-parented. They MAY be renamed for display (for example for localisation) with `group.alter { name }`.

| Identifier | Name | Under | Nature | Affects gross profit |
|---|---|---|---|---|
| `sys:grp:branch-divisions` | Branch / Divisions | — | liabilities | no |
| `sys:grp:capital` | Capital Account | — | liabilities | no |
| `sys:grp:reserves-surplus` | Reserves & Surplus | capital | liabilities | no |
| `sys:grp:current-assets` | Current Assets | — | assets | no |
| `sys:grp:bank-accounts` | Bank Accounts | current-assets | assets | no |
| `sys:grp:cash-in-hand` | Cash-in-Hand | current-assets | assets | no |
| `sys:grp:deposits-asset` | Deposits (Asset) | current-assets | assets | no |
| `sys:grp:loans-advances-asset` | Loans & Advances (Asset) | current-assets | assets | no |
| `sys:grp:stock-in-hand` | Stock-in-Hand | current-assets | assets | no |
| `sys:grp:sundry-debtors` | Sundry Debtors | current-assets | assets | no |
| `sys:grp:current-liabilities` | Current Liabilities | — | liabilities | no |
| `sys:grp:duties-taxes` | Duties & Taxes | current-liabilities | liabilities | no |
| `sys:grp:provisions` | Provisions | current-liabilities | liabilities | no |
| `sys:grp:sundry-creditors` | Sundry Creditors | current-liabilities | liabilities | no |
| `sys:grp:direct-expenses` | Direct Expenses | — | expenses | **yes** |
| `sys:grp:direct-incomes` | Direct Incomes | — | income | **yes** |
| `sys:grp:fixed-assets` | Fixed Assets | — | assets | no |
| `sys:grp:indirect-expenses` | Indirect Expenses | — | expenses | no |
| `sys:grp:indirect-incomes` | Indirect Incomes | — | income | no |
| `sys:grp:investments` | Investments | — | assets | no |
| `sys:grp:loans-liability` | Loans (Liability) | — | liabilities | no |
| `sys:grp:bank-od` | Bank OD A/c | loans-liability | liabilities | no |
| `sys:grp:secured-loans` | Secured Loans | loans-liability | liabilities | no |
| `sys:grp:unsecured-loans` | Unsecured Loans | loans-liability | liabilities | no |
| `sys:grp:misc-expenses-asset` | Misc. Expenses (Asset) | — | assets | no |
| `sys:grp:purchase-accounts` | Purchase Accounts | — | expenses | **yes** |
| `sys:grp:sales-accounts` | Sales Accounts | — | income | **yes** |
| `sys:grp:suspense` | Suspense A/c | — | liabilities | no |

Predefined accounts:
- `sys:acc:cash`: "Cash", under `sys:grp:cash-in-hand`.
- `sys:acc:profit-loss`: "Profit & Loss A/c". It belongs to no group and accumulates prior-period results; see [Computed State](#computed-state).
- `sys:acc:round-off`: "Round Off", under `sys:grp:indirect-expenses`. It is used for invoice round-off.

#### Groups
- `under` MUST reference an existing group. Cycles MUST be rejected.
- `nature` MAY be given only for a new primary group (one with no `under`).
- `affects_gross_profit` MAY be given only for a primary group whose nature is `income` or `expenses`.
- Group membership MUST always be evaluated by walking the tree. "An account under Sundry Debtors" includes accounts in any descendant group.

#### Accounts

```json
{
  "account_id": "acc_acme",
  "name": "Acme Distributors",
  "alias": "ACME",
  "under": "sys:grp:sundry-debtors",
  "opening": { "side": "dr", "quantity": "2500000" },
  "party": {
    "legal_name": "Acme Distributors LLP",
    "address": "12 Market Road, Pune",
    "region": "27",
    "country": "IN",
    "tax_id": "27AAAFA9876B1Z2",
    "tax_registration_type": "regular",
    "contact": { "email": "accounts@acme.example" }
  },
  "bill_wise": { "credit_days": 30 },
  "tax_binding": null,
  "cost_centres": false,
  "currency": null,
  "deleted": false
}
```

| Field | Required | Description |
|---|---|---|
| `account_id` | Yes | Identifier |
| `name` | Yes | Unique within the ledger (case-insensitive, after Unicode NFKC normalisation), across names and aliases |
| `alias` | No | Alternative unique name |
| `under` | Yes | Group |
| `opening` | No | Opening balance as at `books_begin`: `side` `dr`/`cr` plus `quantity`. Only for accounts whose nature is `assets` or `liabilities`. |
| `party` | No | Counterparty details. `region` is the tax-regime region code (for example a state code). `tax_id` is the counterparty's tax registration. |
| `bill_wise` | No | Enables bill-by-bill tracking (requires `features.bill_wise`); `credit_days` is the default due period |
| `tax_binding` | No | Marks the account as a tax account: `{ "component": "<code>", "direction": "output" \| "input" }` (see [Taxes](#taxes)) |
| `cost_centres` | No | Lines on this account require cost-centre allocation (requires `features.cost_centres`) |
| `currency` | No | Foreign currency of the account (requires `features.multi_currency`) |
| `deleted` | No | Retires the account. Only valid if it has no postings, no opening balance and no bills. |

**Alterations.** `account.alter` carries the complete new record. It takes effect from its position; earlier vouchers are unaffected. Changing `under` to a group of a different nature is only valid when the account has no postings.

### Voucher Types

Every voucher has a **voucher type**, and every voucher type has a **base type** that fixes its accounting behaviour.

| Base type (`sys:vt:<base>`) | Posts to accounts | Affects stock | Line rules |
|---|---|---|---|
| `contra` | yes | no | Every line is on an account under Cash-in-Hand or Bank Accounts (or Bank OD) |
| `payment` | yes | no | At least one credit line on a cash or bank account |
| `receipt` | yes | no | At least one debit line on a cash or bank account |
| `journal` | yes | no | No line on a cash or bank account |
| `sales` | yes | optional | At least one credit line under Sales Accounts; items (if any) are outward |
| `purchase` | yes | optional | At least one debit line under Purchase Accounts; items (if any) are inward |
| `credit-note` | yes | optional | Sales return or reduction: at least one debit line under Sales Accounts |
| `debit-note` | yes | optional | Purchase return or reduction: at least one credit line under Purchase Accounts |
| `reversing-journal` | yes | no | As `journal`; REQUIRES `reverse_on` |
| `stock-journal` | no | yes | Items only: transfers between locations, consumption and production |
| `physical-stock` | no | yes | Items only: counted quantities (see [Inventory](#inventory)) |
| `delivery-note` | no | yes | Items only, outward, before invoicing |
| `receipt-note` | no | yes | Items only, inward, before invoicing |
| `rejection-in` / `rejection-out` | no | yes | Items only, returns against notes |
| `sales-order` / `purchase-order` | no | no | Commitments; no effect on balances or stock |
| `memorandum` | no | no | Recorded but never affects balances |

Every base type exists as a predefined voucher type with identifier `sys:vt:<base>`. Participants MAY define additional voucher types.

```json
{
  "vtype_id": "vt_export_sales",
  "name": "Export Sales",
  "base": "sales",
  "abbreviation": "ExpS",
  "numbering": {
    "method": "automatic",
    "prefix": "EXP/",
    "suffix": "/26-27",
    "width": 4,
    "start": 1,
    "reset": "fiscal-year"
  },
  "defaults": { "narration": null },
  "deleted": false
}
```

- `numbering.method` is one of `automatic`, `manual` or `none`.
- `numbering.reset` is one of `fiscal-year` (default), `month` or `never`.

### Vouchers

```json
{
  "voucher_id": "vch_7e1c...",
  "vtype": "sys:vt:sales",
  "date": "2026-09-23",
  "number": null,
  "reference": "PO-5512",
  "party": "acc_acme",
  "narration": "Consulting services, September",
  "lines": [
    {
      "account": "acc_acme",
      "side": "dr",
      "quantity": "118000",
      "bills": [
        { "kind": "new", "ref": "INV-0042", "quantity": "118000", "due": "2026-10-23" }
      ]
    },
    {
      "account": "acc_sales_services",
      "side": "cr",
      "quantity": "100000",
      "cost": [ { "centre": "cc_pune", "quantity": "100000" } ]
    },
    { "account": "acc_cgst_out", "side": "cr", "quantity": "9000" },
    { "account": "acc_sgst_out", "side": "cr", "quantity": "9000" }
  ],
  "tax": {
    "regime": "in-gst",
    "place_of_supply": "27",
    "supply_class": "b2b",
    "reverse_charge": false,
    "rows": [
      {
        "basis": "998311",
        "taxable": "100000",
        "components": [
          { "code": "cgst", "rate_bp": 900, "quantity": "9000" },
          { "code": "sgst", "rate_bp": 900, "quantity": "9000" }
        ]
      }
    ]
  },
  "items": [],
  "flags": { "optional": false },
  "reverse_on": null,
  "attachments": []
}
```

| Field | Required | Description |
|---|---|---|
| `voucher_id` | Yes | Stable across amendments |
| `vtype` | Yes | Voucher type |
| `date` | Yes | Accounting date; the voucher takes effect on this date |
| `number` | No | `null` for automatic numbering (assigned at finality); a string for `manual` numbering |
| `reference` | No | External reference (supplier invoice number, cheque number, …) |
| `party` | No | The counterparty account, where the base type has one |
| `narration` | No | Free text |
| `lines` | Posting base types | Accounting lines (below) |
| `tax` | No | Tax computation record (see [Taxes](#taxes)) |
| `items` | Stock base types, optional for invoices | Inventory lines (see [Inventory](#inventory)) |
| `flags.optional` | No | An optional voucher has no effect until amended with `optional: false` |
| `reverse_on` | `reversing-journal` only | Date on which the voucher's effect is reversed |
| `attachments` | No | ContentRefs (invoices, receipts) |

**Lines:**

| Field | Required | Description |
|---|---|---|
| `account` | Yes | Account identifier |
| `side` | Yes | `dr` or `cr` |
| `quantity` | Yes | Unsigned, non-zero, in the ledger currency |
| `bills` | For bill-wise accounts | Bill allocations; their quantities MUST sum to the line quantity |
| `cost` | For accounts with `cost_centres` | Cost-centre allocations; their quantities MUST sum to the line quantity |
| `fx` | For foreign-currency accounts | See [Multiple Currencies](#multiple-currencies) |
| `narration` | No | Per-line narration |

**Bill allocations:**

| `kind` | Meaning |
|---|---|
| `new` | Opens a new bill `ref` on the party account (unique per party). `due` defaults to date + `credit_days`. |
| `against` | Settles, fully or partly, an existing open bill `ref` on the same party |
| `advance` | An advance, opened as a bill with the given `ref`, to be settled by later `against` allocations |
| `on-account` | Unallocated amount; affects the balance, not any bill |

### Books Validation

An entry is valid only if **every** rule below holds. The keeper, and in `all-participants` mode every participant, MUST verify these before countersigning. Every agent MUST re-verify them when folding.

**Static rules** (the entry alone):
1. At least two lines. No line quantity is zero.
2. Σ `quantity` over `dr` lines = Σ `quantity` over `cr` lines, for posting base types. Non-posting base types carry no lines.
3. Bill and cost allocations sum to their line quantity.
4. The tax record is internally consistent under its regime (see [Taxes](#taxes)).
5. Each item line's value is consistent with quantity × rate under the rounding rules (see [Inventory](#inventory)).
6. Dates are valid calendar dates. `reverse_on` > `date`.

**Positional rules** (against the state folded from all confirmed entries before this entry):
1. Every referenced account, group, voucher type, cost centre, item, unit and location exists and is not deleted.
2. The line rules of the voucher's base type hold (group membership by tree walk).
3. `date` ≥ `books_begin`, and `date` is after the latest `period.lock.through`.
4. The tax postings match the tax record: for each tax component and direction, the sum of the voucher's lines on accounts bound to that component equals the sum of that component in `tax.rows` (see [Taxes](#taxes)).
5. Bills:
   - `new` refs are unique per party;
   - `against` refs exist on the same party and have sufficient open quantity;
   - allocations are only made on bill-wise accounts.
6. A manual `number` is unique within its series (see [Numbering](#numbering)).
7. For `voucher.amend` and `voucher.cancel`:
   - `supersedes` MUST be the entry that holds the voucher's current version;
   - the voucher's original date and its amended date MUST both be outside locked periods;
   - an amendment MUST NOT move the voucher into a different fiscal year.
8. Master rules:
   - names and aliases are unique;
   - `deleted` only when unused;
   - no group cycles;
   - nature constraints hold.
9. The creator holds a role permitting the entry type (see [Authorization](#authorization)).
10. Required approvals are present.

A violation leads to `reject` (keeper mode) or `reject`/`problem-report` (all-participants mode) with one of the [books reject reasons](#reject).

### Amendments and Cancellation

- A voucher's **current version** is the body carried by the most recent confirmed `voucher.post` or `voucher.amend` entry for its `voucher_id`.
- Only the current version has any effect. Superseded versions stay in the chain, and together they form the voucher's complete edit history: who changed what, when, and under whose countersignature.
- `voucher.cancel` removes the voucher's effect entirely, and **keeps its number**. A cancelled voucher cannot be amended.
- Two concurrent amendments of the same voucher both name the same `supersedes`. The first to become final wins. The second fails positional rule 7 and is rejected (`stale-supersede`), and its creator re-applies the change against the new current version.

### Numbering

Voucher numbers are gapless, per **series**, and assigned deterministically at finality.

- A series is (`vtype`, fiscal year) when `reset` is `fiscal-year`, (`vtype`, calendar month) when `reset` is `month`, and (`vtype`) when `reset` is `never`.
- For `automatic` numbering, a `voucher.post` with `number: null` receives, when it becomes final, the next counter value in its series. That value is the number of confirmed `voucher.post` entries already numbered in the series, plus `start`.
  - It is formatted as `prefix + zero-padded(counter, width) + suffix`.
  - Every agent computes the same number from the same chain.
- The assigned number belongs to the voucher permanently. Amendments keep it (they cannot change the fiscal year), and cancellations keep it.
- For `manual` numbering, `number` is supplied by the creator and MUST be unique in the series.
- With `none`, vouchers are unnumbered.
- Before finality, applications MUST present a voucher's number as provisional.

### Periods

- **Fiscal years** begin on `fiscal_year_start` each year. The fiscal year of a date is the one containing it.
- **`period.lock { through }`** forbids any voucher post, amendment or cancellation dated on or before `through`, for all positions after the lock.
  - Locks are cumulative; the effective lock date is the latest `through`.
  - Locking through the end of a fiscal year closes that year.
- **`period.unlock { through }`** sets the effective lock date back to `through`. It MUST be earlier than the current lock date.

No closing journal is required at year end. The next year's opening balances are computed (see [Computed State](#computed-state)).

### Taxes

The protocol provides a regime-neutral tax framework, and regime annexes that make it concrete.

**Tax rates** (`tax.rate` entries) are dated data, never constants:

```json
{
  "rate_id": "tr_998311",
  "regime": "in-gst",
  "basis": "998311",
  "rate_bp": 1800,
  "cess_bp": 0,
  "effective_from": "2026-04-01"
}
```

- `basis` is the classification code of the goods or service (for example HSN/SAC under `in-gst`).
- The applicable rate for a voucher line is the latest `tax.rate` for its basis whose `effective_from` ≤ the voucher date.

**Tax accounts** carry `tax_binding: { component, direction }`.
- Output tax (collected on supplies) is credited to `output` accounts.
- Input tax (paid on purchases, where recoverable) is debited to `input` accounts.

**Tax record on a voucher (`tax`):**

| Field | Description |
|---|---|
| `regime` | MUST equal the ledger's `tax_regime` |
| `place_of_supply` | Region code where the supply is taxed |
| `supply_class` | Regime-defined classification (for example `b2b`, `b2c`, `export`) |
| `reverse_charge` | Whether the recipient pays the tax |
| `rows[]` | One per basis and rate: `basis`, `taxable` (quantity), and `components[]` of `{ code, rate_bp, quantity }` |

**Consistency (normative, all regimes):**
1. The component quantities are computed by the regime's rules from `taxable` and the rate, using `rules.rounding.mode`. They are rounded per row when `rules.rounding.tax` is `per-line`, or once per component over the voucher total when it is `per-voucher`.
2. For each (`component`, `direction`), Σ quantity in `rows` = Σ quantity of the voucher's lines on accounts bound to that component and direction.
   - For `sales` and `debit-note`, bound lines are credits to output accounts (or debits to input accounts for a purchase return).
   - For `purchase` and `credit-note`, bound lines are debits to input accounts (or debits to output accounts for a sales return).
3. When `rules.rounding.invoice_round_off` is set, the difference between the rounded and the unrounded voucher total is posted to `sys:acc:round-off`. That difference MUST be less than the round-off unit.

**`tax:generic` regime.** A single component `tax` with rate `rate_bp`, where quantity = round(taxable × rate_bp / 10000). `place_of_supply` and `supply_class` are informational.

**`tax:in-gst` regime (Annex A)** is normative when `tax_regime` is `in-gst`:

- **Region codes** are the two-digit state and union-territory codes (for example `27` Maharashtra, `29` Karnataka, `97` Other Territory).
  - A registration `id` (GSTIN) MUST be 15 characters and pass its check character.
  - Its first two digits are its region.
- **Place of supply**, in order of precedence:
  1. an explicit `place_of_supply`;
  2. the region of the party's `tax_id`;
  3. the party's `region`;
  4. the ledger's registration region.
- **Components:** `cgst`, `sgst`, `utgst`, `igst`, `cess`.
- **Intra-region supply** (place of supply = registration region):
  - Compute the total tax T = round(taxable × rate_bp / 10000).
  - `cgst` = floor(T / 2), and `sgst` (or `utgst` in a union territory without a legislature) = T − `cgst`.
  - Each component's `rate_bp` is `rate_bp / 2`.
  - Splitting the amount rather than the rate guarantees the components sum to T.
- **Inter-region supply:** `igst` = round(taxable × rate_bp / 10000).
- **`cess`**, when the rate has `cess_bp`: round(taxable × cess_bp / 10000), in addition to the above.
- **`supply_class`:** `b2b` (the party has a regular registration), `b2c`, `export-with-tax`, `export-under-bond`, `sez-with-tax`, `sez-without-tax`, `nil-rated`, `exempt`, `non-gst`.
  - `export-under-bond`, `sez-without-tax`, `nil-rated`, `exempt` and `non-gst` carry zero-quantity components.
  - `export-*` and `sez-*` supplies are always inter-region.
- **`reverse_charge: true`:**
  - The supplier's voucher carries the tax record with components but **no** bound output lines.
  - The recipient's purchase voucher posts both the input component (debit) and an equal liability on an account bound to the same component with direction `output` (credit).
- **Credit notes and debit notes** reduce the supply and tax of the original period's figures. They MUST NOT be added to them.

Further regimes are specified as additional annexes, identified by `tax:<regime>`.

### Inventory

Inventory requires `features.inventory`.

**Units** (`unit.create`):

```json
{ "unit_id": "u_nos", "symbol": "Nos", "name": "Numbers", "scale": 0, "tax_uqc": "NOS" }
```

A compound unit is expressed as `{ "unit_id": "u_box", "symbol": "Box", "base": "u_nos", "factor": "12" }` (1 Box = 12 Nos).

**Locations** (`location.create`): `{ "location_id", "name", "under"? }`. The predefined `sys:loc:main` always exists.

**Items** (`item.create`):

```json
{
  "item_id": "itm_widget",
  "name": "Widget A",
  "unit": "u_nos",
  "group": null,
  "tax_basis": "8471",
  "valuation": "weighted-average",
  "opening": [ { "location": "sys:loc:main", "qty": "100", "value": "500000" } ]
}
```

- `valuation` is `weighted-average` (normative default) or `fifo`.
- `opening` is as at `books_begin`.

**Item lines** on vouchers:

```json
{ "item": "itm_widget", "location": "sys:loc:main", "direction": "out", "qty": "10", "rate": "6000", "value": "60000" }
```

- `qty` is in the item unit's scale, and `rate` is per whole unit in atomic currency units.
- `value` = round(qty × rate / 10^scale).
- On a sales or purchase voucher, Σ item `value` for the voucher MUST equal the voucher's lines on accounts under Sales Accounts (or Purchase Accounts) that are flagged `inventory: true` in their account record. That excludes tax, freight or discount lines.

**Stock movements.** Stock effects apply from the voucher date.

- **Inward** (purchase, receipt-note, rejection-in, stock-journal consumption reversals and production outputs) increases quantity and value at the location.
- **Outward** decreases quantity, and decreases value at the **cost** determined by the valuation method, never at the sale value:
  - `weighted-average`: the outward cost is qty × (item value ÷ item quantity) immediately before the movement, over all locations, rounded.
  - `fifo`: the outward cost consumes inward lots in order of date, then chain position.
- **Physical stock** records the counted quantity per item and location. The difference from the computed quantity is an inward or outward movement at the current average cost.
- **Stock journal** lines MUST net to zero value, unless an accounting journal accompanies them.

**Closing stock** for a date is Σ value over all items and locations. Its role in the statements is given in [Computed State](#computed-state).

### Cost Centres

Cost centres require `features.cost_centres`. They form a tree (`under`), optionally grouped by `category`. Allocations on a line apportion that line's quantity. Cost-centre statements are the sum of allocations per centre, by account, over a period.

### Multiple Currencies

Multiple currencies require `features.multi_currency`.

- The ledger's `currency` is the **base currency**. Every line's `quantity` is **always in the base currency**, and all balances, statements and validation use base quantities only.
- An account MAY have a foreign `currency`. Lines on it MUST carry:

  ```json
  { "fx": { "currency": "USD", "quantity": "150000", "rate": { "num": "8350", "den": "100" } } }
  ```

  Here `quantity` is in the foreign currency's atomic units and `rate` is base units per foreign unit. The line's base `quantity` MUST equal round(fx.quantity × rate) after adjusting for the difference in decimals.
- The foreign-currency balance of an account is Σ of `fx.quantity` (signed by side) and is tracked alongside the base balance.
- `currency.rate` entries record reference rates `{ currency, date, rate }` for revaluation. Revaluation is an ordinary `journal` voucher; the protocol never revalues implicitly.

### Authorization

In the books profile, the roles in `participants` (as modified by `member.*` entries) govern who may create each entry type (see the table in [Books entry types](#books-entry-types)).

- Authorization is evaluated **at the entry's position**, using the membership in effect after all confirmed entries before it.
- An entry by a participant without the required role is invalid (`not-authorized`).
- Removing a participant (`member.remove`) invalidates their pending entries that have not yet become final.
- At least one `owner` MUST remain. A `member.*` entry that would leave none is invalid.
- Only an `owner` may grant the `owner` role, revoke it, or remove an owner.
- The keeper cannot be removed, and cannot lose both `owner` and `admin`, while it is the keeper. Rotate the keeper first.
- A `keeper.rotate` MUST name a current participant holding `owner` or `admin`, other than the current keeper. One not created by the current keeper needs a majority of owners and admins (see [Keeper rotation](#keeper-rotation)).

**Sharing a books ledger.** Adding a participant takes two steps:

1. An `admin` or `owner` creates a `member.add` entry, and it becomes confirmed.
2. An `admin` or `owner` then sends the new participant a `create` message. It carries the ledger's descriptor, unchanged from creation, and an `invite` object identifying the invitee and the confirmed `member.add` entry. It is followed by the chain, via `sync-response` or a join from a checkpoint.

The invitee stores the ledger as `proposed` and verifies the chain it receives. It transitions the ledger to `active` only once that chain contains a confirmed `member.add` naming the invitee's DID. An invitation by itself grants nothing. Removing a participant requires no message to them. The transport SHOULD stop delivering to them (for example, by removing them from the group and re-keying).

**External authorization.** A books ledger MAY delegate authorization to an external capability system.
- The `create` then carries `"authorization": { "mode": "external", "scheme": "<URI identifying the scheme>" }` in the descriptor, and entries carry `authz_ref`: an opaque, signed reference to the authorization state (for example a policy version) under which the creator acts.
- The keeper MUST evaluate `authz_ref` under the named scheme before countersigning. Other participants SHOULD verify it when they can.
- A scheme MUST prevent replay of a superseded grant, for example by requiring that `authz_ref` identify a policy version no older than the latest revocation affecting the creator.

### Computed State

The following definitions are normative. Every conforming agent computes identical results from the same set of confirmed entries.

**Effective vouchers.** A voucher is effective when its current version (see [Amendments and Cancellation](#amendments-and-cancellation)):
- is carried by a `confirmed` entry;
- is not cancelled;
- is not `flags.optional`;
- has a base type that posts to accounts.

**Postings.** Each line of an effective voucher is a posting of `+quantity` (`dr`) or `−quantity` (`cr`) to its account, dated on the voucher `date`. A `reversing-journal` additionally contributes the negation of every posting, dated `reverse_on`.

**Account balance at date D** (inclusive) = the opening (`+` for `dr`, `−` for `cr`) + Σ postings dated ≤ D. A positive balance is a debit balance, and a negative balance is a credit balance. **The balance at the start of any period is always computed from every posting before that period.** It is never taken from the opening field alone.

**Group balance** = Σ balances of all accounts in the group's subtree.

**Trial balance at D:** every account's balance at D.
- Σ debit balances − Σ credit balances = Σ opening balances.
- If the openings do not net to zero, the difference is reported as a separate "difference in opening balances" line. Vouchers can never introduce a difference, because every voucher balances.

**Profit for the period [F, T]:**
- Let `I` = −Σ postings dated in [F, T] to accounts whose nature is `income`.
- Let `E` = Σ postings dated in [F, T] to accounts whose nature is `expenses`.
- Let `S_open` and `S_close` be the closing stock values at F − 1 day and at T (both 0 without inventory, or when stock is carried in accounts instead).
- **Gross profit** = `I_gp` − `E_gp` + `S_close` − `S_open`, where `_gp` restricts to groups with `affects_gross_profit`.
- **Net profit** = `I` − `E` + `S_close` − `S_open`.

**Balance sheet at D:**
- **Assets** = the balances of accounts whose nature is `assets` + closing stock at D.
- **Liabilities and capital** = the negated balances of accounts whose nature is `liabilities`.
- **Profit & Loss A/c** = the negated opening of `sys:acc:profit-loss` + net profit for [`books_begin`, D].
- It holds that **Assets = Liabilities and capital + Profit & Loss A/c**. Agents MUST treat a violation as a fatal integrity error.

**Bills.**
- The outstanding quantity of a bill = its `new` (or `advance`) quantity − Σ `against` allocations to it, over effective vouchers.
- For a bill-wise account, Σ outstanding bills + Σ `on-account` allocations = the account balance.
- The age of a bill at D is D − `due`, in days.

**Stock** follows [Inventory](#inventory).

### Checkpoints

A `checkpoint` entry records a digest of the ledger state, so that large ledgers can be joined and verified without replaying the whole chain.

```json
{
  "through_seq": 48213,
  "through_hash": "base64url(chain_hash at through_seq)",
  "as_of": "2027-03-31",
  "state_digest": "base64url(...)",
  "state": { "contentref": "…" },
  "signature": "<keeper DID-JWS over \"checkpoint:\" + state_digest>"
}
```

- **`state_digest`** = SHA-256 over the JCS canonicalization of:

  ```json
  {
    "through_seq": 48213,
    "through_hash": "…",
    "masters": "<SHA-256 over JCS of all current master records, keyed by identifier>",
    "accounts": { "<account_id>": "<signed balance>" },
    "bills": { "<account_id>|<ref>": "<signed outstanding>" },
    "series": { "<series key>": "<next counter>" },
    "stock": { "<item_id>|<location_id>": { "qty": "<signed>", "value": "<signed>" } },
    "fx": { "<account_id>": "<signed foreign balance>" },
    "lock": "<effective lock date or null>"
  }
  ```

  Keys that do not apply are omitted. Balances are totals over all positions ≤ `through_seq`, regardless of date.
- `state` MAY reference the full state object (for example through Vaults 1.0) so that a joining agent can load it without replaying.
- Any agent holding the chain MUST be able to recompute `state_digest` and verify it. A mismatch is `problem-report(checkpoint-invalid)`.
- Keepers SHOULD create a checkpoint at the end of every fiscal year and every 10,000 entries.

---

## Basic Walkthrough

### Expense profile

1. **Alice** sends `create` to **Bob** proposing a shared ledger for apartment expenses in USD.
2. **Bob** sends `accept`. The ledger is now `active`.
3. **Alice** pays for groceries ($35.00). She sends an `entry` message with `type: expense`, `paid_by: alice`, `amount: 3500` and `split: equal`, and signs the entry.
4. **Bob** receives the entry, verifies Alice's signature (over `entry_hash`) and the hash chain, and sends `ack` countersigning its `chain_hash`. The entry is now `confirmed`.
5. **Bob** pays for internet ($60.00) and sends an entry. Alice acks it.
6. After several entries, Alice checks the balance. She owes Bob $12.50 net.
7. **Alice** sends `settle` referencing the net balance of $12.50. This triggers a Payments 1.0 `handshake-request` with `pthid` linking to the ledger thread.
8. Alice pays via the Payments flow. On receiving `confirm(settled)`, Bob sends `settle-confirm` back to the ledger thread.
9. A settlement entry is appended to the ledger, zeroing out the balance.
10. Months later, they send `close` to archive the ledger.

### Books profile

1. The **Owner** sends `create` for a books ledger:
   - `finality: keeper`, with the Owner as keeper;
   - base currency INR;
   - fiscal year starting `04-01`;
   - tax regime `in-gst`, with the registration in region `27`.

   The predefined groups, accounts and voucher types exist implicitly.
2. The Owner adds the **Accountant** (`member.add`, role `poster`) and the **CFO** (`approver`, `admin`), and posts `account.create` entries for bank, parties, sales and tax accounts. The keeper (the Owner) countersigns each one.
3. The Accountant enters a sales invoice to Acme (region `27`, so intra-region):
   - taxable 1,000.00 at 18%, giving CGST 90.00 and SGST 90.00;
   - a bill `INV-0042` due in 30 days.

   The `voucher.post` entry is `pending`, and its number is shown as provisional.
4. The keeper verifies the entry (balanced, accounts valid, tax consistent, period open, Accountant authorized) and sends `ack`. The entry is `confirmed`, and every agent assigns it number `SAL/0001`.
5. The Accountant records a large vendor payment. The approval policy requires one approval, so the CFO sends `approve`, and the keeper then finalises it.
6. Acme pays. A `receipt` voucher allocates `against INV-0042`, and the bill's outstanding becomes zero.
7. A mistake is found in a finalised journal. The Accountant sends `voucher.amend` with `supersedes` set to the journal's current entry. After finality, the old version remains in the chain as history, and only the new version has effect.
8. At year end, the Owner sends `period.lock { through: "2027-03-31" }` and a `checkpoint`. New participants later join from that checkpoint.

---

## Settlement Flow (Payments 1.0 Integration)

This section applies to the expense profile.

Settlement bridges the Ledger protocol to the Payments protocol:

```
Ledger: settle (proposer -> all participants)
  |
  +--> for each line of settlement_plan:
       Payments: handshake-request (pthid = ledger thid, terms.request_id = settle id)
       Payments: handshake-accept
       Payments: receipt (off-rail payment made)
       Payments: confirm(settled)
  |
Ledger: settle-confirm (creditor of that line -> participants, references session_id + tx_ref)
  |
Ledger: settlement entry appended for that line
  |
All lines confirmed or cancelled -> ledger returns to ACTIVE
```

**Correlation fields:**
- The Payments `handshake-request` MUST include `pthid` set to the ledger `thid` for thread correlation.
- The Payments `terms.request_id` SHOULD reference the `settle` message `id`.
- The `settle-confirm` MUST include the Payments `session_id` and `tx_ref` as proof.

**Multi-line tracking:**
- Each line of the settlement plan is confirmed independently by its own `settle-confirm`.
- The ledger remains `settling` until every line has a confirmed settlement entry, or the remaining lines are cancelled with `settle-cancel`.

**Partial settlement:**
- A `settle` MAY set `partial: true`, with a plan for less than the full balances.
- Each plan line MUST move value from a participant with a negative balance to one with a positive balance, and MUST NOT exceed either balance in magnitude.
- The remaining balance persists in the ledger.

**Expiry:** A settlement with lines still unconfirmed after `rules.settle_ttl_hours` MAY be cancelled by any participant named in the plan.

A books ledger records payments as `payment` or `receipt` vouchers. It MAY reference a Payments session in the voucher's `attachments`.

---

## Group Settlement Optimization

For expense ledgers with 3+ participants, direct pairwise settlement may be inefficient. The protocol supports **simplified debts**:

1. Compute the net balance for each participant.
2. Separate the participants into creditors (positive balance) and debtors (negative balance).
3. Match the largest debtor to the largest creditor, and settle the minimum of both amounts. Break ties by ascending DID.
4. Repeat until all balances are zero.

This minimizes the number of Payments flows needed. The `settle` message includes a `settlement_plan` showing all transfers:

```json
{
  "settlement_plan": [
    { "from": "did:peer:charlie", "to": "did:peer:alice", "quantity": "5000" },
    { "from": "did:peer:charlie", "to": "did:peer:bob", "quantity": "2000" }
  ]
}
```

Each line in the plan triggers a separate Payments 1.0 flow.

---

## Concurrent Appends

Two participants can create entries at the same time, both proposing the same `seq` with the same `prev_hash`. This is not an offline-only edge case: it can happen whenever more than one participant is active. Because creator signatures cover content only (see [Hashing](#hashing)), an entry can be re-ordered without a new round trip to its creator.

**Canonical ordering rule (normative).**

The chain has a *final region* (entries whose position is final; see [Finality](#finality)) and a *pending region*. Pending entries are canonically ordered by ascending `(timestamp, entry_hash)`, comparing `timestamp` numerically and then `entry_hash` by the byte order of the base64url string. Both fields are inside the signed content and therefore immutable. The ordering is thus fully determined by the *set* of entries an agent holds, never by arrival order or prior local re-ordering.

1. On any change to the pending set (a new entry, a sync, a confirmation), re-chain the pending region in canonical order off the head of the final region, recomputing each entry's `seq`, `prev_hash` and `chain_hash`. **Discard every ack whose payload no longer equals its entry's `chain_hash`.**
2. Finalising participants ack entries at their canonical position. The `ack` countersignature is over `chain_hash`, so it commits to the placement.
3. Two entries proposing the same `seq` is the common case of this rule. The one that sorts first takes the contested position, and the other lands immediately after it.
4. An entry is never placed before a final entry, whatever its timestamp.

Every agent applies this rule locally and deterministically. All agents that have seen the same set of entries converge on the same chain with no extra messages. An entry's placement is provisional until it is final, and only final entries count toward balance, so re-chaining pending entries never changes an agreed balance.

In group ledgers, the creator of an entry sends it to all participants. The finalising participants (all of them, or the keeper) ack it. Collected `ack_signatures` SHOULD be redistributed (for example via `sync-response`) so that all members converge on entry status. The canonical ordering rule applies unchanged.

If two agents hold **final** entries at the same position with different `chain_hash` values, the chain has truly diverged. This is possible only through misbehaviour or an implementation error. Respond with `problem-report(chain-diverged)` and reconcile manually.

---

## Sync Protocol

For offline tolerance, agents can request missing entries.

1. Agent A comes online and sends `sync-request` with the last sequence of its final region (`last_seq`) and its `chain_hash` (`last_hash`).
2. Agent B verifies `last_hash` against its own chain.
   - It responds with entries with `seq > last_seq`, at most `limit` per response, setting `more: true` when further entries remain.
   - Agent A continues with a new `sync-request` from the last received sequence.
3. Agent A verifies hash chain continuity, the signatures on every entry, and every relayed ack and approval, and then processes the entries.
4. If both agents created entries while apart, both exchange their pending entries and apply the [Concurrent Appends](#concurrent-appends) rule to merge them into a single chain. Because creator signatures cover content only, re-chaining requires no re-signing by the creator. Each entry's final placement is then established through the normal finality flow.

**Joining from a checkpoint (books).**
- An agent without history sends `sync-request` with `from_checkpoint: true`.
- The responder returns the latest confirmed `checkpoint` entry (with its referenced state when available), followed by the entries after `through_seq`.
- The joining agent verifies the keeper's checkpoint signature and the chain continuity from `through_hash`, and MAY request older history later, verifying backwards to the checkpoint.

Responders SHOULD keep each response within the transport's message size limits and MUST honour `limit` when it is given.

**Published state (books).** A keeper MAY publish the ledger's finalised region with a `state` message, for readers who are not participants, such as someone given a read-only link by the ledger's transport. See [state](#state). A reader verifies it completely and holds the result as a read-only copy. It never posts, never sees pending entries, and replaces its copy only with a later published head.

---

## Interoperation Between Ledgers

### Recording expense entries in books
- A participant with both an expense ledger and a books ledger MAY record a confirmed expense or settlement entry in the books with an `import.expense` entry. Its voucher reflects the participant's side of the entry. For example: the own share goes to an expense account, and the rest to a receivable from or payable to the counterparty's account.
- `source` carries the expense entry's `ledger_id`, `entry_id`, `entry_hash` and `chain_hash`, so the provenance is verifiable by anyone holding the expense ledger.
- An `import.expense` for the same `source.entry_id` MUST NOT be confirmed twice in one books ledger.

### Balance confirmation
Two parties that keep **separate** books routinely confirm the balance between them (a customer and a supplier, for example). `confirm-balance-request` and `confirm-balance-response` carry a signed statement of the account as seen by each side. That lets them agree the balance or identify the differing vouchers without sharing their ledgers.

---

## Security

- **Hash chain integrity.** Each entry's `prev_hash` is the previous entry's `chain_hash`, which in turn binds that entry's content (`entry_hash`) to its position (`seq`, `prev_hash`). Any party can detect modification of historical entries by recomputing the chain.
- **Signatures and finality.**
  - In `all-participants` mode, no single party can fabricate confirmed entries.
  - In `keeper` mode, a creator cannot finalise without the keeper, and the keeper cannot finalise content it did not receive from an authorized creator. Keeper equivocation is cryptographically provable.
  - In `solo` mode, these guarantees are waived; use it only for a single writer.
- **Maker-checker.** Approvals are separate signatures by separate parties, and they are part of the confirmed record.
- **Authorization at position.** Permission is evaluated against the membership in effect at the entry's position, so a revoked participant cannot have new entries finalised.
- **Settlement binding.** Settlement entries reference Payments `session_id` and `tx_ref`. A settlement cannot be recorded without a creditor-signed entry and a payment proof.
- **Replay protection.**
  - `entry_id` uniqueness, content hashing and position binding prevent duplicate processing. Agents MUST reject entries with duplicate `entry_id` values but different content.
  - Signing-domain prefixes prevent cross-use of signatures.
- **Non-repudiation.** Sign-then-encrypt is RECOMMENDED for `entry`, `settle` and `settle-confirm`. Every participant holds signed proof of what was agreed and by whom.
- **Complete edit history.**
  - Nothing confirmed is ever deleted. Corrections are amendments, cancellations, adjustments or reversing vouchers, all retained with their signatures.
  - Periods can be locked against change.
- **Arithmetic safety.** Integer-only arithmetic with overflow checking, and normative rounding, prevent divergence between implementations.
- **Confidentiality.** All messages are DIDComm v2 encrypted. Only participants can see amounts, descriptions, accounts and balances.
- **Entry TTL.**
  - Pending entries auto-void after `entry_ttl_days`.
  - Expiry is judged by each agent's local clock, so the exact moment may differ between agents. This is acceptable because pending entries never count toward balance.
- **Group transports.**
  - When messages are carried over a group-encrypted channel (for example an MLS group), the channel MUST authenticate the sender. The authenticated sender MUST equal `created_by` for `entry` and the signer for `ack`, `approve` and `reject`.
  - Channel membership alone never grants ledger authority. Authority comes from ledger participation and roles.

---

## Privacy

- Ledger data (amounts, descriptions, accounts, parties, balances) is visible only to participants, via DIDComm encryption.
- Settlement uses Payments 1.0 privacy guarantees: coordinates are revealed only in `handshake-request`, and receipts contain only references and hashes.
- Balances and statements are computed locally by each agent. No balance data is broadcast, except in `settle`, `close` and checkpoints, which go only to participants.
- Removed participants retain whatever they received while they were members. Confidentiality of later entries depends on the transport excluding them (for example, by group re-keying).
- Balance confirmation reveals only the one account statement exchanged.
- Storage indexes SHOULD use opaque identifiers only, never amounts, names or descriptions, when the storage layer exposes index metadata unencrypted.
- Optional: store checkpoints and archives in Vaults 1.0 for encrypted backup without exposing data to the vault host.

---

## Message Reference

All messages use the namespace: `https://didcomm.org/ledger/1.0/<message-name>`

| Message | Purpose | Profiles |
|---|---|---|
| `create` | Propose a ledger | both |
| `accept` | Accept or decline a proposal | both |
| `active` | Announce activation of a group ledger | both |
| `entry` | Submit any entry | both |
| `ack` | Countersign an entry's position | both |
| `approve` | Approve an entry's content | books |
| `reject` | Dispute or refuse an entry | both |
| `adjust` | Correct an expense entry | expense |
| `settle` | Propose a settlement | expense |
| `settle-confirm` | Confirm a settlement line was paid | expense |
| `settle-cancel` | Cancel unconfirmed settlement lines | expense |
| `sync-request` | Request entries | both |
| `sync-response` | Return entries | both |
| `state` | Publish the finalised books for readers who are not participants | books |
| `close` | Propose closing | both |
| `close-ack` | Agree or deny closing | both |
| `confirm-balance-request` | Ask a counterparty to confirm a balance | books |
| `confirm-balance-response` | Confirm or dispute it | books |

---

### create

Propose a new ledger.

Message Type URI: `https://didcomm.org/ledger/1.0/create`

```json
{
  "type": "https://didcomm.org/ledger/1.0/create",
  "id": "create-a1b2c3",
  "to": ["did:peer:bob"],
  "from": "did:peer:alice",
  "body": {
    "ledger": {
      "ledger_id": "ldg_7f9a2b...",
      "name": "Apartment Expenses",
      "participants": [
        { "did": "did:peer:alice", "alias": "Alice" },
        { "did": "did:peer:bob", "alias": "Bob" }
      ],
      "currency": {
        "code": "USD",
        "decimals": 2
      },
      "asset": null,
      "rules": {
        "default_split": "equal",
        "require_ack": true,
        "settle_threshold": "10000",
        "entry_ttl_days": 30,
        "auto_settle": false
      },
      "created_at": "2026-01-15T10:00:00Z",
      "created_by": "did:peer:alice"
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger` | LedgerDescriptor | Yes | Full ledger descriptor |
| `invite` | object | No | Books profile, sharing an existing ledger: `{ "did": "<invitee>", "member_entry_id": "<confirmed member.add entry>" }` |

**Processing:**
1. **With `invite`** (books profile only): store the descriptor as `proposed`, request the chain, and activate only as described in [Sharing a books ledger](#authorization). The sender may be any participant; nothing in the invitation is trusted until the chain verifies it.
2. **Without `invite`:** verify that `created_by` equals `from`, that the sender and the receiver are both participants, that there are at least 2 participants (expense profile) or at least 1 (books profile), and that the count does not exceed the receiver's maximum.
3. Verify that the profile, finality mode and tax regime are supported. In `keeper` mode, the initial keeper MUST be an initial participant holding `owner` or `admin`, and a books ledger's creator MUST hold `owner`.
4. Store the descriptor as `proposed`, and respond with `accept` (accepted or declined), or with `problem-report`. A books ledger created with only its creator as participant is `active` immediately.
5. A redelivered `create` for a known `ledger_id` is idempotent.

---

### accept

Accept or decline a ledger proposal.

Message Type URI: `https://didcomm.org/ledger/1.0/accept`

```json
{
  "type": "https://didcomm.org/ledger/1.0/accept",
  "id": "accept-d4e5f6",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "accepted": true
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger being accepted |
| `accepted` | boolean | Yes | `true` to accept; `false` to decline |
| `comment` | string | No | Reason for declining |

**Processing:**
1. **Bilateral ledgers:** on receiving the single `accept` with `accepted: true`, both parties transition the ledger to `active`. An `active` broadcast is unnecessary.
2. **Group ledgers (3+):** the creator collects all `accept` messages, then MUST broadcast `active`. Non-creator participants do not see each other's accepts, and MUST NOT treat the ledger as active until they receive it.
3. **`accepted: false`:** the ledger transitions to `declined` for every participant. The creator SHOULD inform the other participants.

---

### active

Announce that all participants have accepted and the ledger is active. It is required for group ledgers (3+) and unnecessary for bilateral ledgers.

Message Type URI: `https://didcomm.org/ledger/1.0/active`

```json
{
  "type": "https://didcomm.org/ledger/1.0/active",
  "id": "active-h1i2j3",
  "thid": "create-a1b2c3",
  "to": ["did:peer:bob", "did:peer:charlie"],
  "from": "did:peer:alice",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "accepts": [
      { "did": "did:peer:bob", "accept_id": "accept-d4e5f6" },
      { "did": "did:peer:charlie", "accept_id": "accept-k7l8m9" }
    ]
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger being activated |
| `accepts` | array | Yes | One reference per non-creator participant: their `did` and the `id` of their `accept` message |

**Processing:**
1. Verify that the sender is the ledger creator, and that an accept reference exists for every non-creator participant.
2. Transition the ledger to `active`. Entries MAY now be added.

---

### entry

Submit an entry of any type defined by the ledger's profile. Expense-profile settlement entries are created via `settle-confirm`, and expense-profile adjustments via `adjust`. All books-profile entries use `entry`.

Message Type URI: `https://didcomm.org/ledger/1.0/entry`

**Expense profile:**

```json
{
  "type": "https://didcomm.org/ledger/1.0/entry",
  "id": "entry-g7h8i9",
  "thid": "create-a1b2c3",
  "to": ["did:peer:bob"],
  "from": "did:peer:alice",
  "body": {
    "entry": {
      "entry_id": "ent_3c68ca...",
      "ledger_id": "ldg_7f9a2b...",
      "seq": 1,
      "prev_hash": null,
      "type": "expense",
      "created_by": "did:peer:alice",
      "paid_by": "did:peer:alice",
      "amount": {
        "quantity": "3500",
        "display": { "currency": "USD", "value": "35.00" }
      },
      "split": {
        "type": "equal",
        "among": ["did:peer:alice", "did:peer:bob"]
      },
      "description": "Groceries",
      "category": "food",
      "occurred_at": "2026-01-20T18:30:00Z",
      "timestamp": 1737398400000,
      "attachments": [],
      "ref_entry_id": null,
      "signature": "<DID-JWS over entry_hash>",
      "status": "pending",
      "entry_hash": "base64url(...)",
      "chain_hash": "base64url(...)"
    }
  }
}
```

**Books profile:**

```json
{
  "type": "https://didcomm.org/ledger/1.0/entry",
  "id": "entry-p2q3r4",
  "thid": "create-b9c8d7",
  "to": ["did:example:owner", "did:example:cfo", "did:example:auditor"],
  "from": "did:example:accountant",
  "body": {
    "entry": {
      "entry_id": "ent_91d0...",
      "ledger_id": "ldg_b00c5e...",
      "seq": 812,
      "prev_hash": "base64url(...)",
      "type": "voucher.post",
      "created_by": "did:example:accountant",
      "timestamp": 1790150400000,
      "body": {
        "voucher": {
          "voucher_id": "vch_7e1c...",
          "vtype": "sys:vt:receipt",
          "date": "2026-10-20",
          "number": null,
          "party": "acc_acme",
          "narration": "Payment against INV-0042",
          "lines": [
            { "account": "acc_bank_hdfc", "side": "dr", "quantity": "118000" },
            {
              "account": "acc_acme",
              "side": "cr",
              "quantity": "118000",
              "bills": [ { "kind": "against", "ref": "INV-0042", "quantity": "118000" } ]
            }
          ]
        }
      },
      "signature": "<DID-JWS over entry_hash>",
      "status": "pending",
      "entry_hash": "base64url(...)",
      "chain_hash": "base64url(...)"
    }
  }
}
```

**Processing:**
1. Verify that `created_by` equals the message's `from` DID (or the group transport's authenticated sender), and verify `signature` (over `entry_hash`) against `created_by`.
2. Verify that `entry_hash` matches the JCS-canonicalized entry content, and that `type` is defined for the profile.
3. Verify the `timestamp` skew bound.
4. Expense profile:
   - verify split math (`exact` sums to the amount, `percentage` sums to 100, `shares` are positive integers);
   - verify that `paid_by` and all split DIDs are participants.
5. Books profile: verify the [static rules](#books-validation).
6. A redelivered entry with a known `entry_id` and identical `entry_hash` is a no-op. Reject a known `entry_id` with a different `entry_hash` (`duplicate-entry`).
7. Integrate the entry into the pending region, and re-chain by the [Concurrent Appends](#concurrent-appends) rule. Entries arriving as proposals carry no acks.
8. If this agent finalises entries (all-participants mode, or it is the keeper), verify the entry's validity at its position ([positional rules](#books-validation) for books), then send `ack` or `reject`.
9. In `solo` mode, the entry becomes `confirmed` immediately if it is the next entry after the final head.

---

### ack

Countersign an entry at its current position.

Message Type URI: `https://didcomm.org/ledger/1.0/ack`

```json
{
  "type": "https://didcomm.org/ledger/1.0/ack",
  "id": "ack-j1k2l3",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "entry_id": "ent_3c68ca...",
    "ledger_id": "ldg_7f9a2b...",
    "entry_hash": "base64url(...)",
    "chain_hash": "base64url(...)",
    "seq": 1,
    "signature": "<DID-JWS by Bob over chain_hash>"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `entry_id` | string | Yes | The entry being acknowledged |
| `ledger_id` | string | Yes | The parent ledger |
| `entry_hash` | string | Yes | MUST match the entry's content hash (confirms the acker saw the same data) |
| `chain_hash` | string | Yes | The position being confirmed |
| `seq` | number | No | The position's sequence number, for diagnostics |
| `signature` | string | Yes | DID-JWS over `chain_hash` |

**Processing:**
1. Verify that the sender is a finalising participant for this ledger's finality mode, other than the creator (except the keeper in `keeper` mode, who countersigns its own entries).
2. Verify that `entry_hash` matches the stored entry. Verify `signature` against `from` over `chain_hash`.
3. If `chain_hash` does not match the entry's current position (it was re-chained while the ack was in flight), discard the ack and send a `sync-response` carrying the entry at its current position so the participant can re-ack.
4. Add the ack to `ack_signatures`, and advance the [finality frontier](#the-finality-frontier). Entries that become final are `confirmed`.
5. Recompute balances.

---

### approve

Approve an entry's content (books maker-checker).

Message Type URI: `https://didcomm.org/ledger/1.0/approve`

```json
{
  "type": "https://didcomm.org/ledger/1.0/approve",
  "id": "approve-s5t6u7",
  "thid": "create-b9c8d7",
  "to": ["did:example:owner", "did:example:accountant"],
  "from": "did:example:cfo",
  "body": {
    "ledger_id": "ldg_b00c5e...",
    "entry_id": "ent_a07f...",
    "entry_hash": "base64url(...)",
    "signature": "<DID-JWS by CFO over \"approve:\" + entry_hash>"
  }
}
```

**Processing:**
1. Verify that the sender holds `approver` at the entry's current position, is not the entry's creator, and that `entry_hash` matches.
2. Verify `signature`, then add it to the entry's `approvals`.
3. The keeper re-evaluates the entry for finality.

---

### reject

Dispute an entry (expense profile), or refuse it (books profile).

Message Type URI: `https://didcomm.org/ledger/1.0/reject`

```json
{
  "type": "https://didcomm.org/ledger/1.0/reject",
  "id": "reject-m4n5o6",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "entry_id": "ent_3c68ca...",
    "ledger_id": "ldg_7f9a2b...",
    "entry_hash": "base64url(...)",
    "reason": "amount-incorrect",
    "comment": "The groceries were $25, not $35",
    "details": null
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `entry_id` | string | Yes | The entry being disputed or refused |
| `ledger_id` | string | Yes | The parent ledger |
| `entry_hash` | string | No | The content being rejected (RECOMMENDED) |
| `reason` | string | Yes | Machine-readable reason code |
| `comment` | string | No | Human-readable explanation |
| `details` | object | No | Structured detail, for example the offending line index or the expected tax |

**Reason codes (expense profile):**
- `amount-incorrect`: the amount is wrong.
- `split-incorrect`: the split allocation is wrong.
- `not-involved`: the participant was not part of this expense.
- `duplicate`: this expense was already recorded.
- `fraudulent`: the entry is fabricated.

**Reason codes (books profile):**
- `unbalanced`: debits do not equal credits.
- `unknown-reference`: a referenced account, group, voucher type, item or other record does not exist or is retired.
- `line-rule`: the voucher's lines violate its base type's rules.
- `period-locked`: the date is in a locked period, or before `books_begin`.
- `tax-mismatch`: the tax record is inconsistent, or does not match the tax postings.
- `allocation-mismatch`: bill, cost-centre or item values do not match their lines.
- `bill-invalid`: duplicate `new` ref, unknown `against` ref, or over-allocation.
- `numbering-conflict`: a manual number is already used in the series.
- `stale-supersede`: the amendment or cancellation does not supersede the current version.
- `duplicate-name`: a master name or alias is already in use.
- `master-in-use`: a retirement or re-classification conflicts with existing use.
- `not-authorized`: the creator lacks the required role or authorization.
- `approval-missing`: required approvals did not arrive before the TTL.
- `stock-invalid`: an invalid inventory movement, or a stock journal that does not net.
- `unsupported`: the entry uses a feature the ledger does not enable.

**Processing:**
1. **Expense profile:**
   - The entry transitions to `disputed`.
   - It no longer blocks the finality frontier, and it becomes void when a confirmed adjustment references it or its TTL expires.
   - The creator MAY send an `adjust` to correct it, or a new `entry` to replace it.
2. **Books profile, from the keeper:** the entry transitions to `rejected`. The creator MAY submit a corrected entry.
3. **Books profile, from anyone else:** the reject is advisory. The entry's status does not change, and the keeper considers it.
4. A confirmed entry cannot be disputed or rejected. Correct it with an adjustment (expense) or an amendment, cancellation or reversing voucher (books).

---

### adjust

Propose a correction to a previous expense entry (expense profile).

Message Type URI: `https://didcomm.org/ledger/1.0/adjust`

```json
{
  "type": "https://didcomm.org/ledger/1.0/adjust",
  "id": "adjust-p7q8r9",
  "thid": "create-a1b2c3",
  "to": ["did:peer:bob"],
  "from": "did:peer:alice",
  "body": {
    "entry": {
      "entry_id": "ent_adj_9d7e...",
      "ledger_id": "ldg_7f9a2b...",
      "seq": 6,
      "prev_hash": "base64url(...)",
      "type": "adjustment",
      "created_by": "did:peer:alice",
      "paid_by": "did:peer:alice",
      "amount": {
        "quantity": "2500",
        "display": { "currency": "USD", "value": "25.00" }
      },
      "split": {
        "type": "equal",
        "among": ["did:peer:alice", "did:peer:bob"]
      },
      "description": "Groceries (corrected)",
      "category": "food",
      "occurred_at": "2026-01-20T18:30:00Z",
      "timestamp": 1737484800000,
      "ref_entry_id": "ent_3c68ca...",
      "signature": "<DID-JWS over entry_hash>",
      "status": "pending",
      "entry_hash": "base64url(...)",
      "chain_hash": "base64url(...)"
    }
  }
}
```

**Processing:**
1. Verify that `ref_entry_id` points to an existing entry in this ledger that is not already voided.
2. Process the adjustment as a new entry (normal `entry` validation). It requires finalisation like any entry.
3. **When the adjustment becomes `confirmed`**, the referenced entry transitions to `voided`. Until then, the referenced entry keeps its status and its effect on balance. An adjustment that is disputed or voided never voids its target.
4. If several confirmed adjustments reference the same entry, the first one in chain order voids it. Later ones apply as ordinary entries.

---

### settle

Propose settling outstanding balances (expense profile).

Message Type URI: `https://didcomm.org/ledger/1.0/settle`

```json
{
  "type": "https://didcomm.org/ledger/1.0/settle",
  "id": "settle-s1t2u3",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "balance_snapshot": {
      "did:peer:alice": "1250",
      "did:peer:bob": "-1250"
    },
    "settlement_plan": [
      {
        "from": "did:peer:bob",
        "to": "did:peer:alice",
        "quantity": "1250",
        "display": { "currency": "USD", "value": "12.50" }
      }
    ],
    "partial": false,
    "as_of_seq": 12,
    "as_of_hash": "base64url(...)"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger being settled |
| `balance_snapshot` | object | Yes | Net balance per participant, computed from confirmed entries with `seq ≤ as_of_seq` |
| `settlement_plan` | array | Yes | List of transfers |
| `partial` | boolean | Yes | Whether this settles only part of the balances |
| `as_of_seq` | number | Yes | Sequence number the balance was computed from (the head of the final region) |
| `as_of_hash` | string | Yes | `chain_hash` of the entry at `as_of_seq` (integrity check) |

**Processing:**
1. Verify that `as_of_hash` matches the `chain_hash` of the final entry at `as_of_seq`. A mismatch is `chain-diverged`; an entry that is not final yet is `sequence-invalid`.
2. Independently recompute the balances from confirmed entries with `seq ≤ as_of_seq`, and verify that they equal `balance_snapshot` (`balance-mismatch` otherwise).
3. Verify the plan:
   - every `from` has a negative balance and every `to` a positive one;
   - each participant's net flow in the plan does not exceed its balance in magnitude;
   - if `partial` is `false`, each participant's net flow equals the negation of its balance, so that the plan settles the ledger to zero (`settlement-plan-invalid` otherwise).
4. For each line in `settlement_plan`, the debtor initiates a Payments 1.0 `handshake-request` with `pthid` set to the ledger `thid`.
5. Transition the ledger to `settling`, recording each plan line as unconfirmed.

---

### settle-confirm

Confirm that the payment for one settlement line has been received (expense profile).

Message Type URI: `https://didcomm.org/ledger/1.0/settle-confirm`

```json
{
  "type": "https://didcomm.org/ledger/1.0/settle-confirm",
  "id": "sconf-v4w5x6",
  "thid": "create-a1b2c3",
  "to": ["did:peer:bob"],
  "from": "did:peer:alice",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "settle_id": "settle-s1t2u3",
    "line": 0,
    "payment_proof": {
      "session_id": "ps_4a2c...",
      "tx_ref": "0xTRANSACTION_HASH",
      "status": "settled"
    },
    "settlement_entry": {
      "entry_id": "ent_stl_5e6f...",
      "ledger_id": "ldg_7f9a2b...",
      "seq": 13,
      "prev_hash": "base64url(...)",
      "type": "settlement",
      "created_by": "did:peer:alice",
      "paid_by": "did:peer:bob",
      "amount": {
        "quantity": "1250",
        "display": { "currency": "USD", "value": "12.50" }
      },
      "split": {
        "type": "exact",
        "amounts": {
          "did:peer:alice": "1250"
        }
      },
      "description": "Settlement",
      "timestamp": 1737571200000,
      "ref_entry_id": null,
      "signature": "<DID-JWS over entry_hash>",
      "status": "pending",
      "entry_hash": "base64url(...)",
      "chain_hash": "base64url(...)"
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger |
| `settle_id` | string | Yes | References the `settle` message `id` |
| `line` | number | Yes | Zero-based index of the plan line being confirmed |
| `payment_proof` | object | Yes | Payments session ID, transaction reference and status |
| `settlement_entry` | Entry | Yes | Settlement entry to append, created and signed by the creditor (`to` of the line) |

**Processing:**
1. Verify that `settle_id` references the pending settlement, and that `line` is an unconfirmed line whose `to` is the sender.
2. Verify that the settlement entry has `paid_by` = the line's `from`, `amount.quantity` = the line's `quantity`, and an `exact` split allocating the full amount to the sender.
3. Verify that `payment_proof.session_id` corresponds to a completed Payments 1.0 flow, and that its amount matches.
4. Append the settlement entry. It is finalised through the normal flow.
5. Mark the line confirmed. When every line is confirmed or cancelled, transition the ledger back to `active`.
6. Recompute balances.

---

### settle-cancel

Cancel the unconfirmed lines of a pending settlement (expense profile).

Message Type URI: `https://didcomm.org/ledger/1.0/settle-cancel`

```json
{
  "type": "https://didcomm.org/ledger/1.0/settle-cancel",
  "id": "scancel-a9b8c7",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "settle_id": "settle-s1t2u3",
    "lines": [1],
    "reason": "expired"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger |
| `settle_id` | string | Yes | The pending settlement |
| `lines` | array | No | Line indexes to cancel; absent means every unconfirmed line |
| `reason` | string | Yes | `withdrawn`, `expired`, `payment-failed` or `other` |

**Processing:**
1. The sender MUST be the settlement proposer, or a party named in a line being cancelled.
2. The reason `expired` is valid only after `rules.settle_ttl_hours`.
3. Confirmed lines are unaffected. When no unconfirmed lines remain, the ledger returns to `active`.

---

### sync-request

Request entries for reconciliation.

Message Type URI: `https://didcomm.org/ledger/1.0/sync-request`

```json
{
  "type": "https://didcomm.org/ledger/1.0/sync-request",
  "id": "sync-y7z8a9",
  "thid": "create-a1b2c3",
  "to": ["did:peer:bob"],
  "from": "did:peer:alice",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "last_seq": 8,
    "last_hash": "base64url(...)",
    "limit": 500,
    "from_checkpoint": false
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger to sync |
| `last_seq` | number | Yes | Last final sequence number the requester holds (`0` = none) |
| `last_hash` | string | Yes | `chain_hash` of the entry at `last_seq` (`null` when `last_seq` is `0`) |
| `limit` | number | No | Maximum entries per response |
| `after_seq` | number | No | Continuation of a paged sync: return entries after this sequence, keeping the same anchor |
| `from_checkpoint` | boolean | No | Books: start from the latest checkpoint rather than `last_seq` |

---

### sync-response

Return entries.

Message Type URI: `https://didcomm.org/ledger/1.0/sync-response`

```json
{
  "type": "https://didcomm.org/ledger/1.0/sync-response",
  "id": "syncr-b1c2d3",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "from_seq": 9,
    "entries": [
      { "...": "entry at seq 9" },
      { "...": "entry at seq 10" }
    ],
    "checkpoint": null,
    "current_seq": 10,
    "current_hash": "base64url(...)",
    "final_seq": 10,
    "more": false
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger |
| `from_seq` | number | Yes | First sequence in the response |
| `entries` | array | Yes | Ordered entries with signatures, `ack_signatures` and `approvals` |
| `checkpoint` | Entry | No | The checkpoint entry, when `from_checkpoint` was requested |
| `current_seq` | number | Yes | Responder's latest sequence |
| `current_hash` | string | Yes | `chain_hash` at `current_seq` |
| `final_seq` | number | No | Responder's final-region head |
| `more` | boolean | No | `true` when further entries remain beyond this response |

**Processing:**
1. The responder verifies `last_hash` to confirm shared history up to `last_seq`. If the hashes diverge on **final** entries, it responds with `problem-report(chain-diverged)` and manual reconciliation is needed. Conflicts among `pending` entries are not divergence; they merge by the [Concurrent Appends](#concurrent-appends) rule.
2. The requester validates hash chain continuity, every creator signature, and every relayed ack and approval. It keeps only acks that verify over the entry's position after merging.
3. The requester stores each entry, and adopts terminal statuses it can verify: `voided` by a confirmed adjustment, `disputed` or `rejected` by a signed `reject`.
4. If `more` is `true`, the requester continues with a new `sync-request` carrying the same anchor and `after_seq` set to the last sequence received.

---

### state

Publish the books' finalised region, signed by the keeper, for readers who are not participants.

Message Type URI: `https://didcomm.org/ledger/1.0/state`

```json
{
  "type": "https://didcomm.org/ledger/1.0/state",
  "id": "state-c3d4e5",
  "thid": "create-a1b2c3",
  "to": [],
  "from": "did:example:keeper",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "ledger": { "...": "the LedgerDescriptor" },
    "entries": [
      { "...": "entry at seq 1" },
      { "...": "entry at seq 12" }
    ],
    "final_seq": 12,
    "final_hash": "base64url(...)",
    "descriptor_hash": "base64url(SHA-256(JCS(ledger)))",
    "published_at": 1790000000000,
    "signature": "<DID-JWS>"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger |
| `ledger` | LedgerDescriptor | Yes | The descriptor, unchanged from creation |
| `entries` | array | Yes | Every entry from `seq` 1 through `final_seq`, with creator signatures, `ack_signatures` and `approvals` |
| `final_seq` | number | Yes | The finalised head being published |
| `final_hash` | string | Yes | `chain_hash` at `final_seq` |
| `descriptor_hash` | string | Yes | Base64url SHA-256 of the JCS-canonical `ledger` |
| `published_at` | number | No | When it was published (milliseconds) |
| `signature` | string | Yes | The keeper's DID-JWS over `state:<ledger_id>:<descriptor_hash>:<final_seq>:<final_hash>` |

`to` MAY be empty: the message is meant for every reader of the transport that carries it. Readers still verify it in full.

**Processing:**
1. A participant already holding the ledger ignores the message.
2. The reader recomputes `descriptor_hash` from `ledger` and verifies `signature` with `from`'s key.
3. The reader validates hash-chain continuity from `seq` 1, every creator signature, and every ack and approval, keeping only acks that verify over the entry's own position.
4. The reader recomputes every entry's status from those signatures with the finality rules, never from statuses in the message. The recomputed final head MUST be `final_seq` with `final_hash`, and `from` MUST be the keeper in effect at that head. Otherwise the message is refused.
5. The reader stores the result as a read-only copy, replacing an earlier copy only when `final_seq` is greater.

The keeper SHOULD publish again whenever the final head advances, and MAY batch publications. A published state reveals the finalised books to anyone who can read it, so publishing is a sharing decision made through the transport's access controls.

---

### close

Propose closing the ledger.

Message Type URI: `https://didcomm.org/ledger/1.0/close`

```json
{
  "type": "https://didcomm.org/ledger/1.0/close",
  "id": "close-e4f5g6",
  "thid": "create-a1b2c3",
  "to": ["did:peer:bob"],
  "from": "did:peer:alice",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "reason": "no-longer-needed",
    "final_balance": {
      "did:peer:alice": "0",
      "did:peer:bob": "0"
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger to close |
| `reason` | string | Yes | Reason for closing |
| `final_balance` | object | Yes | Expense profile: the balances at the time of the close request. Books profile: `{}`. |

**Processing:**
1. **Expense profile, all balances zero:** any participant can close unilaterally.
2. **Expense profile, balances non-zero:** ALL other participants must respond with `close-ack` (`accepted: true`). This signals agreement to waive the outstanding balance or to settle outside the protocol.
3. **Books profile:** only an `owner` may propose closing, and every other `owner` MUST agree with `close-ack`. A closed books ledger remains readable in full.
4. Transition the ledger to `closed`. No further entries are accepted.
5. If any required participant responds with `close-ack` (`accepted: false`), the close is denied and the ledger remains `active`.

---

### close-ack

Confirm or deny a close proposal.

Message Type URI: `https://didcomm.org/ledger/1.0/close-ack`

```json
{
  "type": "https://didcomm.org/ledger/1.0/close-ack",
  "id": "clack-h7i8j9",
  "thid": "create-a1b2c3",
  "to": ["did:peer:alice"],
  "from": "did:peer:bob",
  "body": {
    "ledger_id": "ldg_7f9a2b...",
    "close_id": "close-e4f5g6",
    "accepted": true,
    "comment": null
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ledger_id` | string | Yes | The ledger |
| `close_id` | string | Yes | References the `close` message `id` |
| `accepted` | boolean | Yes | `true` to agree to close; `false` to deny |
| `comment` | string | No | Human-readable explanation (for example, why the close is denied) |

**Processing:**
1. Verify that `close_id` references a pending `close` proposal for this ledger.
2. When every required participant has responded `accepted: true`, transition the ledger to `closed`.
3. On any `accepted: false`, the close is denied and the ledger remains `active`.

---

### confirm-balance-request

Ask a counterparty to confirm the balance of the account kept for them (books profile). The two parties keep **separate** ledgers.

Message Type URI: `https://didcomm.org/ledger/1.0/confirm-balance-request`

```json
{
  "type": "https://didcomm.org/ledger/1.0/confirm-balance-request",
  "id": "cbr-1a2b3c",
  "to": ["did:example:acme"],
  "from": "did:example:owner",
  "body": {
    "as_of": "2027-03-31",
    "currency": { "code": "INR", "decimals": 2 },
    "balance": "-4500000",
    "statement": [
      { "date": "2026-09-23", "number": "SAL/0001", "reference": "INV-0042", "dr": "118000", "cr": "0" },
      { "date": "2026-10-20", "number": "RCT/0007", "reference": "INV-0042", "dr": "0", "cr": "118000" }
    ],
    "statement_hash": "base64url(SHA-256 over JCS of statement)",
    "signature": "<DID-JWS over \"confirm-balance:\" + statement_hash>"
  }
}
```

- `balance` is signed from the **requester's** perspective: positive means the counterparty owes the requester.
- `statement` MAY be omitted to confirm the balance only.

---

### confirm-balance-response

Confirm or dispute the balance.

Message Type URI: `https://didcomm.org/ledger/1.0/confirm-balance-response`

```json
{
  "type": "https://didcomm.org/ledger/1.0/confirm-balance-response",
  "id": "cbs-4d5e6f",
  "thid": "cbr-1a2b3c",
  "to": ["did:example:owner"],
  "from": "did:example:acme",
  "body": {
    "as_of": "2027-03-31",
    "agreed": false,
    "their_balance": "4380000",
    "differences": [
      { "reference": "DN-0003", "date": "2027-03-30", "quantity": "120000", "note": "Debit note not in your statement" }
    ],
    "statement_hash": "base64url(...)",
    "signature": "<DID-JWS over \"confirm-balance:\" + statement_hash + \":\" + agreed>"
  }
}
```

- `their_balance` is signed from the **responder's** perspective. An agreed balance is the exact negation of the requester's `balance`.
- `differences` lists the items the responder holds that are absent from or different in the request.
- Both signed messages together form a verifiable balance confirmation.

---

## Validation Rules

- **Hash chain.** Agents MUST verify on every entry that `chain_hash` matches `{ entry_hash, prev_hash, seq }`, and that `prev_hash` equals the previous entry's `chain_hash`. Reject entries that break the chain.
- **Signature verification.** Agents MUST verify `signature` (over `entry_hash`) against `created_by` before processing any entry. They MUST verify acks (over `chain_hash`), approvals and checkpoints before counting them.
- **Ack validity.** An ack counts only while it verifies over its entry's current `chain_hash`.
- **Split math.** For `exact` splits, amounts MUST sum to `amount.quantity`. For `percentage`, values MUST sum to `100`. For `shares`, all values MUST be positive integers.
- **Deterministic splits.** Fractional allocations MUST follow the Deterministic Rounding rule, so that every agent computes bit-identical per-participant amounts.
- **Double entry.** Every posting voucher MUST balance exactly. Agents MUST reject vouchers that do not.
- **Books validity.** Every books entry MUST satisfy the [static and positional rules](#books-validation) at its position.
- **Integer arithmetic.** All computation MUST use integer or rational arithmetic with the normative rounding rules. Floating point MUST NOT be used.
- **Sequence monotonicity.**
  - `seq` MUST be strictly increasing among final entries.
  - A pending entry proposing an already-proposed `seq` is not rejected; it is placed by the canonical ordering rule.
  - Reject only entries whose position conflicts with a **final** entry.
- **Balance integrity.** On `settle`, the receiver MUST independently recompute the balances from confirmed entries up to `as_of_seq`, and verify the snapshot and the plan.
- **Settlement proof.** `settle-confirm` MUST reference a valid Payments 1.0 `session_id`. Agents SHOULD verify that the payment amount matches.
- **Participant membership.** Only participants can send entries, acks, approvals and rejects. Books entries additionally require the role for their type at their position.
- **Idempotency.** Duplicate `entry_id` values with different content MUST be rejected. Identical redeliveries are no-ops.
- **Timestamp skew.** Entries timestamped more than 300 seconds in the future MUST be rejected.
- **TTL enforcement.** Entries in `pending` or `disputed` state longer than `entry_ttl_days` SHOULD be auto-voided.
- **Statement integrity.** An agent that computes a trial balance or balance sheet that does not balance MUST treat this as an integrity failure and stop accepting entries.

---

## Errors (Problem-Report codes)

Use a standard DIDComm problem-report with these codes:

- `ledger-not-found`: referenced ledger does not exist.
- `ledger-not-active`: the ledger is `proposed` or `declined` and does not accept this operation.
- `ledger-closed`: the ledger is closed; no further entries are accepted.
- `entry-not-found`: referenced entry does not exist.
- `entry-type-invalid`: the entry type is not defined for the ledger's profile.
- `chain-broken`: `prev_hash` does not match the expected value.
- `chain-diverged`: sync detected incompatible final history, or keeper equivocation (evidence attached).
- `signature-invalid`: an entry, ack, approval or checkpoint signature failed verification.
- `split-invalid`: split amounts or percentages do not sum correctly.
- `sequence-invalid`: the entry's `seq` conflicts with a final entry's position, or a referenced position is not final.
- `balance-mismatch`: the settlement `balance_snapshot` does not match the computed balance.
- `settlement-plan-invalid`: the settlement plan does not net to the snapshot.
- `settlement-in-progress`: cannot perform this operation while settling.
- `settlement-not-found`: the referenced settlement or line does not exist or is already resolved.
- `not-participant`: the sender is not a participant of this ledger.
- `not-authorized`: the sender lacks the role or authorization for this operation.
- `duplicate-entry`: an entry with this `entry_id` already exists with different content.
- `entry-expired`: the entry TTL has elapsed.
- `timestamp-invalid`: the entry timestamp is outside the permitted skew.
- `voucher-invalid`: a books entry violates a validation rule (with `reason` set to a books reject reason).
- `checkpoint-invalid`: the checkpoint digest or signature does not verify.
- `profile-unsupported`, `finality-unsupported`, `tax-regime-unsupported`: the receiver does not support the requested option.

---

## Storage (Suggested Records)

- **LedgerRecord:**
  - `ledger_id`, `name`, `profile`, `finality`, `participants[]`, `currency`, `rules`, `books`, `status`, `created_at`;
  - `final_seq`, `final_hash`, `current_seq`, `current_hash`;
  - pending settlement (lines and status), pending close.
- **EntryRecord:** the full entry as defined above, including `ack_signatures`, `approvals` and `status`.
- **BalanceCache:** `ledger_id`, participant or account, `balance`, `through_seq`. This is an optimization; it MUST be recomputable from entries.
- **BooksIndex:**
  - per-account postings by date;
  - voucher current-version map;
  - open bills;
  - numbering counters;
  - stock positions;
  - effective lock date.

  This is an optimization; it MUST be recomputable from entries, and SHOULD carry the `through_seq` and `chain_hash` it reflects so that a stale index is detected.

When the storage layer exposes index metadata unencrypted, indexes and tags SHOULD hold only opaque identifiers.

---

## Implementations

Name / Link | Implementation Notes
--- | ---
Ajna Browser | Reference implementation

---

## Endnotes

### Future Considerations

- Recurring entry and voucher templates (for example monthly rent).
- Additional tax regime annexes (VAT, sales tax) and withholding-tax components.
- Payroll as a separate, composing protocol.
- Budgets and variance reporting.
- Bank statement import and reconciliation markers.
- Export to standard accounting and reporting formats (CSV, OFX, XBRL).
- Ledger merging (combining bilateral expense ledgers into a group ledger).
- Consolidation of multiple books ledgers.
- Mediator-assisted sync for always-offline agents.
- Verifiable credential receipts for settled amounts and confirmed balances.
- AI-assisted categorization, account suggestion and anomaly flags.
