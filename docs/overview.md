# What Is Microsoft Purview?
> **Data governance transition:** Microsoft is retiring Purview Unified Catalog and classic Purview data governance capabilities. New Purview data governance accounts can no longer be created; existing capabilities remain in maintenance mode through November 12, 2027. Microsoft is consolidating data governance in Fabric. Evaluate your requirements and [Microsoft's transition guidance](https://aka.ms/DG-Deprecation); do not assume feature-for-feature equivalence. This notice does **not** retire Microsoft Purview data security or compliance capabilities.


Atlanta, USA (United States of America)

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS (open-source software) - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-07-27

----------

Microsoft Purview brings data governance, risk, and compliance capabilities together. Use it to discover data, classify sensitive information, apply protection, and retain evidence for a defined business purpose.

![Microsoft Purview solution areas from Microsoft Learn](https://learn.microsoft.com/en-us/purview/media/purview-areas.png)

*Source: [Learn about Microsoft Purview](https://learn.microsoft.com/en-us/purview/purview).*

## Why it matters

Data is more distributed than ever: it lives in Microsoft 365, Azure, other clouds,
software as a service (SaaS) apps, endpoints, and increasingly inside artificial
intelligence (AI) interactions. That fragmentation creates blind spots, and blind
spots are where oversharing, data loss, and compliance failures happen. Microsoft
Purview addresses this by treating data as the thing you govern and protect,
rather than only the infrastructure around it. It answers four practical
questions: what data do you have, where does it live, who can access it, and how
is it protected.

Purview is not a single feature you switch on. Its security and compliance
solutions use classification and other signals, with supported integrations and
coverage varying by workload. A Data Map scan does not automatically configure
labels, data loss prevention, retention, or investigations.

## How Purview is organized

The historical Purview portfolio included these areas:

- **Data governance** used the Data Map and Unified Catalog. These capabilities
  are being retired; evaluate the Fabric transition described above.
- **Data security** classifies and protects content with information protection,
  sensitivity labels, data loss prevention (DLP), and posture management.
- **Data compliance** manages obligations with audit, electronic discovery
  (eDiscovery), records and lifecycle management, and risk solutions.

Classification quality is important, but classifiers, connectors, and visibility
vary by solution and location. Validate the specific controls and integrations
needed for each use case.

## How the pieces fit together

For security and compliance, discover sensitive content in supported locations,
test classifiers, and configure labels and DLP policies for the relevant
workloads. Labels can apply encryption and marking when configured; compliance
solutions provide separate retention, hold, and investigation workflows.
Data Security Posture Management offers insights across supported sources and
solutions, not a complete view of every location. Test coverage and accuracy
before enforcement.

## Start with outcomes

Define the data owners, regulatory obligations, high-value data stores, and responder workflow before enabling scanners or policies. Pilot with a limited scope and record the data boundary, permissions, expected results, and rollback.

## Solution boundaries

| Need | Purview capability | Decision before enabling |
| --- | --- | --- |
| Discover and govern data | Fabric governance; existing Purview Data Map and Unified Catalog during transition | Source owner, supported capabilities, migration gaps, and metadata access |
| Classify and protect content | Sensitivity labels | Taxonomy, encryption, markings, and publishing audience |
| Reduce oversharing | Data loss prevention (DLP) | Business process, monitored locations, override, and alert owner |
| Investigate and retain evidence | Audit and eDiscovery | Access authority, retention, legal process, and case workflow |

## Deployment sequence

1. Establish accountable owners, role-based access control (RBAC), and data boundaries.
2. Select a representative supported location and validate discovery, classification, and access behavior for the chosen solution.
3. Pilot labels or DLP (data loss prevention) in simulation or audit mode; do not begin with blocking actions.
4. Measure false positives, user impact, alert handling, and cost before expanding.
5. Record change, approval, rollback, and operational evidence for every production control.
