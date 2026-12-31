---
name: advnt-farm
description: Inspect TikTok, Instagram, X, and YouTube performance, check publishing queues, edit product profiles, and run warmup or publishing flows on physical iPhones via Advnt Farm's MCP server and REST API.
---

# Advnt Farm

Connect to the remote Streamable HTTP MCP server at `https://advnt.co/api/mcp` using header `Authorization: Bearer advnt_YOUR_API_KEY`.

Create an organization API key in your Advnt Farm dashboard (`Organization Settings -> API`). Every tool call is scoped to that organization.

## Read tools

- `list_accounts`: list managed accounts with synced/generated post counts and aggregate performance
- `get_account_strategy_context`: read an account's audience, product profile, CTA, language, creator voice, and synced-data readiness
- `extract_product_profile`: draft a product profile from a public HTTP(S) URL or pasted description without saving
- `analyze_performance`: compare phone-read platform metrics (completion rate, watch time, drop-off slide, search queries, comment words) across cohorts
- `get_publishing_queue`: inspect queued posts (including each post's saved `sound` and `aiGenerated` disclosure flag), phone readiness and blockers, active jobs, and recent publishes
- `list_flows`: list supported phone flows, parameters, 30-day run history, and phone readiness
- `get_phone_task_status`: check status, timing, and errors for a background phone task by job ID

## Write tools (act immediately on real phones; confirm before calling)

- `save_product_profile`: replace an account's product profile immediately
- `run_flow`: start a phone flow (`warmup`, `publish_post`, `open_profile`, `comment_latest`, `engage_post`, `engage_user`, `quote_post` on X, `custom`, `scout_feed`, or `collect_post_metrics`). Calling `publish_post` with `allowPost: true` publishes for real. Pass optional `sound` or `aiGenerated` on `publish_post` to override the post's saved sound or AI disclosure flag.
- `cancel_phone_task`: cancel an active phone task and any open command batch immediately

## In-app sound (`sound`)

Both `run_flow` (`publish_post`) and the REST API (`POST /api/v1/posts`, `POST /api/v1/content`, `POST /api/v1/folder-posts`) accept an optional `sound` string (1–100 plain US-ASCII characters) on **TikTok** (video & carousel/photo posts) and **Instagram** (Reels & feed posts); ignored on **Stories**, **X**, and **YouTube**.

- **Set `sound: "<query>"`** to search and attach an in-app track. On **TikTok videos**, picking a sound mutes original audio so the TikTok sound replaces it.
- **Leave blank / omit `sound`** (or pass `sound: ""` on `publish_post` or `files[].sound` to clear a saved sound) to keep pure original audio.

See `https://advnt.co/docs/api#using-sound` for details.

## AI disclosure (`aiGenerated`)

Both `run_flow` (`publish_post`) and the REST API (`POST /api/v1/posts`, `POST /api/v1/content`, `POST /api/v1/folder-posts`) accept an optional `aiGenerated` boolean (default `false`). When `true`, the phone turns on the native AI disclosure switch before submitting on **TikTok** (video & carousel/photo posts), **Instagram** (Reels & feed posts), and **YouTube Shorts** (ignored on **X** and **Stories**).

- **Turn ON (`aiGenerated: true`)** when the post contains **realistic** AI-generated or heavily altered people, faces, voices, or scenes a viewer could mistake for real footage (e.g. AI UGC talking heads, photorealistic AI avatars, cloned human voices) — leaving realistic AI unlabeled risks recommendation / For You feed suppression.
- **Leave OFF (`aiGenerated: false`, default)** for real camera footage, screen recordings, clearly stylized content (cartoons, 3D animations, motion graphics, slide decks), or minor AI edits (captions, color grading, cropping, script help).

See `https://advnt.co/docs/api#when-to-use-aigenerated` for details.

## REST API publishing

To publish finished media directly or add items to auto-post folders, use the REST API at `https://advnt.co/api/v1` (`POST /api/v1/posts`, `POST /api/v1/content`, `POST /api/v1/folder-posts`).

Full documentation: `https://advnt.co/docs/mcp` and `https://advnt.co/docs/api`.
