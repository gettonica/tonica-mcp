# Tonica MCP Server

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Tonica](https://gettonica.com/en/pro)** — the booking, CRM, and business management platform for salons, barbershops, spas, clinics, and studios.

Connect your Tonica business account once via **OAuth 2.1 + PKCE** and manage appointments, free slots, clients, services, pricing, revenue reports, SMS/email campaigns, reviews, and your online booking website directly from AI assistants.

- **MCP Endpoint:** `https://gettonica.com/mcp` (Streamable HTTP)
- **Protocol Versions:** `2025-11-25`, `2025-06-18`, `2025-03-26`
- **Authentication:** OAuth 2.1 with `S256` PKCE, Dynamic Client Registration (`/oauth/register`), and Client ID Metadata Documents (CIMD)
- **Tools & UI:** 78 typed tools (explicit `readOnlyHint`, `idempotentHint`, `destructiveHint`, `openWorldHint`) + 5 interactive MCP App UI resources
- **Live in Claude Directory:** [Tonica on Claude](https://claude.ai/plugins/id/plugin_01WWhaCsMLnJGQcmFNFk9PvL)

---

## Quick Connect

No API keys, no local installs, and no manual token management. MCP access is included at no extra cost in both the 14-day free trial and active Tonica subscriptions.

### Claude
Install directly from the **[Claude Directory](https://claude.ai/plugins/id/plugin_01WWhaCsMLnJGQcmFNFk9PvL)** or add `https://gettonica.com/mcp` as a custom connector and sign in with your Tonica owner account.

### ChatGPT, Meta Muse, Google Gemini, OpenBot & MCP Clients
Add the remote Streamable HTTP MCP server URL:

```text
https://gettonica.com/mcp
```

When prompted, sign in on `https://gettonica.com/conectare`, select your salon, choose **Read-only** (`read`) or **Read & Write** (`read write`), and approve. You can revoke access anytime from **Tonica Settings › Integrations**.

---

## Technical Endpoints & Discovery

| Resource | URL |
| --- | --- |
| Streamable HTTP MCP endpoint | `https://gettonica.com/mcp` |
| OAuth Authorization Server Metadata (RFC 8414) | `https://gettonica.com/.well-known/oauth-authorization-server` |
| OAuth Protected Resource Metadata (RFC 9728) | `https://gettonica.com/.well-known/oauth-protected-resource/mcp` |
| Agentic Resource Discovery (ARD v0.91) | `https://gettonica.com/.well-known/ard.json` |
| Dynamic Client Registration (RFC 7591) | `https://gettonica.com/oauth/register` |
| Token Revocation (RFC 7009) | `https://gettonica.com/oauth/revoke` |
| LLM Documentation Index | `https://gettonica.com/llms.txt` |

---

## Capabilities & Tool Classification

### 1. Read-only (`scope: read`)
Retrieves salon data without modifying state or sending messages. Supports read-only OAuth connections.

- **Schedule & availability:** `get_business_overview`, `list_appointments`, `find_free_slots`, `list_waitlist`
- **Clients & CRM:** `find_clients`, `get_client_profile`, `show_client_card`, `list_client_labels`
- **Revenue & analytics:** `get_business_summary`, `list_reports`, `run_report`
- **Settings, catalog & loyalty:** `get_business_settings`, `get_settings_overview`, `get_team_and_catalog`, `list_reviews`, `get_loyalty_program`, `get_referral_program`
- **Messaging & campaigns:** `get_message_text`, `list_sent_messages`, `list_campaigns`, `get_campaign_draft`
- **Booking website:** `get_site_overview`, `list_site_photos`

### 2. Standard Write (`scope: write`)
Creates or updates internal records, service catalog, hours, team shifts, campaign drafts, or unpublished website drafts without sending outbound messages or publishing the live site.

- **Clients & waitlist:** `create_client`, `update_client`, `remove_waitlist_entry`
- **Services & catalog:** `create_service`, `update_service_details`, `set_service_price_and_duration`, `set_service_variants`, `create_category`, `update_category`, `set_catalog_order`, `set_service_photo`, `archive_service`
- **Team, schedule & rules:** `add_team_member`, `update_team_member`, `set_team_day`, `set_opening_hours`, `add_closed_days`, `remove_closed_days`, `create_offer`, `update_offer`, `update_business_details`, `set_booking_rules`
- **Automation & campaign drafts:** `set_message_setting`, `set_message_text`, `set_loyalty_program`, `set_referral_program`, `save_email_campaign_draft`, `save_personal_email_campaign_draft`, `save_sms_campaign_draft`, `stop_campaign`
- **Website draft editor:** `update_site_text`, `add_site_section`, `set_site_section_visibility`, `move_site_section`, `remove_site_section`, `set_site_price_list`, `update_site_cards`, `create_site_page`, `update_site_page`, `delete_site_page`, `set_site_menu`

### 3. Sensitive Write (`scope: write`, confirmation recommended)
Triggers customer-facing or irreversible actions (sending booking/cancellation notifications, campaigns, public review replies, or publishing the live website).

- `create_booking`, `move_booking`, `cancel_booking`, `accept_booking_request`, `decline_booking_request`, `set_visit_status`, `add_waitlist_entry`, `reply_to_review`, `send_email_campaign_test`, `send_campaign`, `publish_site`

### Interactive MCP App UI Resources (5)
Clients that support `text/html;profile=mcp-app` render interactive views alongside tool responses:
- `ui://tonica/schedule-v9.html` — Daily/multi-day appointment schedule
- `ui://tonica/slots-v9.html` — Available booking slots picker
- `ui://tonica/client-v9.html` — Client CRM profile card
- `ui://tonica/summary-v9.html` — Period revenue & occupancy summary
- `ui://tonica/change-v9.html` — Confirmation card for applied changes

---

## Security, Rate Limits & Privacy

- **Multi-tenant isolation:** Every OAuth token is bound to a single owner-approved business tenant.
- **Least privilege:** Separate `read` and `write` OAuth scopes.
- **Rate limits:** 60 requests/minute and 3,000 requests/day per connected account (HTTP `429` with `Retry-After: 60`).
- **EU hosting & GDPR:** Hosted in Germany, Finland, and France; operated by **Tonica Software S.R.L.** (Bucharest, Romania).

---

## Links & Support

- **Website:** https://gettonica.com/en/pro
- **MCP Technical Reference:** https://gettonica.com/en/pro/features/meta-muse#mcp-spec
- **Privacy Policy:** https://gettonica.com/en/privacy
- **Terms of Service:** https://gettonica.com/en/pro/terms
- **Support:** contact@gettonica.com

*Note: This repository contains public documentation and registry metadata for Tonica's hosted MCP server. The Tonica platform source code is proprietary.*
