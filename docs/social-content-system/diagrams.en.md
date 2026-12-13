# AI social content system diagrams

[Persian version](diagrams.fa.md) · [System design](design.en.md) · [Build plan](build-plan.en.md)

## Mind map

```mermaid
mindmap
  root((AI social content system))
    Brand setup
      Audience and goals
      Voice and approved sources
    Research and production
      Topic ranking and evidence
      Copy and rendered assets
    Human review
      Preview and request changes
      Approve version and destination
    Publishing and learning
      Schedule and verify
      Reporting and next brief
```

## Post approval and publishing flow

```mermaid
flowchart TD
  brand["Load brand profile"] --> research["Run research and select topics"]
  research --> draft["Draft and render posts"]
  draft --> review{"Human review"}
  review -->|Changes requested| draft
  review -->|Approved| schedule["Schedule approved version and account"]
  schedule --> publish["Publish at the scheduled time"]
  publish --> result{"Publication confirmed?"}
  result -->|Yes| receipt["Store post ID or link"]
  result -->|Unclear| reconcile["Check live result before retrying"]
  reconcile -->|Confirmed| receipt
  reconcile -->|Unresolved| attention["Send to operator for follow-up"]
  receipt --> learn["Record available performance"]
  learn --> research
```

A revision request loops back to production for the affected post. A content or destination change after approval requires a new review. When a publication result is unknown, the system checks the platform first. The operator can reopen unresolved items from the same inbox.

## Planned and timely work share one review process

**13 December 2026 · Design diagrams.** Solid paths show the proposed workflow. The dotted path is a future automation option. The initial pilot accepts manually entered examples.

```mermaid
flowchart TD
    P["Saved brand profile"] --> B["Planned research brief"]
    P --> R["Check brand and audience fit"]
    O["Operator spots a public pattern"] --> R
    M["Future monitoring service"] -.-> R
    R --> T{"Time for production and review?"}
    T -->|Yes| C["Propose a local creative angle"]
    T -->|No| K["Keep the planned item"]
    B --> S["Operator selects a topic"]
    C --> S
    K --> S
    S --> D["Produce the carousel"]
    D --> H{"Human approves version and account?"}
    H -->|Revise| D
    H -->|Yes| Q["Schedule approved version"]
    Q --> F{"Still timely and appropriate?"}
    F -->|No| A["Hold and notify operator"]
    F -->|Yes| V["Publish and verify receipt"]
```

See the publishing flow above for uncertain delivery. Rechecking relevance happens before the first send. An uncertain delivery result requires reconciliation.

## CH-01 · What changes when a joke travels?

```mermaid
flowchart TD
    X["Persian X · I only came to look"] --> J["Keep the reversal from tiny plan to huge result"]
    J --> I["Instagram carousel"]
    J --> S["Story concept"]
    J --> L["LinkedIn concept"]
    I --> A["Reveal one ingredient per swipe"]
    A --> Z["End on a feast at 02:13"]
    S --> E["Ask viewers to choose the next ingredient"]
    L --> N["Skip unless a business story exists"]
```

Only the carousel enters the first pilot. See the [six-slide storyboard](creative-strategy.en.md) and [localization checks](localization.en.md).

## CH-01 · Is there still time?

```mermaid
flowchart TD
    A["18:00 · Operator logs the phrase"] --> B["19:00 · Check variants and context"]
    B --> C{"Original angle and permitted assets?"}
    C -->|No| D["Decline and record why"]
    C -->|Yes| E{"Ready by the 22:00 cutoff?"}
    E -->|Ready at 20:30| F["Request exact-version approval"]
    E -->|21:00 plus 90 minutes| G["Keep planned recipe"]
    F --> H{"Approved and still appropriate?"}
    H -->|Yes| I["Eligible for scheduled delivery"]
    H -->|No| G
```

All times are fictional Tehran times. The cutoff is an editorial estimate. [Read the opportunity card](trend-research.en.md).

## Future shared observatory · Where client data stays private

```mermaid
flowchart TD
    A["Permitted public references"] --> B["Deduplicate and record observation times"]
    B --> C["Shared public patterns"]
    subgraph Food["Private food brand workspace"]
        D["Food brand rules"] --> E["Evaluate the snack joke"]
        E --> F["Private draft and results"]
    end
    subgraph Clinic["Private clinic workspace"]
        G["Clinic policy"] --> H["Check audience and sensitivity"]
        H --> I["Decline and retain reason privately"]
    end
    C --> E
    C --> H
```

Only reusable public observations cross into client workspaces. Revisit shared collection after the [manual comparison](../tools/evaluation.en.md) establishes its value.
