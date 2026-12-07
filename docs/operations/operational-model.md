# Purview Operational Model
> **Data governance transition:** Microsoft is retiring Purview Unified Catalog and classic Purview data governance capabilities. New Purview data governance accounts can no longer be created; existing capabilities remain in maintenance mode through November 12, 2027. Microsoft is consolidating data governance in Fabric. Evaluate your requirements and [Microsoft's transition guidance](https://aka.ms/DG-Deprecation); do not assume feature-for-feature equivalence. This notice does **not** retire Microsoft Purview data security or compliance capabilities.


Atlanta, USA (United States of America)

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS (open-source software) - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-07-27

----------

<details markdown>
<summary>Official references</summary>

- [Learn about Microsoft Purview](https://learn.microsoft.com/en-us/purview/purview)
- [Data governance overview](https://learn.microsoft.com/en-us/purview/data-governance-overview)
- [Learn about auditing solutions](https://learn.microsoft.com/en-us/purview/audit-solutions-overview)

</details>

[Back to the documentation hub](../index.md)

Operate Purview as a service: review scanner health, policy outcomes, label adoption, access changes, exceptions, and audit evidence. Every change needs an owner, test, approval, rollback, and post-change review.

## Define the service model

| Service area | Accountable owner | Evidence |
| --- | --- | --- |
| Data map, sources, and scanning | Platform and source owners | Scan health, freshness, classification, cost |
| Catalog and governance domains | Data governance | Ownership, quality, glossary, access policies |
| Information protection and labels | Compliance | Taxonomy, adoption, encryption, user impact |
| Data loss prevention | Compliance and business owners | Simulation results, matches, overrides, exceptions |
| Audit and eDiscovery | Investigators and legal | Access control, retention, case evidence |

## Operating routines

- Review scanner and connector health, classification drift, and metadata growth.
- Monitor DLP (data loss prevention) matches, overrides, false positives, and alert triage in activity explorer.
- Track label adoption, downgrades with justification, and container protection.
- Review privileged access, PIM (Privileged Identity Management) activations, and role-group membership.
- Convert confirmed incidents into policy, training, or control improvements.

## Change management

Change-managed items include sources, scans, classifications, collections, labels, DLP (data loss prevention) policies, retention, legal holds, and access. For each change record the reason, scope, test, expected outcome, owner, rollback, and post-change validation.

## Business example

> A monthly service review finds a DLP (data loss prevention) policy generating excessive false positives after a new source was onboarded. The compliance owner returns the policy to simulation mode, tunes the sensitive information types with the data owner, and re-enables enforcement only after the pilot evidence is approved.
