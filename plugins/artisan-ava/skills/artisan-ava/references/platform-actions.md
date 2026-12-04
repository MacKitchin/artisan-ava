# Platform actions

Official documentation checked October 8, 2026. Use actual object IDs and visible state for actions.

## Tasks and sending verification

Source: [After campaign launch](https://support.artisan.co/what-happens-after-you-launch-a-campaign).

Enrollment/message preparation may take up to ten minutes. Campaign → Leads shows enrollment, exclusions, sender, email status, and sequence position; it differs from the workspace Leads page. Review mode uses Tasks → Pending → Outbound to approve. Regenerate can rewrite a message with instructions. Approve and send permits scheduling, not immediate delivery. Autonomous mode uses Tasks → Scheduled, where scheduled messages can be inspected/cancelled. Active campaigns can be waiting for generation, approval, sending windows, lead-local hours, or mailbox capacity.

Use bounded refreshes and allow for the preparation window; avoid relaunching to fix an initially empty task list. Only approve/send or enable autonomous replies within the user's outreach authorization. Report previews as previews, scheduled tasks as scheduled, and delivery only when observed. Cancelling one message is different from pausing the campaign.

## Campaign controls and edits

Read [Tool access](tool-access.md) for the documented connector operations and draft/publication limitation. Inspect current status and pending tasks before changing state. For UI actions such as pause, resume, stop, or archive, read the visible confirmation and effect rather than assuming those controls are interchangeable. When requested to pause, pause the specified campaign and verify the status; inspect scheduled tasks to establish what remains queued. Do not promise that already-sent messages are recalled.

For copy/settings updates, re-read the saved draft and the running version where available. Report whether publication remains necessary. If an action response times out, inspect campaign state before retrying. For imports into active campaigns, account for possible enrollment/outreach as soon as the list is attached.

## Signals and website visitors

Sources: [Signals overview](https://support.artisan.co/intro-to-signals), [Signal configuration](https://support.artisan.co/configuring-a-signal-campaign).

Intent signals are selected through Campaigns → New campaign → Intent signals. Source choices depend on the signal. Champion changes require new-company and new-role criteria; investor tracking needs investors; first-hire signals need department/title. Hiring can target the matched person or other employees. Custom AI signals need an event definition, audience, and research cadence. Website visitor campaigns require a connected website plus visitor sources, lookback, and page filters. Webhook import within signal campaigns is documented only for Reach a CRM segment. Check the live Cost per lead contacted breakdown rather than applying a fixed check cost. Published customer PRR ranges are not the current organization's results.

For website connection or tracking changes, refresh [Website visitors](https://support.artisan.co/intro-to-website-visitors) and act only within the requested integration scope.

## Knowledge base

Source: [Knowledge base](https://support.artisan.co/knowledge-base).

Knowledge accepts files, URLs, and text; processing must complete before Ava can use resources. Case studies support URL fetch or supplied content and use instructions. Customer import is deliberate; connecting CRM does not import customers automatically. Answered knowledge gaps become reusable knowledge; objections store response pairs. Inspect Instructions for use and the separate prior-conversation learning control. Avoid repeat uploads while processing and inspect current tabs instead of relying on the page's inconsistent tab count.

Changes to shared knowledge can affect multiple campaigns. Use campaign messaging for a campaign-only request unless shared knowledge changes are authorized. Preserve original evidence and verify processing/readback; do not convert unsupported marketing assertions into company facts.

## Analytics and credits

Source: [Analytics](https://support.artisan.co/analytics).

Account analytics includes Overview, Messaging, Deliverability, Dialer, Credits, and Broadcast; campaign analytics includes Overview, Messaging, and Dialer. Capture date range, filters, grouping, scope, and metric definitions. Campaign Messaging → Top conversation drivers compares results by message type, step, personalization, CTA, feature, and social proof. Credits exposes balance, grant, usage, and transactions. Deliverability distinguishes current capacity from capacity after warmup.

Report observed rates with available denominators; do not mix account and campaign results or compare mismatched periods. Viewing capacity does not authorize purchasing mailboxes, seats, or phone numbers. A request for a one-time report does not authorize recurring monitoring.
