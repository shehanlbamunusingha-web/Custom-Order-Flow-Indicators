# Custom Order Flow Indicators for ATAS X

Two indicators built in C# to make detailed volume data easier to read.

> **Source code is private.** This repository is a showcase. No code or DLL is included.

## Overview

Order flow data is detailed and fast. These indicators turn it into clear visual markers on the chart.

| Indicator | Name in ATAS X | Purpose |
|---|---|---|
| HVN Profile | HVN - Custom | Shows where volume is concentrated |
| Heavy Absorption | Heavy Absorption - Custom | Highlights unusually large trades |

## HVN Profile
- Volume profile drawn directly on the chart
- Timeframes from 1 minute to weekly
- Highlights high-volume areas
- Can extend key levels until price returns to them
- Adjustable profile width and colours

## Heavy Absorption
- Circles for large buy and sell trades
- Optional minimum volume filter
- Sound alerts
- Adjustable circle and text colours

## Tech stack
- C# and .NET
- ATAS X indicator API
- Custom chart rendering

## What I learned
- Processing price and volume data inside a trading platform
- Drawing custom graphics on a live chart
- Designing settings that are easy to adjust

## Screenshots
<img width="1048" height="747" alt="shehan_indicators_blurred" src="https://github.com/user-attachments/assets/2e0d8a7c-d268-4802-bea8-0f4e93126e96" />

## Author
**Shehan L. Bamunusingha**
Electronic and Electrical Engineering Technology undergraduate, Rajarata University of Sri Lanka

## Disclaimer
For information only. This is not financial advice. This is an independent project, not an official ATAS product.

© 2026 Shehan L. Bamunusingha. All rights reserved.
