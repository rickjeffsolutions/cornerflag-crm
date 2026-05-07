# CornerFlag CRM
> Finally, semi-pro football clubs can stop running matchday hawker licensing out of a WhatsApp group

CornerFlag CRM is the only platform built specifically for the financial and compliance chaos that lives underneath non-league and semi-pro football. It handles pitch-side vendor licensing, HMRC cash reconciliation for gate receipts, steward certification tracking, and UK betting levy returns — all in one place. If your club has been held together by a treasurer with a 2009 spreadsheet and a prayer, this ends that.

## Features
- Full vendor license lifecycle management for every hawker, caterer, and programme-seller operating inside your ground
- HMRC-ready cash reconciliation engine that processes up to 847 individual matchday transactions per gate in a single import
- Native integration with UK Gambling Commission betting levy return workflows
- Steward certification matrix with season-to-season carry-forward and automatic expiry warnings
- Club treasurer dashboard that makes the spreadsheet genuinely embarrassing to look at

## Supported Integrations
Stripe, Xero, GoCardless, HMRC Making Tax Digital API, UK Gambling Commission data portal, GroundPass, TurnstileIQ, MatchdayVault, StadiumLedger, Salesforce, ComplianceCore, StewardNet

## Architecture
CornerFlag is built on a microservices architecture with a React frontend talking to a fleet of Node.js services over a private REST bus. All transactional data — gate receipts, levy returns, vendor payments — lives in MongoDB because the document model maps cleanly to the irregular shape of matchday financial records and I stand by that decision. The certification and compliance modules use Redis as the persistent store for steward records, which keeps read latency under 4ms at peak matchday load. Everything is containerised, everything is versioned, and the whole stack deploys to a single `docker compose up`.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.