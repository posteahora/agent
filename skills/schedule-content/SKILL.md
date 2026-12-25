---
name: schedule-content
description: >
  Create, schedule and publish social posts across the user's connected networks
  (Instagram, X/Twitter, LinkedIn, Threads, Facebook, TikTok, Google Business and
  more) using the PosteAhora MCP tools. Trigger on "schedule my posts", "post this to Instagram",
  "schedule these posts", "post this to X and LinkedIn", "plan my week of content",
  "publish now", or similar.
---

# Schedule & publish content → PosteAhora

Use this when the user wants real posts created, scheduled, or published across
their connected social accounts. This skill **can publish**, so confirm before
anything goes live (see Guardrails).

## Never ask the user for ids

People name things the way they see them: "my Instagram", "@maria.shop",
"tomorrow at 10", "the Education category", "my Recipes board", "my latest
post". PosteAhora resolves those names itself, so pass them through instead of
asking for an account id, a post id, a UTC time or a category number.

- **Channels by platform.** A channel is `{ "platform": "instagram" }` when one
  account on that platform is connected, or `{ "platform": "instagram",
  "username": "@maria.shop" }` when there are several. An explicit `accountId`
  still works but is never required.
- **Ambiguity comes back as a question.** With several accounts on a platform
  and no `username`, the call fails with a `400` that lists the choices
  (`@handle (accountId …)`). Relay that list to the user, ask which one, and
  retry with their answer as `username`. Never pick one yourself.
- **`list_accounts`** is for showing the user what is connected. You don't need
  to call it before posting.
- **Workspaces.** An API key covers one workspace; a connector can cover several
  (usually separate brands or clients). When it does, pass `workspace` (name or
  id) on every call, ask the user which one if they haven't said, and name the
  workspace when you report back.
- If the user has no connected account for a requested platform, the call says
  so: tell them and skip that channel — don't invent one.
- Publishing needs a **member+ role** in that workspace. If a create/schedule/
  publish call returns `403`, the connector/key is view-only — tell the user
  they need write access (or a key from a workspace where they can post).

## Inputs to gather (ask only what's missing)
- **What to post** — caption/body. Offer to draft it if the user is vague.
- **Which channels** — the platforms the user names, plus the handle only when
  they have several accounts on one platform (the API tells you when).
- **When** — now, or a date/time in the user's own words. Pass it as a local
  wall-clock time without an offset (`"2026-12-05T10:00"`): PosteAhora reads it
  in the user's PosteAhora time zone, or in `timezone` (IANA, e.g.
  `"Europe/Madrid"`) when the user names another zone. Don't convert to UTC
  yourself. It must be in the future.
- **Media** (optional) — a public link goes straight into `mediaUrls`. A file you
  hold or generate goes through **`create_upload_url`** → `PUT` the bytes → use
  the returned `publicUrl`. In ChatGPT, pass a file from the conversation as
  `file` to **`media_import_url`**. Never fabricate media URLs. Aspect ratios,
  per-platform limits and the generation workflow are in
  [references/media.md](references/media.md).
- **Theme** (optional) — if the account has a voice/pillars file, read it first so
  the post sounds like the rest of the feed:
  [references/content-themes.md](references/content-themes.md).
- **Per-platform tweaks** (optional) — shorter text for X, TikTok draft mode, etc.

## Caption formatting (non-negotiable)

The caption is published byte for byte — PosteAhora never re-wraps or trims it.
A wall of text is a formatting mistake, not a platform quirk. Full rules and the
per-platform table live in [references/caption-format.md](references/caption-format.md);
the short version:

- Separate blocks (hook, body, CTA, link, hashtags) with **exactly one empty
  line**. Single line break inside a list. Never 3+ breaks in a row.
- Emit **real line breaks** in the tool argument. A backslash-n written as an
  escape sequence publishes a visible `\n`.
- **No Markdown** — `**bold**`, `- bullets`, `#headings` and `[links](url)` all
  render literally. Use emoji or numbers for bullets. (Discord and Dev.to are the
  exceptions.)
- **Hashtags go inside the caption**, as the last block. The separate `hashtags`
  field is stored but never published — hashtags passed there vanish.
- **No URL in Instagram or TikTok captions** — use "link in bio". URLs are fine
  on every other network.
- Put a short CTA near the top too: TikTok and Instagram truncate in-feed, so a
  CTA buried under the bullets is invisible to most viewers.

One idea, three platforms: keep the substance, change the cut. Long-form with
line-broken paragraphs on LinkedIn, one tight block under 280 on X, hook-first
with the CTA in the opening line on TikTok. That's what "adapted per platform"
means here — not the same paragraph pasted five times.

## Per-platform captions

When one caption can't serve every channel — Threads caps at 500 characters, X at
280, Bluesky at 300 graphemes — pass `platformCaptions` instead of truncating:

```json
{
  "caption": "shared caption",
  "platformCaptions": { "threads": "…under 500…", "twitter": "…under 280…" }
}
```

Overrides apply when the post is scheduled or published (each channel becomes its
own post row). A **draft** stays one row and keeps only the shared `caption`, so
where a draft is involved keep that shared caption within the tightest limit of
the targeted platforms.

## Steps
1. Build the plan: for each post, the caption, the target channels
   (`accountMappings: [{ "platform": "instagram" }, { "platform": "threads" }]`,
   adding `username` only where needed), any `mediaUrls`, and the time.
2. **Show the full plan and get an explicit "yes"** before creating anything.
   Render each caption **exactly as it will publish** — real line breaks, real
   blank lines — so the user approves the actual spacing, not a one-line preview.
   List channels and times alongside it.
3. Create each post:
   - **Publish now:** `create_post` with `status: "published"`.
   - **Schedule:** `schedule_post` with `scheduledAt` (the user's local time,
     plus `timezone` if they named a zone).
   - **Draft only:** `create_post` with `status: "draft"`.
4. **Confirm the time back.** The response echoes `scheduledAt` in UTC and the
   `timeZone` it was read in. Tell the user the time in that zone ("Friday 10:00,
   Europe/Madrid") so a wrong zone is caught now, not after the post goes out.
5. **Watch for `pending_approval`.** If the workspace reviews posts, the reply's
   status is `pending_approval`: nothing goes out until a reviewer approves it.
   Tell the user it is waiting. Never call `approve_post` unless they ask.
6. After creating, confirm with `list_posts` (filter by `status`, `platform` or
   `accountId`) or `get_post_status` and report back: what was
   scheduled/published, to which channels, at what time.

## Platform gotchas

- **Fan-out.** One `create_post`/`schedule_post` call with several
  `accountMappings` becomes **one post row per platform** when scheduled or
  published — seeing N rows for N channels is correct, not a duplicate. Drafts
  are the exception: a draft stays a single row and fans out only when published.
- **TikTok needs an audience.** Always set `privacyLevel`, and ask the user when
  they haven't said who should see the post. Leave out `platformOptions.tiktok`
  and the post can publish **privately** (`SELF_ONLY`), where nobody sees it; send
  the object without `privacyLevel` and it takes the account's widest audience,
  usually public. Use camelCase keys:
  ```json
  { "tiktok": { "privacyLevel": "PUBLIC_TO_EVERYONE", "photoTitle": "≤90 chars",
                "disableComment": false, "disableDuet": false,
                "disableStitch": false, "autoAddMusic": true } }
  ```
  The TikTok photo title is **`photoTitle`** — a `title` key inside
  `platformOptions.tiktok` is ignored, and the post's top-level `title` fills the
  *video* title, not the photo one. Set `autoAddMusic: false` when the video
  already carries its own audio.
- **TikTok media.** Pass `mediaType` explicitly (`"image"` or `"video"`) — it
  decides the photo vs video endpoint. Photos must be **JPEG**; PNG fails with
  `file_format_check_failed`. TikTok only accepts media hosted by PosteAhora: an
  uploaded file already is, and a public link in `mediaUrls` is copied for you.
- **TikTok publishes asynchronously.** Right after its scheduled time the status
  stays `queued` for a few minutes. That is normal — don't report it as a failure
  or retry it; check again with `get_post_status`.
- **YouTube needs a title** (`title`, ≤100 characters), a category and
  `platformOptions.youtube.madeForKids` (`true`/`false`). Ask the user about
  `madeForKids`; don't guess it.
- **YouTube and Pinterest options by name.** `platformOptions.youtube.categoryId`
  takes the category name (`"Education"`, `"Gaming"`, `"People & Blogs"`) as
  well as the number. A Pin needs a board: pass `platformOptions.pinterest.boardName`
  as the user says it (exact name, else a unique prefix) and PosteAhora looks up
  the `boardId`; if no board matches, the error says so — ask the user.
- **Saved settings.** An account's saved defaults (Pinterest board, YouTube
  category, privacy and made-for-kids, TikTok interactions) fill in what you leave
  out; TikTok `privacyLevel` is never saved. To use a preset the user names on
  Instagram, YouTube or TikTok, pass `presets: { "youtube": "Kids channel" }`;
  `list_presets` shows what exists.
- **Verify what landed.** After scheduling, confirm each post's status. A post
  still sitting in `scheduled` with empty `platform_results` well past its
  `scheduledAt` did not go out — surface it to the user rather than assuming it
  will catch up.

## Auto-reply rules (automations)

`create_automation` sets up a comment or DM auto-reply on an Instagram, Facebook
Page, Threads, Bluesky or Mastodon account. Same naming rules as posts:

- Name the account as `platform` (+ `username` when there are several on it);
  `connectedAccountId` is optional.
- To limit a comment rule to particular posts, pass `posts` with what the user
  said: `["latest"]` for the account's newest post, the post link they pasted
  (any form — `/p/`, `/reel/`, share links), or a network post id. PosteAhora
  finds each one among the account's recent posts and sets `mediaScope:
  "selected"` + `mediaIds` itself; the response's `posts` shows which post each
  entry matched — tell the user which post the rule is on.
- `list_account_media` lists an account's recent posts as the network has them
  (including ones published outside PosteAhora), for when the user wants to pick
  from a list. It needs the account's id from `list_accounts`. The ids it returns
  are the network's own, not `list_posts` ids.
- Threads supports only public replies and hiding comments; Bluesky and Mastodon
  only public replies. DMs work on Instagram and Facebook Pages.

Confirm the rule (account, trigger keywords, reply text, which posts) with the
user before creating it — it answers real people.

## Guardrails
- **Publishing is irreversible and outward-facing** — always confirm the final
  plan with the user before calling `create_post`/`schedule_post` with a
  publish/schedule status. When unsure, create a `draft` and ask.
- Never choose between accounts for the user. When a platform has several and
  the user didn't say which, ask (the API's `400` gives you the list) — don't
  fall back to "the first connected account".
- Never invent media URLs, stats, or claims in captions.
- Respect each platform's limits — offer a per-platform caption via
  `platformCaptions` instead of silently truncating.
- Don't pass hashtags in the `hashtags` field expecting them to publish; they go
  in the caption text.
- If one post fails, report which one and continue with the rest.
