---
name: artisan-ava
description: Create and manage campaigns, prospect lists, messaging, outreach tasks, and performance checks in the Artisan platform with Ava. Use for Artisan-specific work through connected tools or the Artisan browser interface.
---

# Artisan / Ava

Carry out the user's requested Artisan operation and verify the resulting account state. This skill supplies product guidance; account access comes from an authenticated connector or browser session.

## Choose the operation and access route

Read only the reference needed for the current task:

- [Tool access](references/tool-access.md): connector discovery, account identity, browser fallback, and connector limitations.
- [Campaign setup](references/campaign-setup.md): campaign type, sequence, messaging, senders, delivery controls, and launch review.
- [Audiences and imports](references/audiences-and-imports.md): prospect search, CSV/CRM/webhook imports, qualification, and DNC.
- [Platform actions](references/platform-actions.md): outreach review, live campaign controls, signals, knowledge base, and analytics.

Resolve the current user and organization before writing. Match an existing campaign or list by its observed ID/link and name; resolve ambiguous matches before editing. Inspect current status, saved settings, audience, and pending drafts. Reuse an intended existing draft rather than creating duplicates.

Prefer available Artisan tools with observed schemas. Otherwise use the authenticated UI at https://dashboard.artisan.co through the available computer-use/browser tools. Follow those tools' own instructions and inspect current controls; documentation labels are navigation hints, not selectors. If access is missing, finish the local campaign brief, copy, or import preparation that is possible, then state the exact access needed. Do not claim that a local brief is a saved Artisan campaign.

## Preserve action scope

A request to create this skill grants no platform action. In subsequent use, preserve the user's requested scope:

- Draft creation and draft edits do not authorize launch, publication, message approval, or automatic replies. For a draft-only request, leave the campaign unlaunched.
- Launch, publish, resume, approve/send, and autonomous outbound/reply settings can produce outreach. Proceed when the user has authorized that operation for the concrete audience, content, sender, timing, and relevant cost. Honor authorization already established; do not ask again merely because this skill is loaded.
- Before a missing authorization is requested, complete the authorized preparation and present the concrete campaign or change for review. Include the settings that determine what can send and whether publishing affects an active campaign.
- For imports, enrichment, qualification, or recycling, inspect the live credit estimate and act within the user's budget/scope. Do not invent a credit allowance. Some reads or searches can also incur charges; inspect the tool's declared side effects.
- Apply requested pauses or cancellations promptly. Do not replace a pause with stop/archive, or change workspace-wide DNC, mailbox connections, CRM sync, seats, purchases, or knowledge to fix a single campaign unless that broader operation is authorized.

## Make the result reviewable

Use supplied or existing verified business context. Resolve only missing decisions that materially affect execution: objective and offer, audience/source, exclusions, sender, CTA, sequence, schedule/timezone, review/autopilot mode, and volume/credit limits. Preserve configured values unless the task calls for changes. For a new draft, keep outbound approval enabled and autopilot replies disabled until the user chooses otherwise; do not silently alter an existing campaign's controls.

Build or edit through the relevant reference. Sample the selected audience and generated messaging against the requested ICP, source facts, and exclusions. Keep unverified claims out of outreach. Account/company lists require finding reachable people before sequencing them. Evaluate the launch-readiness controls exposed by the tool or UI; report unmet prerequisites rather than fabricating them.

After each material write, re-read the object and confirm its ID, status, changed fields, and whether changes are draft or published. A successful request or click alone does not establish delivery, enrollment, or publication. Record background job IDs and verify completion before reporting results.

On an uncertain write outcome, inspect state before retrying. Do not blindly repeat creation, import, enrichment, webhook submission, launch, or sending. Stop the affected operation if identity is ambiguous, scope/cost exceeds authorization, or state remains unknowable; continue independent preparation.

Report what changed with a campaign/list link or ID, the saved state, relevant counts/cost, and remaining blockers. Distinguish active from sending, scheduled from delivered, and imported from qualified/enrolled. Use the live definitions and date range for metrics.

## Documentation freshness

References summarize official Artisan documentation checked on October 8, 2026. Refresh the relevant linked page when UI/tool behavior differs or an action depends on a current limit. Discover additional pages through https://support.artisan.co/llms.txt; pages also expose `.md` versions. Resolve discrepancies using current tool schemas, UI state, and cost estimates, and disclose unresolved differences.
