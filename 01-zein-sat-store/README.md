# Zein Sat Store — IPTV & satellite platform

**Live:** [zeinsatstore.com](https://zeinsatstore.com)

## Problem
An IPTV and satellite-receiver retailer needed one place to sell hardware and subscriptions, publish satellite channel and frequency data for customers' receivers, and tell viewers which channel carries each football match — all in Arabic and all manageable by a non-technical team.

## Solution
A single Laravel application with three products inside it:

1. **Store** — receivers, IPTV subscriptions, server renewals and software, with cart, checkout, orders and discount codes.
2. **Satellite database** — satellites, channels, transponder frequencies and encryption types, plus receiver channel files (Enigma2, Sunplus, Starsat…) with download tracking.
3. **Match engine** — fixtures and live scores ingested from several providers, each match mapped to the satellites, channels and frequencies that broadcast it.

Administration runs on a Filament panel with role-based permissions; the mobile app consumes a versioned REST API.

## Stack
Laravel 10 · Filament 3 · MySQL · Python scraping pipelines · REST API · Nginx · Linux

## Highlights
- Multi-source match ingestion (365scores, Yallakora, Kooora, SatZone, API-Football adapters) with Arabic commentary enrichment.
- Channel-per-match mapping, so a visitor sees exactly where to watch each game.
- Channel file downloads by receiver family, with counters and short download codes.
- Filament admin with granular permissions and Excel imports.
- API-key-protected endpoints serving the companion Flutter app.

## Screenshots
| Desktop | Mobile |
|---|---|
| ![Home](screenshots/desktop-home.png) | ![Home mobile](screenshots/mobile-home.png) |

| Matches & live scores | Channel files | Store |
|---|---|---|
| ![Matches](screenshots/desktop-matches.png) | ![Channels](screenshots/desktop-channels.png) | ![Store](screenshots/desktop-store.png) |

---

**Source code is private to protect client confidentiality.**
