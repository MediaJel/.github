![MediaJel Engineering — advertising infrastructure agencies can build on](../assets/org-hero.png)

<div align="center">
  <a href="#attention-signals">Attention Signals</a> ·
  <a href="#featured-systems">Featured systems</a> ·
  <a href="https://mediajel.github.io/channel-partner-landing/">For agencies &amp; partners</a> ·
  <a href="https://mediajel.github.io/med-relations/#section-notes">Engineering notes</a> ·
  <a href="https://www.mediajel.com">MediaJel.com</a>
</div>

## What we build

**Channel Partner Platform.** White-label reporting, agency onboarding, multi-tenant workflows, and branded client experiences. [Explore the partner platform](https://mediajel.github.io/channel-partner-landing/).

**Campaign Intelligence.** Campaign validation, drift detection, pacing, operational guardrails, and optimization.

**Attention Signals and Attribution.** Commerce connectors, first-party ingestion, identity-safe customer journeys, and transparent measurement.

**Developer Platform.** API access, SDKs, embeddable widgets, integration tools, and engineering automation.

## Attention Signals

**Attention is only useful when it leads to an outcome.** Attention Signals connects advertising and content exposure to the customer activity that follows.

![Attention Signals — Advertiser and Publisher powered by MediaJel impression and site tracking; Walk-ins and Demographics powered by partner geospatial data](../assets/attention-signals.png)

**Advertiser.** Attribution for brands running campaigns through their own DSP. The MediaJel impression tag captures ad delivery and campaign metadata; the site pixel captures sessions, sign-ups, transactions, and revenue. One instrumentation foundation connects ad exposure to downstream KPIs.

**Publisher.** Site-to-site attribution for media owners. Tracking on publisher properties measures content engagement; tracking on advertiser properties captures customer outcomes. This shows which articles, pages, and audiences contributed to conversions.

**Walk-ins.** Campaign-to-store measurement using device IDs from MediaJel-served impressions, polygons around store locations, and partner geospatial observations.

**Demographics.** Audience profiles for device lists or geographic polygons over a configurable time window, powered by partner location and demographic data.

Advertiser and Publisher use the [MediaJel Tracker](https://github.com/MediaJel/mediajel-tracker) and Snowplow event pipeline. Walk-ins and Demographics use campaign audiences, geometries, and partner data.

## Featured systems

![MediaJel Reporting Widgets, Universal Tracker, AI PR Review, and Engineering Notes](../assets/featured-systems.png)

**Managed Display for Agencies** — White-label client experiences, compliance-aware managed display through our DSP, and view-through attribution for channel partners serving regulated businesses.

[Explore the partner platform](https://mediajel.github.io/channel-partner-landing/) · [Repository](https://github.com/MediaJel/channel-partner-landing)

**Reporting Widgets** — Embeddable, themeable KPIs, charts, and breakdowns for agencies and their clients.

[Repository](https://github.com/MediaJel/ad-reporting-widgets) · [Live agency demo](https://mediajel.github.io/ad-reporting-widgets/) · [Launch article](https://mediajel.github.io/med-relations/#section-notes)

**MediaJel Tracker** — Universal event tracking with 40+ integrations and real-pipeline validation.

[Repository](https://github.com/MediaJel/mediajel-tracker) · [Watch demo](https://github.com/MediaJel/mediajel-tracker/blob/staging/docs/images/snowplow-micro-demo.webm)

**AI PR Review** — Agentic pull-request reviews using an existing AI coding subscription.

[Repository](https://github.com/MediaJel/ai-pr-review) · [See a real review](https://github.com/MediaJel/ai-pr-review/pull/1)

**Engineering Notes** — Implementation patterns, architecture, and lessons from our team.

[Read the journal](https://mediajel.github.io/med-relations/#section-notes) · [Repository](https://github.com/MediaJel/med-relations)

## From the engineering team

- **[White-Label Reporting in Five Minutes](https://mediajel.github.io/med-relations/#section-notes):** introducing Reporting Widgets with a typed provider, six themes, and a live agency demo.
- **[Teaching Tracker Integrations with Snowplow Micro](https://mediajel.github.io/med-relations/#section-notes):** validating real tracker code against a local collector and event schemas.
- **[Privacy and compliance architecture](https://github.com/MediaJel/mediajel-tracker#privacy--compliance):** opt-out-first event collection with GPC and DNT controls.
- **[AI PR Review reviews itself](https://github.com/MediaJel/ai-pr-review/pull/1):** a live example of agentic review, including findings and fixes.

## How we work

**Privacy by design.** Privacy controls belong in the event path from the start.

**Real systems over simulations.** Our examples run against real collectors, schemas, workflows, and validation checks.

**Useful engineering compounds.** We build integrations, tools, and documentation that make the next implementation faster.

---

<div align="center">
  <strong>Explore the projects, run the examples, and tell us what you build.</strong><br>
  Thoughtful issues, reproduction cases, and contributions are welcome.
</div>
