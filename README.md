# Network Security Research Report

A 12-page technical analysis of the 2025 Salesloft Drift OAuth token theft: the supply-chain breach that exposed the Salesforce data of more than 700 organisations.

Written for the Network Security course at Tanta University, 2026.

## What it covers

- **The intrusion, end to end.** From the first stolen OAuth token to the downstream data exposure, reconstructed from public disclosures and vendor reporting.
- **Root causes, separated from symptoms.** Why a third-party integration held credentials broad enough to read customer data across hundreds of tenants.
- **Mitigations, prioritised.** Token scoping, third-party integration review, and monitoring for anomalous OAuth grants.

## Why it matters

OAuth token theft is quiet. There is no malware to detect and no exploit payload to signature: a trusted integration is abused with its own valid credentials, and every downstream customer inherits the exposure. The report is written for the reader who has to decide what to change on Monday, not for the reader who wants the timeline alone.

## Topics

`OAuth` `supply chain` `Salesforce` `incident analysis` `technical writing`

## Author

**Ibrahem Aboelella** — penetration testing and network security
[Portfolio](https://ibrahemaboelella-cyber.github.io/) · [LinkedIn](https://www.linkedin.com/in/ibrahem-aboelella-903a67208) · hemahesham1@gmail.com
