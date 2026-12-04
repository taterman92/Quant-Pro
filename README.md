# Quant Pro

**Solana paper trading, powered by four independent strategy engines.**

[Website](https://taterman92.github.io/Quant-Pro/) · [Download Paper v1.2.2](https://github.com/taterman92/Quant-Pro/releases/download/V1.2.2/QuantPro-Paper-1.2.2.zip) · [Support on X](https://x.com/BehemothRapsody)

Quant Pro Paper is a free Windows application for exploring automated Solana token trading with **simulated orders using live market data**. It runs locally on your PC. **The Paper edition does not require a wallet or private key and cannot place real trades.**

> **Paper mode only:** Trading results are simulations, not actual fills or evidence of future profitability. Solana memecoins are highly volatile and can lose their full value.

## What's included

| Feature | Description |
| --- | --- |
| **SNIPER** | Watches new pump.fun launches, including launch- and recovery-oriented setups |
| **DEGEN** | Monitors newer pools for momentum and unusual demand |
| **INTELLIGENCE** | Evaluates established tokens using historical price behavior and regime signals |
| **COPYTRADING** | Follows selected wallet activity in a simulated environment |
| **Dev Snipe** | Tracks deployer addresses you choose and reacts to their launches on paper |
| **Discovery** | Shows the tokens, signals and decisions the engines are monitoring |
| **Paper Trading** | Displays simulated positions, trades and strategy results |
| **Risk & Strategy Settings** | Provides controls for entries, sizing, exits and risk limits |

Feature availability and strategy behavior depend on the app configuration and market-data access. The paper-trading screenshots below are from the application UI; they are not proof of live execution or profitability.

## App screenshots

The following screens illustrate Quant Pro Paper's interface. **Images will appear here after the screenshot files are added to `assets/screenshots/`.** Until then, the descriptions identify each view.

### Dashboard

Main overview with the four engines, paper-mode indicator, SOL/USD chart, position table, activity, P&L summaries, recent trades, and Start / Sleep / All Kill controls.

<!-- Add assets/screenshots/dashboard.png, then uncomment:
![Quant Pro Paper dashboard](assets/screenshots/dashboard.png)
-->

### Paper Trading

A separate view for recent simulated trades, strategy breakdowns, and win/loss statistics. The captured sample shows SNIPER entries; it does **not** verify that all other engines are producing paper trades.

<!-- Add assets/screenshots/paper-trading.png, then uncomment:
![Quant Pro Paper Trading view](assets/screenshots/paper-trading.png)
-->

### Discovery

Engine-by-engine status, signals, pass/block reasons, and adaptive-state monitoring.

<!-- Add assets/screenshots/discovery.png, then uncomment:
![Quant Pro Discovery view](assets/screenshots/discovery.png)
-->

### Wallet Copy and Wallet Finder

Manage monitored wallet addresses, inspect copy settings and status, and view the wallet finder's research and vetting display. Wallet tracking and a simulated copy fill are distinct operations; these screenshots do not prove that copy-trading orders are being simulated.

<!-- Add assets/screenshots/wallet-copy.png, then uncomment:
![Quant Pro Wallet Copy view](assets/screenshots/wallet-copy.png)
-->

<!-- Add assets/screenshots/wallet-finder.png, then uncomment:
![Quant Pro Wallet Finder view](assets/screenshots/wallet-finder.png)
-->

### Dev Snipe

Add watched deployer wallets, enable or disable tracking, and inspect detected launches. Monitoring a deployer does not by itself prove a simulated order was placed.

<!-- Add assets/screenshots/dev-snipe.png, then uncomment:
![Quant Pro Dev Snipe view](assets/screenshots/dev-snipe.png)
-->

### API Settings

Configuration for Helius, Jupiter, Birdeye, and PumpPortal, including free-plan options where supported. **Never include populated API keys in screenshots or bug reports.**

<!-- Add assets/screenshots/settings.png, then uncomment:
![Quant Pro API Settings](assets/screenshots/settings.png)
-->

## Download

**[Download QuantPro-Paper-1.2.2.zip](https://github.com/taterman92/Quant-Pro/releases/download/V1.2.2/QuantPro-Paper-1.2.2.zip)**

This is the official release asset. Download the release ZIP rather than GitHub's automatically generated **Source code (zip)** archive (the repository contains the website, not the paper-trading application).

### System requirements

- Windows 10 or 11
- [Node.js 20+](https://nodejs.org/) installed
- Internet connection for live Solana market data
- A free [Helius](https://dashboard.helius.dev/) API key recommended for reliable data access

Optional market-data services are configured inside the application's Settings screen. Some services may require separate accounts or have usage limits.

### Install and start

1. Download the release ZIP linked above.
2. Verify its SHA-256 checksum using the instructions below.
3. Extract the ZIP to a folder such as `C:\Quant Pro`.
4. Double-click **`Start Quant Pro.bat`**.
5. On the first run, follow the setup prompts; add your own Helius key under **Settings**.
6. Use the **Dashboard**, **Discovery**, and **Paper Trading** screens to observe simulated trades.

Keep the app running and your PC awake while you want it to monitor markets. If Windows warns about an unsigned download, verify the release and scan information before deciding whether to run it. Do not bypass a security warning for a file you do not trust.

## Verify your download

For **QuantPro-Paper-1.2.2.zip** (release tag **`V1.2.2`**), the published SHA-256 is:

```text
b4d56ff1d039bf94c4ee0ca6b8ab53b18aaea66c1d2cca16ffba20c12c5a23b3
```

In PowerShell, run:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\QuantPro-Paper-1.2.2.zip" -Algorithm SHA256
```

Compare the hash exactly with the value above. If it differs, **do not run the file**.

[View the VirusTotal report for this SHA-256](https://www.virustotal.com/gui/file/b4d56ff1d039bf94c4ee0ca6b8ab53b18aaea66c1d2cca16ffba20c12c5a23b3/detection). The report showed 0/64 detections when checked for this release; scanner assessments can change and no scan guarantees that software is safe.

## Free Paper vs future Live edition

**Quant Pro Paper v1.2.2** simulates trading and does not need wallet credentials. A separate **Quant Pro Live** product is planned; it is **not included** in this download. You can join the Live launch-interest list on the [website](https://taterman92.github.io/Quant-Pro/).

## Support and bug reports

For installation questions, feature feedback or bug reports, reach out on X:

**[@BehemothRapsody](https://x.com/BehemothRapsody)**

When reporting a bug, include your Windows version, the feature you were using, and the error message if possible. **Never share API keys, wallet seed phrases, private keys, or other secrets publicly.**

## Repository and licensing

This repository hosts the **public website** for Quant Pro and provides links to the downloadable Paper edition. It is **not** the application's development source repository. The absence of an open-source license means no open-source permission is granted by default.

© 2026 Quant Pro. All rights reserved.
