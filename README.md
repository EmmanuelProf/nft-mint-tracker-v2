# NFT Mint Tracker v2 — Watchlist + Sold-Out Detection

Automated NFT mint monitoring system that tracks watchlisted collections and alerts on sold-out status changes.

## What it does
- Polls NFT collection mint status on a schedule
- Compares against a persistent watchlist
- Detects sold-out transitions and fires Telegram alerts instantly

## Stack
n8n, HTTP Request (NFT APIs), Telegram Bot API, Docker (Render)

## Status
Active — monitoring live collections.
