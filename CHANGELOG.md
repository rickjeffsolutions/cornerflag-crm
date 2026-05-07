# CHANGELOG

All notable changes to CornerFlag CRM will be noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-04-29

- Hotfix for the HMRC reconciliation export blowing up when a gate receipt had a split payment across card and cash — turned out to be a rounding issue that only showed up on totals over £10k. Sorry about that one (#1337)
- Fixed steward cert matrix not flagging expired SIA badges correctly after BST rollover. Honestly the timezone stuff in this module is a mess and I'll properly refactor it at some point
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Vendor licence renewals can now be bulk-processed by stand zone, which should save a lot of clicking for grounds with more than a dozen pitch-side traders (#892). Catering licence and alcohol endorsement flags are included in the bulk action
- Betting levy return summaries now pull directly from the matchday ledger instead of requiring a separate manual export — the old flow was embarrassing, genuinely not sure how anyone put up with it
- Performance improvements
- Added a confirmation step before archiving a vendor record because apparently people were doing it by accident. You know who you are

---

## [2.3.2] - 2025-11-04

- Patched a bug where the programme-hawker commission split wasn't being applied correctly when a vendor was mid-season rate change (#441). The figure was right on the invoice but wrong in the reconciliation summary, which is about the worst possible place for it to be wrong
- HMRC VAT reference field now accepts the updated 9+2 format following the portal changes last autumn — the old validation regex was rejecting valid numbers and I only found out because someone emailed me a screenshot
- Minor fixes

---

## [2.3.0] - 2025-09-18

- First pass at the betting levy integration — connects to the standard returns format and pre-fills the matchday attendance and gross receipts fields from your existing gate data. Still marked beta, there are edge cases around void fixtures I haven't fully handled yet
- Steward certification matrix now supports multi-season history view so you can see who let their first aid lapse two summers ago and quietly renewed it before anyone noticed (#817)
- Reworked the dashboard load sequence, it was taking an unreasonable amount of time on clubs with large vendor rosters going back several years