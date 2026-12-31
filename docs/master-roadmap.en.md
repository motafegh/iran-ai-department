# Company launch and development roadmap

[Persian edition](master-roadmap.fa.md) · [Project goals](project-goals.en.md) · [Repository home](../README.md)

**Version 0.2 · 31 December 2026 · Working draft**

Start with one service that the two engineers can demonstrate and measure. The proposed first case follows a Persian speaker abroad from discovering the psychology centre to requesting a session with a specialist in Iran. The holding still needs to confirm the country, desired outcome, resources and scope.

## Where to resume

- **Company planning** is at 0.1, defining the mandate. The [meeting brief](holding-meeting/project-understanding.fa.md) and [questions for management](holding-meeting/questions-and-requirements.fa.md) record the current understanding in Persian. The first eight questions are the starting point.
- **Engineering** retains the [social content build plan](social-content-system/build-plan.en.md) as its source of truth. Its next steps are 1.1 and 1.2, saving a brand profile and using it for a research brief that can be reopened. The clinic is a candidate example. No launch or change of product priority is implied.
- **External services** remain at [buyer selection, substage 1.2](independent-services/proposal-roadmap.en.md). The [service catalogue](independent-services/holding-presentation.en.md) provides options. A first paying buyer remains open.

Numbers below belong to company planning. A date, purchase, assignment or launch becomes a commitment only when the responsible party confirms it.

## Phase 0.1 · First decision

**Proposed mission.** Help the holding improve a measurable business process, sell repeatable services to other customers and develop independent products where demand justifies ongoing support.

- [ ] Decide which internal services the team owns, how requests enter the queue and who handles routine office support.
- [ ] Name the first customer, the process owner, the person who accepts the result and the person who approves spending.
- [ ] Choose the first outcome. A callback request, a confirmed booking and a completed session require different work. Pick one and record the current baseline.
- [ ] Agree how internal work will be funded and measured, and which outputs may be reused for outside customers.
- [ ] Define success over one, three and five years and list activities to defer.

**Completion evidence** is a reviewed one-page mandate with boundaries, one priority, a measure and an owner. Open items carry a decision owner and review date. Then proceed to 1.1. Collect the equipment inventory in parallel to answer the holding’s immediate request.

## Scope for the first review

Use the [team proposal](holding-meeting/project-understanding.fa.md) for management and the [decision log](holding-meeting/decision-log.fa.md) for follow-up. Both are in Persian. First establish whether cross-border service exists. If it is new, use interviews and simulated requests. Measure the existing centre separately.

Test a Persian-only intake flow with direct specialist selection, an optional human handoff and a single calendar. Count completed bookings, abandonment, waiting time and booking errors separately. Clinical decisions stay with specialists.

For commerce, simulate an order inside the platform without direct commercial contact between buyer and supplier. Confirm the contractual seller, responsibility for content and sales, referral attribution and refund rules. Test settlement with fictional amounts, including a duplicate payment notification. Keep contract manufacturing separate.

## Ten phases

### 0 · Mandate and strategy

0.1 Agree the mandate above. 0.2 Define the relationship with the holding. 0.3 Compare internal delivery, outside services and owned products. Record which model funds the first test and what evidence would justify expansion.

### 1 · Team and responsibilities

1.1 Map the skills and availability of both engineers. 1.2 Assign delivery, architecture, development, testing and operations. 1.3 Define request intake, estimation, approval, handover and support. 1.4 Choose one task tracker. 1.5 Define permissions and human review for AI assistants.

**Ready when** a sample request can move from intake to acceptance with an owner and reviewer at every step.

### 2 · Equipment and budget

2.1 Inventory the office and two workstations. 2.2 Compare individual machines with shared compute. 2.3 Estimate hosting, storage and backups. 2.4 Check network, backup connectivity and power. 2.5 Evaluate software, access, licensing and usage costs. 2.6 Prepare lean, standard and expansion options.

For each item record quantity, existing capacity, shortfall, reason, dated price source, currency and purchase trigger. Separate setup, recurring and usage costs. Show first-month, three-, six- and twelve-month totals with assumptions. Include staffing and contingency. Defer dedicated GPU purchases until workloads are measured.

**Ready when** management can distinguish immediate needs from later purchases and select a spending limit.

### 3 · Technical foundations

3.1 Reproduce the development environment. 3.2 Set up private code hosting, review and automated tests. 3.3 Identify shared capabilities for models, document processing, workflow automation and evaluation. 3.4 Define access, secrets, logging, retention, recovery and incident handling. Reuse software while isolating each customer’s data.

**Ready when** both engineers can run the demo, test denied access and restore a fictional record. Consult the [tool catalogue](tools/catalogue.en.md) and [evaluation method](tools/evaluation.en.md).

### 4 · Understand the work

4.1 Trace a clinic inquiry from discovery to follow-up and observe one archive task. 4.2 Interview the legal and eldercare teams as access becomes available. 4.3 Test local resale and contract manufacturing separately with prospective parties.

**Ready when** each candidate has a user, problem, frequency, baseline, available data and responsible reviewer. Mark unknowns explicitly.

### 5 · Select the product

5.1 Compare customer value, repeat demand, access, effort, support and risk. 5.2 Select one primary build and record deferrals. 5.3 Define scope, exclusions and acceptance tests.

Proposed order for review is social content, international clinic access, internal clinic automation, legal workflows and commercial matching. Test the first three through one journey. Research furniture resale and contract sauce production manually, including who pays for content, how sales are attributed and when commission is earned.

### 6 · Demonstrate one workflow

6.1 Prepare fictional inputs. 6.2 Demonstrate the selected outcome. 6.3 Test a failure and collect feedback. For the clinic, connect an approved sample post to a specialist profile, local time display, booking and simulated session access. Route unresolved requests to reception. If the calendar is unavailable, the request stays pending. Ensure concurrent requests cannot confirm the same slot twice.

**Ready when** a reviewer can repeat the test and identify what still requires human confirmation. Exclude real payments, clinical records and public posting from this rehearsal.

### 7 · Pilot and deployment

7.1 Confirm applicable service, payment, privacy and professional requirements for the target country with accountable specialists. 7.2 Run a limited trial after approval. 7.3 Compare outcomes, errors, human review time and cost against the baseline. Document support, fallback and rollback.

**Decision** — expand, revise or stop based on measured results and unresolved risks.

### 8 · Revenue and external customers

8.1 Define the buyer, deliverable and fee. 8.2 Estimate delivery and support costs. 8.3 Test a paid offer and record whether a buyer would purchase again. Distinguish internal savings from external revenue.

### 9 · Standardize and grow

9.1 Review repeat orders, quality and margins. 9.2 Decide what should remain custom, become reusable or be discontinued. 9.3 Approve hiring or infrastructure expansion against measured demand and capacity.

## Proposed first 30 days

- **Week 1** — review 0.1, responsibilities and existing equipment. Collect management answers and trace one call and archive request. Produce a baseline and shortfall list.
- **Week 2** — select a country for research, compare available products, check communication and payment constraints and interview potential commercial partners. Select one demo and draft a budget.
- **Week 3** — build one fictional workflow, test its failure case and record staff feedback. Reduce scope if access or capacity is limited.
- **Week 4** — present the demo, unresolved risks, budget options and a three- and six-month proposal. Ask management to continue, narrow or stop.

## Six-month outlook

Month 1 covers discovery and rehearsal. Month 2 targets a first usable version. Month 3 tests it with a limited group. Month 4 allows deployment if ready. Month 5 evaluates automation and services for outside buyers. Month 6 reviews economics, external demand and team capacity. Timing starts when the work is authorized and depends on access and results.

## How to maintain this roadmap

For each substage, gather evidence, compare options, recommend, discuss, decide, document, execute and review. Update the affected section and both language editions together. Keep implementation details in the linked product plans. Keep personal negotiations, confidential data and credentials outside this repository.

Maintain the mandate, roles, procurement list, budget, architecture, AI tools, security rules, business research, product priorities, decisions, risks and monthly reviews as evidence becomes available.

**Update format** — Date · substage · status · evidence or decision · owner · unresolved risk · next action.

**31 December 2026 · v0.1** — Initial roadmap recorded. Company planning is at 0.1. The next discussion should confirm the mandate and first measurable outcome.

**31 December 2026 · v0.2** — Integrated the team proposal and revised tests. Stage 0.1 remains open.
