# Pouncify — marketplace alerts from your own computer

**Pouncify** is a free desktop app for Windows and macOS that watches **Facebook Marketplace, Craigslist, OfferUp (US) and Kijiji (Canada)** for whatever you are hunting and alerts you within minutes of a fresh local listing — on Telegram, email, Discord, or as a push to the free iPhone and Android companion apps. It runs on your own computer, needs no account, works without a Facebook login, and keeps your searches and listings on your machine.

Website and guides: **https://pouncify.com** · Made by Bellvenor LLC.

## Download

| Platform | Get it |
|---|---|
| Windows 10 / 11 (64-bit) | [Download the installer](https://pouncify.com/download/windows) — signed, publisher *Bellvenor LLC* |
| macOS on Apple Silicon (M1 or later) | [Download the disk image](https://pouncify.com/download/mac) — signed and notarized |
| iPhone | [App Store](https://apps.apple.com/us/app/pouncify/id6803710330) — companion app, pairs with the desktop app |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.bellvenor.pouncify) — companion app, pairs with the desktop app |

Every file of the current release is on the [latest release](https://github.com/bellvenor/pouncify-releases/releases/latest) page. Install steps, including the one-time Windows SmartScreen note and phone pairing: **https://pouncify.com/download**.

## What this repository is

The **download and auto-update host** for Pouncify. It holds installers and update manifests only — no source code:

- `Pouncify-Setup-x.y.z.exe` — Windows installer
- `Pouncify-x.y.z-arm64.dmg` / `.zip` — macOS, Apple Silicon
- `latest.yml` / `latest-mac.yml` — auto-update manifests read by the installed app

Installed apps check this repository automatically and update in the background; the tray or menu-bar menu has a **Check for updates** entry if you want to force one.

## How it works

1. Install Pouncify on your computer and add a search: what you are looking for, where, and how far you will travel. One search covers every marketplace that serves your country.
2. Pick where alerts go — Telegram, email, Discord or the phone app — review the pacing limits, and turn the schedule on.
3. Your computer checks each marketplace on the schedule you set, reads every listing's real posting time, and alerts you only when a listing is genuinely new — not a stale repost. Price drops and relists are tracked; likely scams and wanted ads are badged.

Any category people sell for local pickup can be watched: furniture, tools, bikes, cameras, baby gear, PC parts, appliances. Vehicles are one especially deep category, with make, model, year and price history.

## Plainly

- The computer does the watching and must be on; the phone apps pair with it and show its listings, alerts and searches.
- Alerts arrive within minutes, not seconds — the app paces its checks to keep your marketplace accounts and your connection safe, and you control that pace.
- Read-only: it never messages sellers, posts, bids or buys.
- Free to start (one saved search across every marketplace, alerts on every channel, no card, no account). One paid plan unlocks more searches and around-the-clock checking, bought inside the desktop app.
- Privacy in plain language: **https://pouncify.com/privacy**

## Guides

- [Facebook Marketplace alerts](https://pouncify.com/facebook-marketplace-alerts) · [Facebook Marketplace notifications not working?](https://pouncify.com/facebook-marketplace-notifications-not-working) · [How to get notified of new Facebook Marketplace listings](https://pouncify.com/get-notified-new-facebook-marketplace-listings)
- [Craigslist alerts](https://pouncify.com/craigslist-alerts) · [Craigslist email alerts: what to do when they stop](https://pouncify.com/craigslist-email-alerts)
- [OfferUp alerts](https://pouncify.com/offerup-alerts) · [OfferUp notifications not working?](https://pouncify.com/offerup-notifications-not-working)
- [Kijiji alerts](https://pouncify.com/kijiji-alerts) · [Kijiji alerts not working?](https://pouncify.com/kijiji-alerts-not-working)
- [Marketplace alerts without sharing your Facebook login](https://pouncify.com/marketplace-alerts-without-sharing-your-facebook-login) · [About Pouncify](https://pouncify.com/about)

## Support

support@pouncify.com · https://pouncify.com

Pouncify is an independent application and is not affiliated with, endorsed by, or sponsored by Facebook, Craigslist, OfferUp or Kijiji; marketplace names are trademarks of their respective owners.
