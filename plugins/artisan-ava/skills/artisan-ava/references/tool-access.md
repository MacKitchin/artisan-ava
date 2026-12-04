# Tool access

Official source: [Artisan connector documentation](https://support.artisan.co/claude-connector), checked October 8, 2026.

Artisan documents an early MCP connector at `https://api-dashboard.artisan.co/mcp`. Its published setup is for Claude, with account sign-in and organization selection, rather than an API key. This does not establish that a Codex connector is installed or authenticated. The documented capabilities include prospect search, list creation/enrichment/export, campaign drafts, targeting/messaging/sequence/settings edits, readiness checks, pause/resume/stop/rename/archive, identity, and credit balance. Enrichment uses credits; enrichment/export are asynchronous.

The documented connector cannot launch or publish campaigns. Sequence, messaging, and settings edits are saved as drafts, including for running campaigns; publication occurs in Artisan. Keep this distinction in the handoff and verify actual tool behavior.

## Use the available route

1. Discover available Artisan tools or search the plugin catalog if available. Inspect actual input/output schemas; do not invent tool names from the capability list.
2. With connected tools, read identity/organization, credits, and the requested object before mutations. Inspect draft and live state separately where exposed.
3. When a required capability is absent, use available browser/computer-use tools with the user's authenticated Artisan session. Reuse the user-selected tab when supplied; otherwise use [Artisan dashboard](https://dashboard.artisan.co). Confirm organization and object in the UI.
4. If login is required, let the user complete sign-in. Never obtain passwords, OTPs, or session cookies from files or ask for secrets in chat. Do not alter Codex MCP configuration or grant integration permissions merely to complete an ordinary campaign task.

If asked to connect the MCP server, explain that the official setup instructions target Claude. Use supported Codex configuration and authentication instructions available in that environment; verify the connection rather than promising compatibility from the URL alone. A skill installation itself creates neither a connection nor account access.

When a tool cannot launch/publish, report that limitation or use the UI within the user's authorization. Do not substitute undocumented dashboard endpoints, direct database writes, or webhook lead ingestion for campaign-control capabilities.
