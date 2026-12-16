<p align="center"><img src="assets/logo.svg" width="64" height="64" alt="Context Memo"></p>

# Context Memo

Connects Claude or Cursor to [Context Memo](https://contextmemo.com), so the agent can read and act on your brands: AI visibility reports, prompt results, competitor share, AI bot traffic, memos, and landing pages.

The plugin adds one hosted MCP server, `https://contextmemo.com/api/mcp`. There is nothing to install locally and no API key in this repo. Each person signs in with their own Context Memo account.

## Requirements

- A Context Memo account. Sign up at [contextmemo.com/signup](https://contextmemo.com/signup) with a work email address.
- At least one brand set up in that account. If you connect before setting one up, the sign-in page links to brand setup. Finish it, then click Connect again in Cursor.
- A new brand's reports fill in as its first scans finish, so visibility and prompt results are sparse on day one.

## Sign in with Claude

When you connect this MCP server, the Context Memo sign-in page can show **Continue with Claude**. Use it to create a Context Memo account or sign in with the Claude account you already use. Your Claude profile must use a work email; personal addresses are not accepted. If you are new, you name your first brand, then approve which brands and tools this connection may use on the consent screen.

## Setup

### Claude

1. Add **Context Memo** from the Claude connectors directory, or install this plugin. Its server is in `.mcp.json`.
2. Click **Connect** and sign in to Context Memo in the window that opens.
3. Choose the brands and permissions this connection may use, then approve.

### Cursor

1. Install **Context Memo** from the Cursor Marketplace.
2. Open **Customize** in Cursor and click **Connect** on the `contextmemo` server.
3. Sign in to Context Memo in the window that opens.
4. Choose the brands and permissions this connection may use, then approve.

You can see and revoke connections any time in Context Memo under **Settings → Connected Apps**.

## Using it

Ask the agent in plain language. It starts with `list_brands` to find the brand id, then calls the tool it needs.

- "What's our AI visibility this month, and which competitors are gaining share?"
- "Which prompts do we lose to competitors, and what content gaps explain it?"
- "Draft a memo that answers our weakest prompt."
- "Duplicate our pricing landing page and update the hero copy."

## Tools

Which tools appear depends on the permissions you approve when connecting. Read tools are always on. Tools marked with a permission appear only when you switch it on.

| Area | Tools |
| --- | --- |
| Brands | `list_brands`, `get_brand_summary`, `get_brand_context`, `get_integration_status`, `get_pitch_context` |
| Visibility and reporting | `get_visibility_report`, `get_prompt_results`, `get_competitor_share`, `get_content_gaps`, `get_ai_traffic`, `get_search_console_summary`, `get_memo_performance`, `get_page_performance`, `export_dataset`, `list_offers`, `list_recommendations`, `list_reports`, `get_report_schedule`, `get_weekly_recap_preview`, `get_monthly_report_preview`, `get_daily_brief` |
| Funnel | `get_funnel_canvas`, `get_funnel_problems`, `get_funnel_search_queries`, `list_funnel_views`, `probe_hubspot_deal_amount` |
| Memos | `list_memos`, `get_memo`; Edit memos: `update_memo`, `publish_memo`, `unpublish_memo`, `set_memo_redirect`; Spend credits: `create_memo_draft` |
| Landing pages | `list_pages`, `get_page`, `list_page_versions`, `get_preview_url`, `get_widget_spec`, `export_deck`; Edit pages: `create_page`, `update_page`, `duplicate_page`, `add_section`, `update_section`, `remove_section`, `upload_page_asset`, `restore_page_version`, `convert_to_freeform`, `apply_freeform_layout`, `apply_page_feedback`, `create_presentation`; Publish pages: `publish_page`, `set_page_share_link` |
| Threads | `list_threads`, `get_thread`, `get_thread_results`, `get_simulation_cohort_rollup`; Spend credits: `start_free_thread`, `create_thread_checkout` |
| Outbound | `list_campaigns`, `get_apollo_filters`, `find_contacts`; Edit pages: `propose_campaigns`, `save_campaigns`, `research_accounts`, `draft_case`, `approve_case`, `import_contacts`, `set_campaign_sender`, `set_campaign_send`, `build_cohort`, `draft_cohort_emails`, `mark_message_copied`, `find_accounts`, `import_found_accounts`, `reveal_contacts`, `find_contact_emails`; Publish pages: `lock_cohort`; Spend credits: `run_campaign_thread` |
| Calls, leads, and deals | Read calls and leads: `list_leads`, `get_chat_activity`, `list_calls`, `get_call`, `list_deals`, `list_funnel_records`, `list_accounts`, `list_cohorts`, `export_cohort`, `get_campaign_progress`, `get_campaign_canvas`, `get_campaign_links`, `get_contact_links` |

Read calls and leads and Publish pages cannot be on in the same connection.

### Outbound and opt-outs

Context Memo never sends email or LinkedIn messages. Outbound tools research accounts, find contacts, and draft messages for you to review. You send them yourself, by hand from your own mailbox or through your own sequence tool such as Salesloft, and that sender handles unsubscribe links and opt-out requests. Before sending, add an opt-out line to each message, remove anyone who has opted out, and follow the email laws that apply to you, such as CAN-SPAM, CASL, and GDPR. Contacts come only from lists you import or Apollo searches you approve, and drafts go only to addresses not marked invalid.

No tool sends your conversation or its history to Context Memo. Tools receive only the arguments shown in each call.

Every tool is annotated as read-only or not, so the client asks before running anything that changes data. A tool that spends AI credits first returns its estimated cost, and the agent runs it only after you approve that cost in the chat.

## Privacy and support

- Privacy policy: [contextmemo.com/privacy](https://contextmemo.com/privacy)
- Terms: [contextmemo.com/terms](https://contextmemo.com/terms)
- Support: [stephen@contextmemo.com](mailto:stephen@contextmemo.com)

## License

MIT
