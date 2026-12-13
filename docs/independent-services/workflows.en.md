# Chashni on both sides of a quotation

[Goal 2 overview](overview.en.md) · [Service portfolio](portfolio.en.md) · [Market evidence](market-evidence.en.md) · [Proposal roadmap](proposal-roadmap.en.md)

**Design walkthrough · 13 December 2026.** Chashni is a fictional sauce manufacturer. The cases, amounts and messages below are illustrative. No live system was run. Persian-language requests are represented here in English. The same fictional brand appears in the [content workshop](../social-content-system/brand-profile.en.md).

## One incoming order

> “Please quote your trade price and payment terms for 20 cartons of 900 g mayonnaise and 15 cartons of ketchup, delivered to Mashhad.”

The customer has supplied enough information to open an inquiry. A salesperson still needs the ketchup size and the buyer's eligibility for trade terms. The 900 g specification refers to the mayonnaise only.

| Sales desk record | Proposed value | Operator action |
| --- | --- | --- |
| Destination | Mashhad | Check route, delivery cost and timing |
| Line 1 | Mayonnaise, 900 g, 20 cartons | Confirm the exact catalog item and carton configuration |
| Line 2 | Ketchup, 15 cartons, size unspecified | Ask which pack size the customer wants |
| Buyer and terms | Trade pricing and payment terms requested | Check customer status and approved terms |
| Next action | Sales representative to clarify and follow up | Keep the inquiry open until a response or recorded closure |

**Draft clarification.** “Which ketchup size should we quote for the 15 cartons? Please also share your distributor account reference so we can check the applicable terms for Mashhad.”

```mermaid
flowchart TD
    A["Receive inquiry and assign owner"] --> B["Match products and customer"]
    B --> C{"Details confirmed?"}
    C -->|No| D["List missing facts for sales"]
    D -->|Customer clarifies| B
    C -->|Yes| E{"Current price and terms?"}
    E -->|No| F["Ask commercial owner to verify"]
    F -->|Updated terms| E
    E -->|Yes| G["Prepare draft with sources"]
    G --> H{"Salesperson approves?"}
    H -->|Revise| G
    H -->|Yes| I["Sales sends approved quote"]
    I --> J["Track follow-up and outcome"]
```

**What would make this valuable?** Count staff minutes through review, elapsed time to first useful response, critical product or terms errors, and inquiries left without an owner. Check overdue follow-ups separately. Sending more quotations alone says little about accuracy or orders won.

## Five offers for one purchase

Chashni now needs **100,000 bottles**. One supplier sends a PDF, one a spreadsheet, one a voice note, one a text message and one a photograph. A buyer asks which offers can actually be compared.

| Supplier | Input | Unit price in toman | Delivery | Payment | Review note |
| --- | --- | ---: | --- | --- | --- |
| A | PDF | 4,800 | 10 days | Cash | Transport excluded |
| B | Spreadsheet | 5,050 | 5 days | 30 days | All requested fields supplied |
| C | Voice note | 4,650 | 15 days | Cash | Material specification missing |
| D | Text | 4,950 | 7 days | 15 days | Minimum order applies, quantity to confirm |
| E | Photograph | 4,900 | Unknown | Cash | Confirm delivery time |

At face value C costs 465 million toman and B costs 505 million for the requested quantity. The apparent difference of 40 million assumes equivalent material and terms. C has yet to confirm the material. The buyer needs that confirmation before treating the difference as a saving. A's freight and D's minimum order can also change the comparison.

```mermaid
flowchart TD
    A["Receive five supplier offers"] --> B["Keep each original and revision"]
    B --> C["Extract prices, units and terms"]
    C --> D{"Same specification and quantity?"}
    D -->|Unclear| E["Prepare questions for supplier"]
    E -->|Revised offer| B
    D -->|Yes| F["Check freight, delivery and payment"]
    F --> G{"Comparable cost available?"}
    G -->|No| H["Show unresolved cost separately"]
    G -->|Yes| I["Calculate comparable totals"]
    H --> J["Buyer reviews evidence and decides"]
    I --> J
```

**First rehearsal.** Begin with text and spreadsheets. Add photographs and audio only after measuring transcription and review effort. Preserve the original value alongside any conversion. Confirm rial versus toman, carton versus item, pack size, currency and quotation validity. An unspecified charge stays unknown.

## From document to reviewed record

A fictional supplier invoice lists **2,000 kg of tomato paste**. An operator needs supplier, invoice number, issue date, item, unit, quantity, unit price and total in a spreadsheet. Preserve identifiers as text and retain the original date and calendar. When a price is available, recalculate the extension using arithmetic and check separately stated adjustments. If the total disagrees, show both figures.

```mermaid
flowchart TD
    A["Invoice, order or scan"] --> B["Extract fields with page references"]
    B --> C["Check totals and duplicate indicators"]
    C --> D{"Missing or inconsistent?"}
    D -->|Yes| E["Review original and resolve"]
    E -->|Correction| C
    E -->|Still unclear| F["Hold for supplier clarification"]
    D -->|No| G["Accounting reviews record"]
    G -->|Approved| H["Export checked row"]
```

Test duplicate invoice numbers across different suppliers, illegible digits and missing attachments. Record time spent correcting and rejected documents alongside accepted exports.

## Capabilities shared across services

Start by solving a buyer's immediate problem. Reuse an existing module when it already meets that buyer's requirements. A shared review method can serve the content and operations teams while keeping each client's credentials, records and approvals separate.

```mermaid
flowchart TD
    A["Documents and Persian text"] --> F["Structured facts with sources"]
    B["Speech and images"] --> F
    C["Approved catalogs and policies"] --> G["Validate facts and permissions"]
    F --> G
    G --> H["Route exceptions and approvals"]
    H --> I["Sales quotations"]
    H --> J["Purchasing comparisons"]
    H --> K["Support handoffs"]
    H --> L["Management reports"]
    H --> M["Industry workflows"]
```

| Capability | What can repeat | What each customer must define |
| --- | --- | --- |
| Language and document processing | Persian character variants, numbers, units, OCR and field extraction | Catalog aliases, permitted formats and important fields |
| Knowledge and data retrieval | Source references, access checks and version checks | Authoritative sources, update owner and access rules |
| Workflow automation | Task assignment, reminders, export and recovery from failed handoffs | Existing software, escalation times and manual fallback |
| Speech and vision | Transcription, image interpretation and exception review | Permitted inputs, environment and tolerable errors |
| Review and quality control | Review queue, correction history and repeatable tests | Who can approve each action and what must stop a case |

A reviewer should be able to move from any proposed quantity, price or obligation back to the original passage, image or audio segment. When verification is impossible, the operator should see what is missing and who can resolve it.
