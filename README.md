# Supply Chain & Logistics Performance

**Portfolio project** | **Power BI operations analytics project** | **Status: Planned**

## Executive Summary

An operations analytics project planned to evaluate order movement, delivery timeliness, logistics cost, and service performance across the available supply-chain dimensions.

> **Project status:** This repository currently documents the project scope and intended approach. The analysis/application, source data, results, and screenshots will be added as the work is completed. No findings or business impact are claimed at this stage.

## Business Context

Supply-chain teams must balance service reliability, delivery speed, and logistics cost. Aggregated order counts can conceal delays or performance differences across carriers, routes, and fulfilment stages.

## Analytical / Development Objectives

- Establish a consistent order and shipment reporting base.
- Measure delivery timeliness and cycle time using documented date rules.
- Compare service and cost performance across available logistics dimensions.
- Build an operational dashboard that highlights exceptions and trends.

## Key Business Questions

- What share of shipments meet the defined delivery commitment?
- How long does fulfilment and delivery take?
- Which carriers, routes, or regions show different service patterns?
- How do shipping costs vary by shipment or order segment?
- Where are delayed or incomplete orders concentrated?

## Tools & Technology

`Power BI`  |  `Power Query`  |  `DAX`  |  `Data modelling`  |  `Operations analytics`

## Methodology

- Confirm whether the source grain is order, shipment, package, or order line.
- Validate order, dispatch, promised-delivery, and actual-delivery dates.
- Prepare consistent status and carrier categories in Power Query.
- Create DAX measures for on-time performance, lead time, and cost where fields permit.
- Design an overview with trend, carrier, geography, and exception analysis.

## KPI & Metric Framework

The following measures are proposed for the project. Final definitions will be aligned with the selected dataset, business rules, and available fields.

- Shipment Count: distinct shipment identifiers, if available.
- On-time Delivery Rate: shipments delivered on or before the agreed due date divided by eligible delivered shipments.
- Delivery Lead Time: actual delivery date minus the defined start date.
- Average Shipping Cost: total eligible shipping cost divided by eligible shipments.
- Late Shipment Count: eligible shipments delivered after the agreed due date.

## Planned Deliverables

- Documented date and status rules.
- Prepared shipment and order reporting model.
- Operational KPI measures and dashboard.
- Exception analysis and report guidance.

## Quality Assurance & Validation

- Check shipment identifiers and source grain.
- Validate date ordering and exclude invalid or incomplete records transparently.
- Test on-time denominator and status logic.
- Reconcile shipment counts and cost totals with source data.

## How the Work Can Support Decisions

- Identify carrier or route segments for service review.
- Investigate recurring delay patterns before changing logistics arrangements.
- Balance cost measures with service outcomes rather than optimising one metric in isolation.

## Proposed Repository Structure

The structure below is a target organisation, not a claim that these files or folders already exist.

```
supply-chain-logistics-performance/
|-- data/                 # Source/sample data (only where redistribution is permitted)
|-- analysis/             # Queries, notebooks, or analysis files
|-- outputs/              # Final reports, exports, or screenshots
|-- documentation/        # KPI definitions, data dictionary, and notes
|-- README.md
```

## Development Roadmap

- Confirm source structure and delivery definitions.
- Prepare and validate the reporting model.
- Build operational report pages.
- Add verified findings and screenshots after completion.

## Project Notes

- Dataset and source attribution will be documented when selected.
- Any assumptions, exclusions, and data-quality limitations will be stated.
- Results will be added only after they have been produced and validated.
- Sensitive or restricted data will not be committed to this public repository.

## Author

**Mayank**

- GitHub: [@Mayank422197](https://github.com/Mayank422197)
- Portfolio: [mayank422197.github.io](https://mayank422197.github.io/)

---

*This README will be updated as the project moves from planning to implementation and final analysis.*