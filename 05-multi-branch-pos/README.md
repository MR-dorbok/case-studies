# Multi-Branch POS

## Problem
A retailer with several branches sold from tills that did not talk to each other: stock counts differed per branch, and head office only learned the day's sales the next morning.

## Solution
A point-of-sale system built around a central API. Each branch till works against the same inventory and sales data, so a sale in one branch updates stock everywhere in real time, and head office sees consolidated sales without waiting for end-of-day exports.

## Stack
Laravel · REST APIs · MySQL

## Highlights
- Real-time sales and inventory synchronisation across branches.
- Offline-tolerant till flow with reconciliation against the central API.
- Consolidated reporting for head office.
- Role separation between cashier, branch manager and head office.

---

**Source code is private to protect client confidentiality.**
