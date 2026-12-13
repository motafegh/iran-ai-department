# How human guidance improves the system

[Creative authority](creative-authority.en.md) · [Questions and scenarios](questions.en.md) · [Evaluation protocol](../tools/evaluation.en.md)

**13 December 2026 · Design direction.** Give people a way to guide work at every step. Start by owning the feedback, examples and evaluation process. A specialized model remains an investment option. No training or automated policy change has been performed.

## One correction, four possible meanings

Chashni's reviewer says, “The fridge joke works. Please remove that overly familiar way of addressing the reader.”

| Scope selected by reviewer | Immediate effect | What happens next |
| --- | --- | --- |
| This draft | Revise the line and return it for review | No effect on future briefs |
| This campaign | Apply the instruction to the campaign after confirmation | Expire it at campaign end |
| This brand | Propose an updated voice example to the brand owner | On acceptance, create a new profile version |
| Editorial technique | Flag a possible general lesson | Test with original, permitted examples. Keep client material isolated |

Default to this draft when scope is unclear. Compare an unseen example using friendly wording without the disputed term. If the reviewer still dislikes it, ask whether the issue is the joke, register or audience fit.

## Human controls throughout the workflow

| Moment | What a person can do |
| --- | --- |
| Research | Add a reference, challenge a source, mark an interpretation uncertain or stop a run |
| Selection | Pin a planned campaign, override a ranking, explain a rejection or provide a new angle |
| Production | Edit one slide, replace an asset, request variations, limit spend or take over manually |
| Review and delivery | Request changes, approve a precise version and account, pause a job or withdraw authority |
| Learning | Correct a label, narrow its scope, accept or reject a proposed rule, restore a previous version |

Retain the original and revised versions, profile and campaign IDs, role, time, reason, scope, supporting example, consent for reuse, expiry and outcome. Distinguish client instruction, editor judgment and audience observation. If reviewers disagree, preserve both reasons and route the decision to the owner.

```mermaid
flowchart TD
    A["Correction or outcome"] --> B{"What does it mean?"}
    B -->|One edit| C["Revise this draft"]
    B -->|Proposed preference| D["Confirm scope with owner"]
    B -->|Performance signal| E["Design a comparable test"]
    D -->|Accepted| F["Save new profile version"]
    D -->|Declined| G["Retain existing settings"]
    E --> H["Review evidence and exceptions"]
    H -->|Worth proposing| D
    F --> I["Try on a fresh brief"]
    I --> J{"Better without new errors?"}
    J -->|Yes| K["Keep and monitor"]
    J -->|No| L["Restore prior guidance"]
```

## When would our own model be worth it?

1. **Use confirmed guidance.** Keep versioned rules and retrieve relevant approved and rejected examples for the same client. Measure whether the operator repeats the same corrections.
2. **Build a private benchmark.** Reserve unseen Persian tasks covering natural voice, cultural context, stale trends, unsupported claims and conflicting permissions. Keep close variations of a campaign together so the test stays independent.
3. **Compare alternatives.** Run the same tasks with a baseline model, improved instructions, retrieval and, if justified, a specialized model. Have editors review without vendor labels. Track first-pass acceptance, minutes per approved draft, repeated errors, hard-rule violations and total cost.
4. **Consider adaptation only with suitable data and permission.** A first candidate is a Persian editor that ranks draft variants. Compare it with the simpler baseline. Do not pool private client examples without explicit rights. Remove withdrawn examples from future use and assess any affected model versions.
5. **Release deliberately.** A human owner reviews regressions, costs and unresolved risks. Keep the previous configuration available for rollback. Model output never grants publication rights.

High engagement can motivate a hypothesis. It cannot certify factual accuracy or alter the client's boundaries. Keep hard restrictions, account permissions and approval checks outside model training.
