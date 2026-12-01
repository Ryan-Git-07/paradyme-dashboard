# Manufacturing: how it maps to the Executive Intelligence Platform

> **Status: planning spec. Nothing here is built or connected yet.** No manufacturing
> data source exists today, and no manufacturing figures may be shown in the dashboard
> until one does. Source: [master prompt](./master-prompt.md) and
> [advisory notes](./advisory-notes.md), supplied 2026-12-01.

## What the master prompt is

The master prompt is a **business and website brief** for a new division, Paradyme
Manufacturing (architectural steel building packages sold nationally, with Barn Caves as
the flagship). Most of it (brand, website, configurator, ZIP-code hazard lookup, quoting
engine, customer portal) describes a **separate customer-facing product**, not the
executive dashboard. The dashboard's job is to give Ryan oversight of that division
once it operates.

## Proposed dashboard changes

### 1. New section: Manufacturing (navigation, after Construction)

Sub-views, each showing an empty state labeled "No data source connected" until real data
exists:

| View | Metrics (from master prompt §18–20) | Likely source |
| --- | --- | --- |
| Sales pipeline | Deals by the 14 stages in §18 (inquiry → warranty), counts, value, time in stage, response time, close rate | HubSpot: a **separate manufacturing pipeline** |
| Orders & production | Packages sold, by model and package tier, production status, on-time delivery, QA holds | Manufacturing partner reports / ERP-MRP (none yet), or spreadsheet import |
| Unit economics | Revenue, gross profit and margin per package; engineering, material, freight, commission, warranty reserve per package; break-even volume | QuickBooks (once connected) + order data |
| Capacity | Partner capacity, utilization, backlog, lead time | Partner reports / manual entry |
| Quality & risk | QA defects, warranty claims, engineering approvals pending, certifications missing | Manual entry / QMS |
| Builder & developer program | Accounts, multi-unit orders, repeat orders | HubSpot companies + deals |

### 2. Touches to existing sections

- **Meta Ads / Marketing Attribution:** manufacturing campaigns must be tagged and kept
  out of investor fundraising metrics, the same way FOS Gym and Lake Havasu ads are
  excluded today. The prompt itself requires that manufacturing funnels stay separate
  from investment funnels. Google Ads, YouTube and LinkedIn would need new integrations
  (not in scope now).
- **Team Performance / Lead Intelligence:** manufacturing reps and leads should be
  filtered by pipeline so they do not blend into investor-relations metrics. The lead
  qualification fields in §16 (location, land ownership, application, square footage,
  budget, timeline, financing, number of buildings, readiness) map to HubSpot properties.
- **Accounting / Liquidity:** Paradyme Manufacturing as its own entity in the entity
  selector once it exists in QuickBooks.
- **Individual Projects / Construction:** Barn Caves stays a development project; its
  role as the manufacturing flagship is a cross-link, not shared financials.
- **Forecasting:** a manufacturing scenario model (packages/month, average sale, margin,
  overhead) with conservative, base and aggressive cases. Assumptions are user inputs;
  the ChatGPT example values must not be pre-filled as if they were company targets.
- **Executive AI:** add manufacturing questions (orders this month, margin per package,
  pipeline by stage) only after a data source exists; until then it should answer
  "no manufacturing data connected".
- **Alerts:** slow inquiry response, stalled manufacturing deals, margin below target,
  late shipments, warranty claim spikes.

### 3. Out of scope for the dashboard

The public website, the building configurator, the ASCE hazard API, the quoting engine
and the customer and builder portals are a separate product. They should live in their
own repository if built.

## Data rules

- No manufacturing numbers until a real source is connected. Demo data, if ever used for
  layout, must be labeled and excluded from analytics like all other demo data.
- Figures in the advisory notes ($100K average package, 25% margin, $25K/month marketing,
  technology budgets) are hypothetical and must never appear as actuals or targets
  unless management confirms them.
- Integrations stay read-only.

## Open questions for management

1. Does Paradyme Manufacturing exist as a legal entity yet, and will it have its own
   QuickBooks company or class?
2. Will manufacturing leads go into the same HubSpot portal under a separate pipeline?
3. Who are the manufacturing partner(s), and what reporting will they provide?
4. Should the dashboard show a Manufacturing section now (empty, "not connected"), or
   wait until the division has its first orders?
5. Will manufacturing ad campaigns run from the same Meta ad account? If so, what naming
   convention identifies them?
6. Are any of the proposed figures (average package price, margin, overhead, marketing
   budget) confirmed targets, or all illustrative?
