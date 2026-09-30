---
name: uphex
description: Work with UpHex through its MCP tools - find agency clients, campaigns, templates, and leads; pull Meta and Google ad performance; diagnose ad-account and connection problems; and prepare, confirm, and track campaign launches. Use whenever the user asks about their UpHex agency, clients, ad results, leads, or launching or editing campaigns.
---

# UpHex

## Ids come from search, never guesses

Every UpHex tool takes numeric ids (`client_id`, `template_id`, `campaign_id`).
Resolve them first: `client_search` for a client name, `template_search` for a
template, and `client_campaign_list` for a client's campaigns. Never invent
an id or reuse one from an old conversation. A `Client not found` or `Template not found` result means the id
is outside this user's agency; re-search instead of retrying.

## Read before you write

- Answer performance questions with `campaign_performance`, `ad_performance`,
  `adset_data`, and `client_lead_stats`. State the date range you used.
- Before any launch or edit, show the user `template_details`,
  `ad_account_resources`, and `template_validation` so they can see the
  template, ad account, Facebook Page, and prerequisites that will be used.

## Launching campaigns (real spend)

1. Call `campaign_launch_prepare` with the resolved ids, platform, campaign
   type, budget, and `launch_mode` (`"draft"` if the user wants nothing to
   deliver yet).
2. Show the returned plan: client, template, ad account, budget, warnings,
   `launchable`, and `expires_at`. Do not proceed unless `launchable` is true.
3. Only after the user explicitly confirms, call `campaign_launch` with just the
   returned `plan_id`. Do not mix raw launch fields with `plan_id`.
4. The first response means queued, not live. Poll `campaign_launch_status`
   with the same `plan_id` until terminal. On failure, call
   `campaign_launch_errors` and relay the customer explanation and recovery step.
5. If a confirm call times out, check `campaign_launch_status` first and retry
   with the same `plan_id`. Never prepare a second plan for the same launch.

## Scopes and errors

- `Tool X requires mcp:write scope`: the user connected read-only. Tell them to
  reconnect UpHex and approve `mcp:write`. Do not retry.
- `403 Subscription inactive`: the agency's UpHex subscription is not active.
  That is an account fact, not a transient error.
- Other write tools (template create/update, audience changes, outreach,
  `ai_image_generate`) change live data. Confirm the target and content with
  the user before calling them.
