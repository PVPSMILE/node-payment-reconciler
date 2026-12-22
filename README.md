# Card Payment Reconciliation — case study

> Production code is proprietary (Tranzify, fintech: wallets and virtual cards). This repo is a write-up of the approach. Sanitized examples will be added here.

## Problem

Card operations reached our ledger in two ways: card-provider webhooks and a periodic sync job. The two sources disagreed. Some purchases arrived twice. Some refunds never reached the ledger. A naive comparison also produced a lot of false mismatches, which hid the real problems.

## What I built

A reconciliation workflow that compares the internal ledger with the card provider's records and sorts every difference into one of two groups: a real problem or an explainable mismatch.

## Result

- Found **7 card refunds** that were missing from the ledger.
- Explained **52 false mismatches**, so the team stopped chasing them.
- Reconciled **duplicate card purchases** that arrived through both the webhooks and the sync job.

## Related work on the same platform

- One PostgreSQL transaction feed for transfers and exchanges, without duplicate entries.
- Tracing of backend operations with correlation IDs, plus an inspector for the support team.

## Stack

Node.js · TypeScript · PostgreSQL · DynamoDB · AWS · Node-RED · card provider and Visa APIs
