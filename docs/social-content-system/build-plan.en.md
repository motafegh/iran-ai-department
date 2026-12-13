# AI social content system build draft

[Persian version](build-plan.fa.md) · [System design](design.en.md) · [Diagrams](diagrams.en.md)

**Version 0.2 · 12 December 2026**

Set up a brand once. The system researches topics, assembles complete posts, and brings them to a review inbox. A person approves the posts they want. The system publishes those versions at the chosen times and records the result. This draft tracks the work required to make that routine repeatable.

## Progress at a glance

| Stage | What we will be able to do | Status |
| --- | --- | --- |
| **0. Define the first version** | Agree on the workflow, starting assumptions, and success measures | Design baseline drafted |
| **1. Brand setup and research** | Save a brand and generate a ranked, sourced list of topics from it | Ready to build |
| **2. Automatic draft production** | Turn selected topics into reviewable Persian carousels | Planned |
| **3. Human review and publishing rehearsal** | Approve exact versions, schedule them, and verify delivery to a test publisher | Planned |
| **4. Live Instagram publishing** | Connect a test account and verify one approved post publishes at its scheduled time | Planned |
| **5. Recurring operation and improvement** | Run consecutive batches and measure human work, quality, and publishing results | Planned |

Use the numbered substages to track work. For each one, the check describes what we should be able to show. The end-of-stage demonstration exercises those pieces together before we move on to the next dependent stage.

## Stage 0 · Define the first version

### Substages

- [x] **0.1 Define the first use case.** Start with one brand, Persian, Instagram, and image carousels. A fabricated brand profile can be used to build and test local functions. A real destination is needed at Stage 4.
  - **Check** — The first workflow, format and test inputs are specified in this draft.
- [x] **0.2 Map the operator's two screens.** **Brand Setup** holds the audience, objective, tone, approved facts, sources, media, reviewer and time zone. **Review & Schedule** shows the final assets, caption, evidence, approval status, planned time and publication result.
  - **Check** — A person can follow the intended path from setup to review from the screen descriptions.
- [x] **0.3 Assign the decisions.** AI proposes and produces. The operator owns the brand settings, approvals and corrections. The publishing worker uses the approved version and destination. Use an appointed specialist where the brand's own policy calls for one.
  - **Check** — An open question has an owner, including who decides what may go live.
- [x] **0.4 Set starting assumptions.** Start batches manually and use up to three posts as a provisional test setting. Use the existing machine for the first local build. Model choice, paid tools, team roles, weekly cadence and the publishing account can be decided as the relevant stages arrive.
  - **Check** — We can start Stage 1 with a fabricated profile and approved test inputs.
- [x] **0.5 Define success before building.** Track human minutes per approved post, material revisions and the outcome of scheduled publications. Track model and media costs when incurred.
  - **Check** — We know which figures to collect in Stage 5 to compare against manual production.

**Starting implementation assumption.** A small local Python web app, a database and a background worker. Keep model providers replaceable.

**Done when** we can explain what the first version produces, which decisions need a person, and how we will demonstrate it. These are design decisions. Performance is measured during implementation and operation.

## Stage 1 · Brand setup and research

**Deliverable.** A working Brand Setup screen and a **Run research** action. The action produces ranked topic suggestions with a short rationale and source links.

### Substages

- [ ] **1.1 Save the brand profile.** Build an editable form for the brand's audience, objective, tone, allowed and excluded topics, approved facts, source references and defaults. Show what is still missing when a run cannot start.
  - **Check** — Save, change and reopen a profile after restarting the app. A value shown on screen matches the saved value.
- [ ] **1.2 Assemble the research brief.** Load the saved profile and recent topics when the operator clicks **Run research**. Give each run its own record with the profile version, date and source list.
  - **Check** — Editing the profile affects the next brief. The earlier run still shows the brief it actually used.
- [ ] **1.3 Collect and retain evidence.** Begin with brand-approved inputs and public sources the workflow is allowed to use. Keep the link or input reference, retrieval date, and the text or facts that support each relevant claim. Log a source failure alongside any sources that can still be read.
  - **Check** — Run with a usable source and an unavailable source. Source references stay inspectable and the unavailable source is visible.
- [ ] **1.4 Generate and rank topics.** Have AI propose topics using the brief. For each one, store the audience question, angle, proposed format, rationale and links where a claim needs evidence. Rank using relevance to the objective, available evidence and overlap with recent posts.
  - **Check** — The operator can explain why a topic ranked higher. Flag an unsupported claim, thin evidence and a repeated idea.
- [ ] **1.5 Show results and select topics.** Display ranked ideas and evidence in a compact results view. Save the selected topics for Stage 2 and preserve the original ranking.
  - **Check** — Open a saved batch, select a topic and then reopen an earlier run without changing its results.

**First working session.** Build and prove 1.1 and the profile-to-brief path in 1.2. The checkpoint is a saved brand profile that survives a restart and supplies a retained research brief. Topic generation follows in the same Stage 1 workstream.

**Done when** we can run the system twice from the same saved profile, and changing one brand instruction affects a later run while the earlier run remains available for comparison. Check a normal source and a missing-source case. The demonstration is the working research flow and retained evidence.

## Stage 2 · Automatic draft production

**Deliverable.** Select researched topics and receive ready-to-review Persian posts with rendered slides, editable copy, a caption and alt text.

### Substages

- [ ] **2.1 Turn a topic into a production brief.** Take the selected research topic, attached evidence, audience and brand writing rules. Set an objective and an ordered slide outline.
  - **Check** — A production brief traces back to its research run and shows what the post should communicate.
- [ ] **2.2 Draft the Persian copy.** Generate a hook, slide text, a caption and alt text. Use an editable structure and keep references for factual statements that require support.
  - **Check** — Every slide and attachment has a corresponding entry and one slide can be revised independently.
- [ ] **2.3 Select or generate assets.** Use approved photographs, reusable artwork or an eligible image provider. Record the source or generation provenance, and show when an asset is missing or still being produced.
  - **Check** — Inspect the provenance of each delivered asset and see which specific asset needs attention after a failed job.
- [ ] **2.4 Render the carousel.** Combine the text and assets using a repeatable layout with Persian right-to-left typography. Save a preview and ordered output files.
  - **Check** — Persian text reads in the correct direction and file dimensions, slide order and clipping are verified on the rendered output.
- [ ] **2.5 Validate and save the draft.** Check missing text or images, output format, source references where needed and asset provenance. Save each draft revision with its caption, alt text and files. Allow the affected job to be retried on an incomplete render.
  - **Check** — One failed asset holds its post for review without making other posts unusable. A repaired revision can be opened or exported as a complete package.

**Done when** a second batch from the same setup produces new rendered posts through the same workflow. Deliberately fail one asset and verify the resulting error is actionable and the other posts remain usable.

## Stage 3 · Human review and publishing rehearsal

**Deliverable.** An operator can revise and approve posts, pick a date and time, and see an approved version delivered to a local test publisher.

### Substages

- [ ] **3.1 Build the review inbox.** Show the exact rendered slides, caption, sources, destination and proposed time. Let an operator review several posts in one place.
  - **Check** — The operator sees the same assets and ordering as the downloadable post package.
- [ ] **3.2 Support edits and review decisions.** Add edit, request changes, and approve actions. A revision note can send one post back through production. Record who made the decision and when.
  - **Check** — An operator approves two posts and returns another to production, with a record of all three decisions.
- [ ] **3.3 Bind approval to the version and destination.** Store the approved content revision, account and approver. A meaningful change to media, copy or destination returns the post for review. Keep approved files available for manual handoff.
  - **Check** — Change copy after approval and verify the old scheduled job cannot publish the new revision. Repeat with a destination change.
- [ ] **3.4 Schedule approved posts.** Show the agreed time in the brand's time zone, save the underlying timestamp, and provide cancel and reschedule actions. Persist the job through a restart and keep publishing status visible.
  - **Check** — The correct approved version reaches the local publisher at the test time. A cancelled job stays cancelled after restart.
- [ ] **3.5 Rehearse delivery failures and recovery.** Use a controlled publisher that can return confirmed success, retryable failure, or an uncertain result. Record attempts and reconcile unknown outcomes before retrying. Keep one job for one approved publication even when a request is repeated.
  - **Check** — Test double submission, a restart, a failed delivery and an unknown outcome. Confirm one local receipt per successful publication and a clear **Needs attention** state when unresolved.

**Done when** we can demonstrate the full review and scheduling sequence with a controlled destination. Test post approval, a revision that invalidates approval, restart recovery, and a repeated job. Verify the scheduled job references the right account and version.

## Stage 4 · Live Instagram publishing

**Deliverable.** One verified scheduled post on a business-owned or designated Instagram test account.

### Substages

- [ ] **4.1 Confirm the live prerequisites.** Identify the designated test account and its owner. Verify current official publishing permissions, supported media and any platform review or hosting dependencies. Have the account owner connect it through the official flow.
  - **Check** — The connected identity matches the intended test account and the required permission is visible. Credentials stay outside the model workflow and logs.
- [ ] **4.2 Connect the publisher and preflight a post.** Use the same job shape tested locally. Validate the approved media, caption, destination and time against the live connector. Surface missing permission, inaccessible media and expired authorization before scheduling where detectable.
  - **Check** — The interface shows the platform account, version and readiness. Practice the error paths with controlled inputs.
- [ ] **4.3 Schedule and publish one approved post.** Once the owner has approved the post and time, enable its scheduled delivery. Store the platform response, media ID or permalink, and timestamps.
  - **Check** — The approved version publishes through the scheduler to the intended account at the expected time. Record actual delivery time.
- [ ] **4.4 Verify the platform result.** Read the live post and compare the caption and image order against the approved package. If the result is uncertain, reconcile through the platform or hold it for operator review.
  - **Check** — A verified post link or media ID and a matching visible post are available. An unresolved job shows the reason and remains visible for follow-up.

**Done when** the published post is verifiable and the system records a clear outcome. This is the first stage that requires a real account and approval to publish there.

## Stage 5 · Recurring operation and improvement

**Deliverable.** A brand can run two consecutive scheduled content batches, with a record of operator effort and outcomes.

### Substages

- [ ] **5.1 Turn on recurring research and production.** Configure a batch cadence, maximum posts per run, and a place to see drafts and exceptions. Record the profile and source dates used by each run.
  - **Check** — Two consecutive batches start on schedule. A missing input produces a visible exception with a way to resume.
- [ ] **5.2 Establish a comparable manual baseline.** Time an equivalent manual batch using the same format, number of posts and review criteria. Record preparation, creation, review and corrections with the same definitions for both workflows.
  - **Check** — Baseline and AI-assisted runs can be compared on human minutes per approved post. Keep provider costs and manual review time visible as separate figures.
- [ ] **5.3 Measure running quality and reliability.** Record material revisions, approvals, scheduled jobs and confirmed deliveries. Include failures, unresolved jobs and review time, including time on items that do not get approved.
  - **Check** — The report explains which denominator is used and where time or quality was lost.
- [ ] **5.4 Feed observations into the next brief.** Bring recent post history and available channel results into a new topic brief. Mark missing or low-volume evidence and separate observed performance from model suggestions.
  - **Check** — Open the new brief and trace one suggested topic back to an earlier post or observed result.
- [ ] **5.5 Decide the next investment.** Identify the largest measured bottleneck. Use it to decide whether to improve research, visuals, review or scheduling before introducing another brand, format or channel.
  - **Check** — Record a recommendation tied to the two-batch results and the evidence still missing.

**Done when** two consecutive batches can be evaluated for human time, revision quality and publication reliability. Reels, additional networks and more brands become candidates for the next cycle based on what actually limits the workflow.

## How we keep the draft current

At the end of each work session, record the stage, what was demonstrated, the evidence link or commit, and any decision that changed. Check off work after its acceptance example runs. Keep incomplete checks on the active stage so the next session has a clear starting point.

| Progress log | Result | Next |
| --- | --- | --- |
| **12 December 2026** | Defined the staged build, first configuration and acceptance examples | Build Stage 1. Save a brand, run research, show sourced topics, and rerun after a profile change. |
| **12 December 2026 · v0.2** | Expanded every stage into numbered, checkable substages | Start 1.1 and 1.2. Save a brand profile, generate a retained research brief, and verify both can reopen. |
| **13 December 2026 · English design workshop** | [Substage 1.1 design](brand-profile.en.md) and [visual examples](diagrams.en.md) cover creative permissions, timely opportunities and localization. No software acceptance checks performed. | Confirm Chashni's creative limits and review coverage. The implementation checkpoint remains 1.1 and 1.2. |
| **13 December 2026 · Substage 1.1 discussion** | Agreed on hybrid review, example-based calibration, scored preferences and human guidance. Added a [question register](questions.en.md) across all stages. Design only. | Walk through the [CEO interview](creative-authority.en.md) and test conflicting answers before finalizing setup fields. Software checks remain open. |
