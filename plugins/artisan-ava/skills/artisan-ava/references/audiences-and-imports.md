# Audiences and imports

Official documentation checked October 8, 2026. Preserve input files and source IDs so import results can be reconciled.

## Prospect search and list attachment

Source: [Find leads](https://support.artisan.co/find-leads).

Use the main search for plain-language ICP discovery; the search inside filter results is for person/company lookup. Distinguish People from Companies search. Inspect title exact-match and past-role inclusion: these can materially change who matches. Industry parents include child industries; keyword Any versus All changes matching. Named-account targeting accepts company names, domain CSV, or CRM lists, followed by people filters. Compare sample records and result counts with the user's actual audience before saving.

Source: [Cold outbound campaign](https://support.artisan.co/cold-outbound-campaign).

Sources include B2B/local data, CSV, CRM, webhook, and existing lists. Multiple compatible lists merge into one audience with contact-level deduplication. This does not establish deduplication across other campaigns. Inspect existing campaign activity and exclusions before adding leads to a running campaign.

## CSV imports

Source: [CSV as a data source](https://support.artisan.co/csv-as-a-data-source).

| CSV type | Minimum identifier | Campaign use |
| --- | --- | --- |
| People | Email address | Can attach directly |
| Companies | Website | Save as account list, then find people |
| Local businesses | Website | Can attach directly |

Map columns to Artisan fields and retain useful custom context for Messaging → Personalizations. Multiple CSVs of the same type are permitted; People and Local businesses cannot share a campaign. All types can be saved as lists for review/enrichment first. Do not invent contact identities for company rows.

Before upload, inspect headers, identifier completeness, duplicate identifiers, and source meaning. Preserve a review set for incomplete/ambiguous records. After import, reconcile accepted, rejected, and duplicate counts where available; do not equate uploaded rows with reachable or enrolled leads.

## CRM imports

Source: [CRM as a data source](https://support.artisan.co/crm-as-a-data-source).

HubSpot supplies contact/company lists; Salesforce supplies Contact/Lead and Account/Company views. People can enter campaigns; account/company lists require finding people first. Contact records should have email and first name. Both static and dynamic CRM lists continue syncing; a static source is not necessarily a frozen Artisan audience. Inspect source object/list, filters, membership, and sync behavior before launch.

Do not change CRM configuration or records to facilitate an import without that scope. For integration changes, consult the current [Salesforce setup](https://support.artisan.co/salesforce-setup) or [HubSpot setup](https://support.artisan.co/hub-spot-setup) guide as relevant.

## Webhook ingestion

Source: [Webhook documentation](https://support.artisan.co/webhook-documentation).

Webhook sources are documented for cold, warm, and cross-sell/upsell campaigns. Obtain the campaign-specific endpoint, key, and request snippet from Targeting → Webhook configuration. Map email as required; map custom fields deliberately. Check for new payloads opens preview/mapping, and repeated submissions add records. Mapped custom fields can be selected under Deep/Agentic personalization. The documented limit is 10 requests/minute per campaign.

The guide lists successful receipt as 202 but also states an immediate 200 response; processing is asynchronous. Verify receipt, validation metrics, and errors rather than assuming a status proves enrollment. Use the generated snippet for authentication; the guide alone does not establish a header contract. Keep keys in secure local credential storage and out of chat/artifacts. Do not automatically replay an uncertain POST: inspect Received/Valid/Errors and preview first. A webhook imports leads; it is not a general campaign-management API.

## Qualification and exclusions

Source: [Targeting page](https://support.artisan.co/targeting-page).

Inspect list preview and source. AI qualification requires every configured criterion to pass; preview results before applying. Missing evidence can qualify or disqualify depending on the configured fallback. Targeting's documented check cost differs from signal-campaign guidance; use the live cost breakdown. Contacted means contacted at least once in that campaign, while disqualified can include bounce, enrichment, or exclusion reasons.

Source: [Configure DNC](https://support.artisan.co/configure-dnc).

Manage Ava → Guardrails → DNC accepts email, company domain, and phone identifiers, plus list imports. Domain exclusion covers associated people; email exclusion applies across channels, and phone exclusion matters for Dialer steps. Imported lists display their name/count. Account-level CRM suppression can cover other employees at customer/open-deal companies; contact-only suppression may not. Confirm identifier type, membership, source, and global-versus-campaign effect. Do not turn off DNC as a workaround for low enrollment. For CRM-specific suppression configuration, read [CRM DNC](https://support.artisan.co/crm-dnc).
