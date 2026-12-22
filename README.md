# Payment Reconciliation Engine

Automated reconciliation system that compares internal ledger transactions against card provider records, detects missing refunds, and resolves false mismatches.

## Problem

Fintech platforms that issue virtual cards deal with transaction data from multiple sources: internal ledger, card provider webhooks, and batch sync jobs. Discrepancies are inevitable — webhook duplicates, delayed refunds, timezone mismatches, and rounding differences all create noise that buries real problems.

Manual reconciliation doesn't scale: a team reviewing hundreds of transactions daily will miss edge cases.

## Solution

This engine automates the full reconciliation lifecycle:

```
Ledger Transactions ──┐
                      ├──▶ Matching Engine ──▶ Discrepancy Report ──▶ Auto-Resolution
Provider Records ─────┘
```

### What it catches

| Issue | Detection Method |
|---|---|
| Missing refunds | Unmatched provider credits with no ledger counterpart |
| Duplicate charges | Same provider reference appearing in both webhook and sync |
| Amount mismatches | Tolerance-based comparison (configurable, default ±$0.01) |
| Timezone shifts | Normalizes all timestamps to UTC before matching |
| Currency rounding | Applies bank rounding rules per currency pair |

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Transaction     │────▶│  Matching        │────▶│  Discrepancy    │
│  Loader          │     │  Engine          │     │  Classifier     │
│  (ledger + API)  │     │  (fuzzy + exact) │     │  (rule-based)   │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                           │
                        ┌──────────────────┐     ┌────────▼────────┐
                        │  Report          │◀────│  Auto-Resolver  │
                        │  Generator       │     │  (refund/flag)  │
                        └──────────────────┘     └─────────────────┘
```

## Tech Stack

- **Runtime:** Node.js 20, TypeScript 5
- **Database:** PostgreSQL 16 (with advisory locks for concurrent runs)
- **Scheduling:** n8n / cron
- **Card provider:** Abstracted behind an adapter interface
- **Testing:** Vitest, test fixtures with realistic transaction patterns

## Project Structure

```
├── src/
│   ├── loader/
│   │   ├── ledger-loader.ts         # Reads from internal PostgreSQL ledger
│   │   └── provider-adapter.ts      # Card provider API client (abstract)
│   ├── matcher/
│   │   ├── exact-matcher.ts         # Match by provider reference ID
│   │   ├── fuzzy-matcher.ts         # Match by amount + date window
│   │   └── dedup-filter.ts          # Remove webhook/sync duplicates
│   ├── resolver/
│   │   ├── missing-refund.ts        # Flag unmatched credits
│   │   ├── amount-mismatch.ts       # Apply rounding tolerance
│   │   └── auto-resolve.ts          # Mark false positives
│   ├── report/
│   │   └── discrepancy-report.ts    # Generate reconciliation report
│   └── types/
│       └── transaction.ts           # Shared interfaces
├── test/
│   ├── fixtures/                    # Sample transaction datasets
│   └── matcher.test.ts
├── docker-compose.yml
└── README.md
```

## Key Design Decisions

- **Two-pass matching** — First pass: exact match by provider reference ID. Second pass: fuzzy match remaining transactions by amount ± tolerance and date window (±24h). This catches timezone-shifted entries without false positives.
- **Advisory locks** — PostgreSQL advisory locks prevent concurrent reconciliation runs from producing conflicting results.
- **Tolerance configuration** — Amount tolerance is configurable per currency (e.g., $0.01 for USD, ¥1 for JPY). Exchange rate tolerance is set to 0.5% to catch rate manipulation attempts.
- **Idempotent runs** — Each reconciliation run is identified by a UUID. Re-running the same period produces the same results without side effects.

## Results

In production, this system:
- Found **7 missing refunds** totaling ~$739 that would have been lost
- Correctly resolved **52 false mismatches** (timezone + rounding) that were flagged by the previous manual process
- Runs daily in under 90 seconds for ~10,000 transactions

## Setup

```bash
git clone https://github.com/PVPSMILE/node-payment-reconciler.git
cd node-payment-reconciler
npm install
cp .env.example .env

# Run with Docker
docker compose up -d

# Or run directly
npm run reconcile -- --from 2025-01-01 --to 2025-01-31
```

## License

MIT
