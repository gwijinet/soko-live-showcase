# Evaluation guide | Soko Live

## Public evaluation

[Open the evaluation sample](https://zavireq-employer-showcase.vercel.app/#soko). The public website demonstrates information filtering with fictional records. It does not reproduce the original data ingestion engine or live map.

## Supervised technical demonstration

Suggested discussion:

1. Explore map controls and the event details panel in a supervised walkthrough.
2. Inspect the source and date of a record.
3. Discuss how forecasts and historical information differ.
4. Review how missing or unavailable provider data is handled.

Use synthetic or authorized information only. No company records are requested for an initial demonstration.

Data is cached, and providers have different publication schedules. Map locations reflect source precision. Soko Live is not a real-time emergency warning service. No verified commercial outcomes are claimed.

[Request a walkthrough](mailto:cyrilarthur0@gmail.com).

## v2.0 supervised evaluation topics

- Compare historical observations and forecasts by date, source and category.
- Explain country coverage, same-year inflation comparisons and their limitations.
- Inspect provider request diagnostics, including unavailable and valid empty responses.
- Demonstrate versioned JSON and CSV exports from the same snapshot.
- Discuss regression tests and defensive rendering/export controls.

The engineering record reports 63 passing tests and verified browser CSV/JSON consistency on 5 December 2026. The matching CI run succeeded. The public interactive sample remains a separate fictional illustration; it does not run the private v2.0 data engine.
