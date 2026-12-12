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
