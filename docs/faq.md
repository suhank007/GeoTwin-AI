# Frequently Asked Questions

[← Back to README](../README.md)

## Table of Contents

- [Project Status](#project-status)
- [Product](#product)
- [Business](#business)
- [Running the Project](#running-the-project)
- [Getting Involved](#getting-involved)

## Project Status

### Is GeoTwin AI a real product I can buy today?

No. It is an early-stage, founder-led prototype under active development. There is no public product, no signed customers, and no revenue at this stage.

### Do you have funding or investors?

No. GeoTwin AI has not raised any funding and has no investors at this stage. See [`docs/funding-plan.md`](funding-plan.md) for how fundraising, if pursued, would be approached — and note that no fundraising has happened yet.

### Do you have customers or partnerships?

No. There are no signed customers, pilot agreements, or formal partnerships at this time. Any organizations mentioned in this repository (e.g., as prior work/internship experience) are described accurately as background, not as GeoTwin AI customers or partners.

### Why publish all this before having a product?

Because building in public — with an honest account of what exists and what doesn't — is a deliberate choice. It creates a record of the thinking behind the project, invites early feedback, and sets a standard of honesty the project intends to keep as it grows.

## Product

### What does GeoTwin AI actually do right now?

The Manufacturing Intelligence module is in active prototyping: detecting BOM (Bill of Materials) inconsistencies and duplicate part records, with an early AI copilot grounded in that data. See [`modules/manufacturing.md`](../modules/manufacturing.md) for detail.

### What about the Climate, Mobility, and Infrastructure modules?

They are architectural placeholders — designed for, sequenced in the roadmap, but not built yet. See [`docs/roadmap.md`](roadmap.md) and the individual module docs in [`modules/`](../modules/).

### Is this open source?

The repository (documentation, architecture, planning) is public under the [MIT License](../LICENSE). Whether the full application codebase remains fully open source, partially open, or closed as the product matures is not yet decided — this FAQ will be updated when that decision is made.

### What data does the demo use?

Any demos, screenshots, or examples in this repository use synthetic or public/open data — never real customer data, because there is none yet. See [`SECURITY.md`](../SECURITY.md#data-handling).

## Business

### Who is this for?

The current hypothesis targets manufacturing and engineering organizations dealing with PLM/BOM data quality problems. See [`docs/market-analysis.md`](market-analysis.md) for the full reasoning — and note this is a hypothesis being tested, not a validated customer base.

### How will GeoTwin AI make money?

The intended model is SaaS subscription and enterprise licensing, supplemented by services revenue early on. No pricing has been tested with real customers. Full detail: [`docs/business-model.md`](business-model.md).

### Who is behind GeoTwin AI?

Ankit Parihar, founder, also behind [Bivonix](https://bivonix.com). Full background: [README — Founder](../README.md#founder).

## Running the Project

### How do I run this locally?

The codebase is still an early prototype and evolving quickly. Once a runnable local setup exists, instructions will be added to the main [README](../README.md#getting-started) — including any required environment variables and how to use synthetic/sample data instead of anything real. Until then, this repository primarily documents direction and architecture rather than shipping working software.

### Where can I see a demo?

See [`assets/demo/`](../assets/demo/) — currently a placeholder. A recorded demo or hosted preview will be linked there once one exists.

## Getting Involved

### Can I contribute?

Yes — see [`CONTRIBUTING.md`](../CONTRIBUTING.md) for how, and note that domain/market feedback is currently more valuable than code contributions given the project's stage.

### How do I get in touch?

See [README — Contact](../README.md#contact).

---

[← Back to README](../README.md) · [← Technology Stack](technology-stack.md) · [Next: Funding Plan →](funding-plan.md)
