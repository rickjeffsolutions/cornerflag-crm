# CornerFlag CRM — Compliance & Operations Runbook
**Version:** 2.3.1 (last updated March 2026, but honestly the HMRC section was already out of date when I wrote it)
**Audience:** Club treasurers, compliance officers, anyone who's been voluntold into this role
**Maintainer:** @rosamund.osei — if I've left the club by the time you're reading this, ask Dmitri

---

> ⚠️ This is a living doc. Some of this is accurate. Some of it reflects how we *thought* it worked before the FA changed the guidance in December. I've marked the uncertain bits. — R.O.

---

## Table of Contents

1. [HMRC Filing Deadlines](#hmrc-filing-deadlines)
2. [Betting Levy Windows](#betting-levy-windows)
3. [Steward Re-Certification Schedule](#steward-re-certification schedule)
4. [Hawker Licensing (Matchday)](#hawker-licensing-matchday)
5. [CRM Workflow Reference](#crm-workflow-reference)
6. [Contacts & Escalation](#contacts--escalation)

---

## HMRC Filing Deadlines

This section covers obligations for clubs registered as unincorporated associations or community amateur sports clubs (CASCs). If your club is a limited company, half of this doesn't apply and you need your accountant involved, not this runbook.

### Annual Return — CASC Registration

| Deadline | Action | Notes |
|---|---|---|
| 31 Jan | Self-assessment (if applicable) | Only if club has taxable income >£100k |
| 31 Mar | CASC annual return to HMRC | Via online portal — see link in CornerFlag under *Compliance > HMRC* |
| 5 Apr | End of tax year — reconcile member payments | Don't leave this for April 4th again. I'm talking to you, Marcus. |
| 19 Apr | PAYE settlement if stewards are paid | Casual stewards above £123/week trigger NI |
| 31 Jul | Second payment on account (if applicable) | Probably N/A for most clubs but check |

### Gift Aid

If you're claiming Gift Aid on memberships or donations:

- Member must have signed a **Gift Aid declaration** — CornerFlag tracks this per-member under *Members > Tax Status*
- Claim via **HMRC Charities Online** (not the main HMRC portal, different login, yes this is annoying)
- Minimum claim period: 4 years backdated
- **Do not** claim Gift Aid on raffle ticket sales. We almost did this in 2024. I still wake up sweating.

TODO: check whether the 2025 CASC income threshold change actually went through — JIRA-8827 was opened but I never heard back from the accountant we hired

### VAT

Most semi-pro clubs won't hit the £90k threshold. But:

- Matchday hospitality (corporate boxes, catering to non-members) counts toward taxable turnover
- Hawker pitch rentals to third parties — **almost certainly VATable**, this tripped up FC Norwood Riverside last season
- If you're close to threshold: flag in CornerFlag under *Compliance > VAT Watch* and it'll alert you quarterly

---

## Betting Levy Windows

The Horserace Betting Levy Board (HBLB) levies are obviously not our problem, but the **Football Index-adjacent** stuff and Pools contributions that some clubs still collect through legacy programmes — this is where it gets murky.

### Bookmaker Partnerships (Stadium Advertising / Data Licensing)

If your club has a commercial deal with a licensed betting operator (perimeter boards, app integrations, data feeds):

1. Verify operator holds a **Remote Operating Licence** — check [Gambling Commission register](https://www.gamblingcommission.gov.uk)
2. Your own club does NOT need a gambling licence for passive advertising, but **cannot** take a revenue share from winnings — flat fee only
3. Deals must be reviewed by club board annually. Minutes of that review stored in CornerFlag under *Documents > Board Resolutions*

### Matchday Betting Activity

Absolutely do not allow unlicensed betting pools on matchday. I know this sounds obvious. It is not obvious to everyone. The bloke running the half-time score predictor in the clubhouse in 2023 — that was technically illegal. Gerald knows what he did.

**If your ground has a licensed bookmaker kiosk:**
- They handle their own levy obligations
- You need a copy of their licence on file (CornerFlag: *Partners > Licence Documents*)
- Renewal window typically **April–June** for the following season

### Responsible Gambling — Club Policy Requirement

As of the FA's 2025 guidance update (CR-2291), clubs with bookmaker partners must:

- [ ] Display responsible gambling signage (FA-approved template, not just the logo)
- [ ] Nominate a Safeguarding Lead to receive any welfare referrals from partner operators
- [ ] Annual staff training — log completion in CornerFlag *Compliance > Training Records*

---

## Steward Re-Certification Schedule

This is the one that bites clubs the most. An uncertified steward on matchday = potential licence suspension. Not a fine. Suspension.

### NVQ Level 2 / BIIAB Spectator Safety (QA Level 2)

| Event | Frequency | Who | Notes |
|---|---|---|---|
| Initial certification | Once | All new stewards | Must complete before first solo duty |
| Refresher / CPD | Every 3 years | All certified stewards | CornerFlag sends automated reminders at 6mo and 60 days |
| First Aid (FA requirement) | Every 2 years | All stewards | Emergency Aid at Work, not just basic first aid |
| Safety Officer re-cert | Annual | Head Steward only | Separate course, usually October cohort |

### Tracking in CornerFlag

Go to *Personnel > Stewards > Certification Matrix*. Any cell highlighted red = expired or expiring within 60 days. Amber = 60–120 days.

**Do not** rely on stewards to tell you when their cert is due. They won't. Set up the email digest under *Settings > Compliance Alerts* and make sure it goes to someone who actually opens their email. (Not the generic club@... address. Nobody reads that. Ask me how I know.)

TODO: Rosamund — need to check if the new intake from February got logged properly, I think Priya did some of them manually and some through the import. Might be duplicates. Ticket opened: #441, blocked since March 14.

### Emergency Procedures

Every re-cert cycle, the Safety Officer should also re-run a **tabletop exercise** with steward leads:

- Crowd crush / evacuation scenario
- Medical emergency (especially cardiac — AED locations must be in muscle memory)
- Pitch invasion protocol

Exercises should be documented. CornerFlag: *Safety > Exercises*. Upload the sign-in sheet as a PDF. Yes I know it's annoying. Do it anyway.

---

## Hawker Licensing (Matchday)

This is literally why CornerFlag exists. I'm going to keep this section short because the CRM handles most of it now.

### Licence Types

| Type | Issued by | Duration | Notes |
|---|---|---|---|
| Street Trading Consent | Local authority | Per-event or annual | Covers external vendors only |
| Internal pitch-side licence | Club | Per-match | Managed in CornerFlag |
| Food hygiene registration | Local authority EHO | Ongoing | Stall operator's responsibility, but club holds a copy |

### Workflow in CornerFlag

1. Vendor applies via the **Vendor Portal** (link in onboarding email)
2. Compliance officer reviews under *Hawkers > Applications*
3. Approve → system generates licence PDF with QR code
4. On matchday: stewards scan QR at vendor entry gate — status shows in CRM in real time
5. Post-match: revenue reported, licence marked as fulfilled

Pending vendors show up in the *Hawkers > Pending* queue. Do not let this get above 20 items. Last season it hit 47 before the cup run and it was a nightmare. El pesadilla total, de verdad.

### Non-Compliance

If a vendor is operating without a valid licence:
- Steward records via *Matchday > Incidents*
- Vendor is flagged in CRM — cannot re-apply for 12 months without club board approval
- If food vendor: refer to EHO immediately. We do not mess with this.

---

## CRM Workflow Reference

Quick-reference for the bits people always forget:

| Task | Path in CornerFlag | Notes |
|---|---|---|
| Log HMRC filing completion | Compliance > HMRC > Mark Filed | Also sends confirmation to club secretary |
| Upload board minutes | Documents > Board Resolutions > Upload | Must be PDF, max 20MB |
| Add new steward | Personnel > Stewards > Add New | Triggers onboarding checklist automatically |
| Run compliance status report | Reports > Compliance Overview | Export to PDF for FA submission |
| Archive a vendor licence | Hawkers > Archive | Don't delete — GDPR audit trail needed |

---

## Contacts & Escalation

| Role | Name | Contact | Notes |
|---|---|---|---|
| HMRC CASC helpline | — | 0300 123 1073 | Hold times are 45min minimum. Call Tuesday morning. |
| FA Compliance (regional) | Depends on league | Via FA portal | Response time: biblical |
| Gambling Commission | — | info@gamblingcommission.gov.uk | Only for licence verification queries |
| Our accountant (Farida & Co) | Farida Aziz | farida@faridaandco.co.uk | CC Dmitri on any emails, he manages the relationship |
| Legal (GDPR stuff) | Søren Mejlby | via Slack | He's usually on UK hours but don't WhatsApp him after 9pm, learned that the hard way |
| CornerFlag support | — | support@cornerflag.io | For CRM bugs, not compliance questions, they'll just redirect you |

---

## Changelog

| Version | Date | Who | What |
|---|---|---|---|
| 2.3.1 | 2026-03 | R. Osei | Updated betting levy section post-CR-2291, minor HMRC threshold corrections |
| 2.3.0 | 2025-11 | R. Osei | Added hawker QR workflow, vendor non-compliance process |
| 2.2.0 | 2025-08 | M. Cartwright | Steward first aid frequency corrected (was listed as 3yr, should be 2yr — no idea how that survived two reviews) |
| 2.1.0 | 2025-01 | R. Osei | Initial CASC section, compliance alert setup |

---

*If you've found an error or something's out of date, please fix it or at minimum leave a comment in the doc rather than just complaining in the WhatsApp group. We had a whole separate WhatsApp group for this before CornerFlag and I am not going back.*