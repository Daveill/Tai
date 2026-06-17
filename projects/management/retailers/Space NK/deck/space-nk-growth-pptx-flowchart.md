# Space NK Growth Plan Analysis + Flowchart

Source analyzed: space-nk-growth-pptx-outline.md

## Quick Analysis

1. Core objective is clear: secure approval for a 150,000 GBP investment and launch timeline.
2. Narrative logic is strong: ask -> baseline problem -> investment options -> recommended mix -> execution plan -> KPI governance -> final decision.
3. Main dependency risk: several cost and deliverable fields are still placeholders and block final budget split validation.
4. Strength: cross-channel plan combines paid media, CRM, social, and in-store activation, which supports both acquisition and retention.
5. Improvement area: define explicit decision gates before launch (package finalization, owner sign-off, start date lock).
6. Improvement area: add threshold-based reallocation rules in governance (for example, move budget if ROAS or CVR misses target).

## Decision And Execution Flowchart

```mermaid
flowchart TD
    A[Start: Build Board-Ready Story] --> B[Executive Summary\nAsk: 150,000 GBP approval]
    B --> C[Define Growth Objective + Baseline]
    C --> D[Import Space NK Package Facts\nCosts, Deliverables, Reach]

    D --> E{Are package costs\nand deliverables complete?}
    E -- No --> D1[Fill placeholders from rate card\nNo assumptions] --> D
    E -- Yes --> F[Recommend Investment Split\nCriteo + CRM + Gold + Social + In-store]

    F --> G[Define Support Commitments\nEvent, Monthly Social, Quarterly Bursts, PDP, Sampling]
    G --> H[Add Accelerators\nBundles, First Access, Consult Days, Automation]
    H --> I[Set 12-Month Activation Plan\nQ3 2026 to Q2 2027]
    I --> J[Set KPI Scorecard\nCommercial, Digital, CRM, Retail, Brand]

    J --> K[Governance Cadence\nWeekly, Monthly, Quarterly]
    K --> L{Budget sign-off\nand launch date approved?}

    L -- No --> M[Revise plan and assumptions\nRe-submit for approval] --> F
    L -- Yes --> N[Approve 90-day sprint\nAssign owners\nLaunch]
    N --> O[Track KPI outcomes\nReallocate budget by ROI]
    O --> P[Quarterly review and optimization loop]
```

## What Must Be Finalized Before Presenting

- Confirm Space NK package costs and deliverables (Gold, Solus CRM, additional options).
- Lock exact split totals so every line reconciles to 150,000 GBP.
- Assign named owners for each channel workstream.
- Set numeric KPI targets and reallocation triggers.
- Confirm launch date and first 90-day sprint milestones.
