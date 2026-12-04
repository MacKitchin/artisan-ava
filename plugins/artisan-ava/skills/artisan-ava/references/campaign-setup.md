# Campaign setup

Official documentation checked October 8, 2026. Inspect live controls before applying these summaries.

## Campaign and sender readiness

Source: [Quickstart](https://support.artisan.co/getting-started/launch-first-campaign).

Select the campaign type that matches the requested relationship: cold outbound, warm outbound, cross-sell/upsell, website visitor, or intent signals. Data sources vary by type; cross-sell/upsell excludes Artisan's B2B and local databases. Launch prerequisites include a connected primary mailbox, sender signature and booking link, and available credits. Secondary mailboxes may need approximately two weeks of warmup. Enrollment happens progressively and charges credits per enrolled lead, rather than per sequence step. Inspect the maximum 30-day credit cost and estimated runway before launch.

Source: [Outreach channels](https://support.artisan.co/getting-started/connect-your-mailbox).

Sender settings live under Profile → Settings → Outreach channels. Check the primary mailbox, signature, booking link, and daily mailbox limit. The documented primary-mailbox maximum is 100 emails/day; Artisan recommends 50 or fewer. Treat this as provider guidance, not the user's chosen volume. Disconnecting a mailbox interrupts associated campaigns and reply/meeting detection. Campaign Settings → Advanced → Mailboxes can exclude primary-mailbox sending. Dialer work requires a seat and phone number; a human call step does not mean Ava calls autonomously.

## Sequence

Source: [Sequence](https://support.artisan.co/create-a-sequence).

Choose a template or build ordered steps using Email, Manual task, and Human call. Each step after the first has a delay in hours or days. Email steps can use Ava-generated or supplied copy, lead variables, and attachments. Inspect whether Polish before sending is enabled because it allows Ava to adapt supplied copy. Manual tasks appear on the sender's Tasks page. Human call steps queue calls for a human using a configured Dialer. Verify the selected template and read back every step, delay, channel, and copy mode before launch.

## Messaging

Source: [Messaging](https://support.artisan.co/build-messaging-for-your-campaign).

Messaging can be generated from URLs, supported files, or instructions, or written manually. Configure language, offering, pain/solution pairs, proof, customers/case studies, CTA, and coaching. Persona filters override base messaging for matching leads; review the Default persona for unmatched leads. Personalization modes are Lite, Deep, and Agentic, with increasing research depth and live research in Agentic. Inspect Global coaching and relevant imported variables. Check sign-off against the signature to avoid duplicated names. Tone, length, final-message behavior, and subject casing are editable. Review actual previews for truthful claims and sensible variable fallbacks.

## Settings and launch

Source: [Campaign Settings](https://support.artisan.co/configure-campaign-settings).

Inspect approval mode, autopilot reply behavior, senders and ordered assignment rules, daily prospect limit, sending window/timezone, weekends/skipped dates, recycling, and exclusions. Approval mode queues outbound messages for review; turning it off permits autonomous sending after launch. Autopilot can reply and book meetings. Recycling repeats unanswered sequences and uses credits. Global DNC exclusion can be disabled per campaign, so confirm it is applied. Manual/Dialer steps can depend on task completion. UI settings changes can affect leads already in progress; contrast this with the connector's documented draft-only edits by inspecting saved/published state.

Before an authorized launch/publication, verify the concrete campaign identity, audience sample/count and exclusions, sender readiness, steps/copy, review/autopilot controls, schedule, and live volume/cost estimate. Summarize these in a compact review if user approval is still needed. Then re-read status after the action and use [Platform actions](platform-actions.md) to verify enrollment and tasks. Draft mode, review mode, and paused status are different states.
