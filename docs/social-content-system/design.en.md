# AI social media content system

[Persian version](design.fa.md) · [Build plan](build-plan.en.md) · [Diagrams](diagrams.en.md)

**Working design · 12 December 2026**

Set up a brand once. On a regular schedule or on demand, the system researches topics, assembles finished posts and puts them in a review inbox. A human looks at the final assets and approves or requests changes. The system schedules and publishes the approved version, logs the result, and uses available performance data to suggest the next batch.

## The operator's workflow

1. **Set up a brand.** Enter its audience, goal, services or products, tone, approved facts, trusted sources, asset library, recurring cadence, time zone and account owner. Add publishing rules and name a reviewer. Set a limit on the number of drafts and paid generations per batch. A marketer can change these settings without changing code.
2. **Generate a batch.** Start manually or from a weekly schedule. The system loads the brand profile, recent content and allowed inputs. AI ranks topic ideas with reasons and sources, selects up to the configured count, and produces complete drafts within the brand's topic policy. A draft includes slide text, illustrations or approved photos, caption, alt text and a proposed time. The review view shows the rendered result as a follower would see it.
3. **Review once per batch.** The operator browses ready posts, checks important claims against the attached sources, and selects the posts to approve. They can edit copy, move the time, or leave a revision note. AI can rerender an individual post from that note. Configure a specialist reviewer for a brand or topic that requires one. The operator handles this from the same inbox.
4. **Publish and learn.** With an eligible connected account, the publisher sends the approved version at the assigned time. The operator sees the account, status and verified post link or published media ID. When account insights are available, the system records the metrics chosen for that brand and uses observations alongside recent content history in the next research brief. Label thin evidence and distinguish AI hypotheses from observations.

## What runs under the hood

| Component | Responsibility | Main input and output |
| --- | --- | --- |
| **Brand profiles** | Keep the sources, visuals, permissions, goals, rules and history for each business together. | Brand profile → brief for a specific batch |
| **Research and planning worker** | Search allowed public sources and read approved account inputs such as analytics exports or staff-written FAQs. Record links and dates, extract useful evidence, and flag gaps. Check proposed topics against recent posts. | Brief and sources → ranked backlog and selected topics |
| **Production worker** | Use configurable models for Persian writing and media creation. Compose final graphics from templates so Persian text stays editable and renders correctly. | Topic and assets → versioned draft and rendered files |
| **Validation and review** | Check dimensions, incomplete text, duplicate themes, missing source links for factual claims and asset provenance. A second model may flag concerns. The assigned person decides what is publishable. | Draft → request for changes or approval of a precise version and destination |
| **Publishing worker** | Wait for the planned time, publish via the official integration, save the platform response, and reconcile uncertain results before retrying. | Approved version and scheduled job → publication receipt or reviewable failure |
| **Reporting** | Record available reach, saves, clicks or inquiries against the goal. Compare like formats and suggest topics to test next. | Publication receipts and available metrics → weekly summary and research inputs |

Keep the model away from publishing credentials. Give the publishing worker a small job payload with an approved version ID and a brand account ID. Editing copy or media after approval creates a new revision that goes back to review. Two people approving the same post or a job being restarted should still create one publishing job. When the result of a network request is unknown, check the platform before attempting another publication. Keep the approved caption and ready-to-upload files available if a channel cannot publish. Meta documents professional-account publishing and token permissions, and Meta Business Suite has native scheduling as an interim option. [Meta Instagram API](https://www.postman.com/meta/instagram/collection/6yqw8pt/instagram-api) · [Meta Business Suite](https://business-auth.facebook.com/business/learn/lessons/make-ig-posts)

## The first build

**Scope.** One brand, one language, one channel and one post format. Use a Persian Instagram carousel as the starting configuration. Build two views, Brand Setup and Review & Schedule. Use a small Python web app with a database for profiles, sources, revisions and jobs, and a background worker for repeatable actions. Start on existing hardware with a local text model or another eligible provider that passes a Persian quality check. Test image generation independently against a template plus brand asset option. LM Studio can run downloaded models offline. OpenAI’s API supported-country list omits Iran, so verify eligibility in the team’s and client’s operating environment before selecting hosted services. [LM Studio](https://lmstudio.ai/docs/app/offline) · [OpenAI](https://developers.openai.com/api/docs/supported-countries)

| Build order | What we can verify |
| --- | --- |
| **1. Repeatable research and drafting** | A saved profile can generate a second batch on demand without rebuilding the setup. Every draft has a rationale, source links where needed, editable copy, rendered slides and alt text. Changing the brand instructions changes the next batch. |
| **2. Review and scheduling** | Approve several posts from one inbox. A changed asset needs fresh review. The right version and destination land in the scheduler. Simulate an outage and restart to check the queue and downloadable fallback. |
| **3. One live test connection** | Connect a business-owned test account and verify one approved post at its scheduled time. Record the platform ID or link. Check that retries and an unanswered request cannot cause duplicate posts. |
| **4. Recurring operation and measurement** | Run two consecutive batches and compare human minutes per approved post, number of revisions and publishing outcomes. Use the results to decide whether to add reels, another channel or a paid provider. |

The first business question is whether one operator can prepare and approve a batch with less hands-on work and acceptable quality. Track time spent in setup, review, revisions and exception handling. Compare with the time to produce equivalent posts manually. Treat the choice of three posts per batch as an optional test setting, with no committed budget, cadence or account yet.
