# Learning hub: product plan and build spec

Dec 19, 2026 · @Tejas

## Summary

The learning hub is one place that holds everything Tejas means to learn from (videos, PDFs, books, podcasts, LinkedIn posts, courses, assignments and side projects), grouped into learning paths, with a tick box on each item. Open it in any spare moment and it shows the next thing to do on each path, so the starting point never has to be rediscovered.

Version 1 is a web app for one user. It will be built later in a separate Claude Code project, using this doc as the spec.

Decisions already made:

- **Stack:** Next.js (TypeScript) on Vercel, with Supabase for Postgres, login and file storage.
- **Capture:** paste a link in the app, or share a link from the phone into the installed app (PWA share target).
- **AI:** none in v1. AI features come in a later version.
- **Design:** reuse the look of the Forward Deployed AI Engineer path page: week cards, tick boxes, progress bars, Spectral and Inter type, an ultramarine accent.
- **First content:** the 12-week [Forward Deployed AI Engineer path](https://claude.ai/artifact/Jai5oZpyn5GE1EAgpigtcA) is imported as the first of three learning paths, with all 78 items.
- **Two more paths:** Product skills (expert advice by skill area, 29 items) and Business case studies (Indian, global, and small and local businesses, 25 items), both curated, link-checked and shipped as seed files.
- **Built for more users later:** every row is owned by a user and protected by row-level security from day one. That keeps accounts (v2) and public paths (v3) open without a rewrite.

Building the hub also doubles as practice for weeks 1 and 2 of the FDE path: a deployed Next.js app with a real database.

## Problem and goals

Today, learning resources are scattered across YouTube’s Watch later, LinkedIn saves, downloaded PDFs, browser tabs and chat histories. Every free slot starts with working out where things stand, so progress is slow and plans like the 28-day plan stall early.

Goals for v1:

1. **Next item in under 10 seconds.** Opening the app shows what to do next on each active path, filtered by how much time is free.
2. **Capture in under 15 seconds.** Saving a link from a laptop or a phone takes one paste or one share, and nothing else.
3. **Everything in one place.** Videos, PDFs, books, podcasts, posts, courses, assignments and projects all live in the same list, with tick boxes.
4. **Visible progress.** Each path and each section shows how much is done, like the week bars on the FDE path page.

Success after 30 days of use:

- The app is opened in at least 5 sessions a week.
- The inbox (unsorted saves) is cleared at least once a week.
- The FDE path moves forward each week, with no week reading 0%.
- No learning resources are being saved anywhere else.

## Users and phases

V1 has one user, Tejas, and is built to be used daily before anyone else sees it. Accounts and public paths come only after each earlier phase has earned its place.

*Diagram: Each phase opens only after the one before has proved itself (roadmap · 4 phases, 3 gates)*

V1 is the only phase in scope now. The design choices that keep later phases cheap, such as user-owned rows, RLS, `is_public`, `slug` and a portable seed format, are already in the v1 schema.

## v1 features and user stories

V1 ships when every Must row works on a laptop and a phone. Should rows can follow in the same month. Later rows are listed only so v1 doesn’t block them.

| Feature | User story | Priority |
| --- | --- | --- |
| Sign in | As the only user, I sign in with an email magic link, and nobody else can create an account. | Must |
| Learning paths | I create paths (AI engineering, Product, and so on) with a title, a description and an order. | Must |
| Sections | Inside a path, I group items into sections such as weeks or modules, each with a goal line. | Must |
| Resources | I add an item with a title, link, type, estimated minutes, path, section and notes. | Must |
| Tick off | I tick an item done in one tap, and path and section progress updates straight away. | Must |
| Up next | The home screen shows the next 3 open items on each active path, and I can filter by free time (15, 30, 60 minutes, any). | Must |
| Paste a link | I paste a URL, and the type and title fill in automatically before I save. | Must |
| Share from phone | On Android, I share a link from YouTube, LinkedIn or Chrome into the installed app, and it lands in my inbox. | Must |
| Inbox | Saves with no path wait in an inbox, where I file them into a path and section later. | Must |
| Import starter paths | One button imports the three starter paths: the 12-week FDE path (78 items), Product skills (29) and Business case studies (25), from the seed files. | Should |
| Upload a PDF | I upload a PDF, it is stored privately, and it opens from the item. | Should |
| Search and filters | I search titles and notes, and filter by type, status or path. | Should |
| Export | I download all my data as JSON for backup. | Should |
| Reorder by drag | I drag items and sections to change their order. | Later |
| Streaks and weekly review | I see a weekly summary of what I finished and my streak. | Later |

## Data model and Supabase schema

Three tables carry everything: **paths** hold **sections**, and sections hold **resources**. A resource with no path is an inbox item. Every row has a `user_id` with row-level security, so v2 accounts need no migration. `is_public` and `slug` sit unused in v1 so that v3 sharing is a feature, not a schema change.

```sql
-- paths: a learning track such as "AI engineering" or "Product"
create table paths (
  id          uuid primary key default gen_random_uuid(),
  user_id     uuid not null default auth.uid() references auth.users on delete cascade,
  title       text not null,
  description text,
  slug        text,
  position    int  not null default 0,
  archived    boolean not null default false,
  is_public   boolean not null default false,          -- v3
  created_at  timestamptz not null default now()
);

-- sections: weeks or modules inside a path
create table sections (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null default auth.uid() references auth.users on delete cascade,
  path_id    uuid not null references paths on delete cascade,
  title      text not null,
  goal       text,
  position   int not null default 0,
  created_at timestamptz not null default now()
);

-- resources: anything to watch, read, listen to or do
create table resources (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null default auth.uid() references auth.users on delete cascade,
  path_id    uuid references paths on delete set null,      -- null = inbox
  section_id uuid references sections on delete set null,
  title      text not null,
  url        text,
  kind       text not null default 'article' check (kind in
             ('video','pdf','article','linkedin','book','podcast','course','repo','assignment','project','other')),
  minutes    int,                                            -- estimated time
  status     text not null default 'todo' check (status in ('todo','doing','done')),
  notes      text,
  file_path  text,                                           -- Supabase Storage key for uploads
  source     text,                                           -- 'paste' | 'share' | 'import' | 'manual'
  position   int not null default 0,
  done_at    timestamptz,
  created_at timestamptz not null default now()
);

create index on resources (user_id, path_id, section_id, position);
create index on resources (user_id, status);

-- row-level security: each user sees only their own rows
alter table paths     enable row level security;
alter table sections  enable row level security;
alter table resources enable row level security;
create policy own_paths     on paths     for all using (user_id = auth.uid()) with check (user_id = auth.uid());
create policy own_sections  on sections  for all using (user_id = auth.uid()) with check (user_id = auth.uid());
create policy own_resources on resources for all using (user_id = auth.uid()) with check (user_id = auth.uid());

-- private bucket for PDFs: files live under <user_id>/...
insert into storage.buckets (id, name, public) values ('files', 'files', false);
create policy own_files on storage.objects for all
  using (bucket_id = 'files' and (storage.foldername(name))[1] = auth.uid()::text)
  with check (bucket_id = 'files' and (storage.foldername(name))[1] = auth.uid()::text);
```

Rules the app keeps:

- Ticking an item sets `status = 'done'` and `done_at = now()`. Unticking sets it back to `todo` and clears `done_at`. `doing` marks the item currently in progress, at most one per path.
- Progress is a live count of done items over all items for a path or section. It is never stored.
- “Up next” for a path is its open items ordered by section position, then item position.

## Screens and UI

The app has six screens. All of them reuse the design of the [FDE path page](https://claude.ai/artifact/Jai5oZpyn5GE1EAgpigtcA), so Claude Code should open that page first and copy its CSS tokens and components.

| Screen | Route | What it shows |
| --- | --- | --- |
| Home: Up next | `/` | Free-time chips (15, 30, 60 min, any). One block per active path showing its progress bar and next 3 open items, each with a tick box. Inbox count with a link to the inbox. |
| Path | `/paths/[id]` | Header with stats (percent done, items, hours, projects), the bar strip by section, filter chips by type, a Hide done toggle, and collapsible section cards with goal, items and a notes box. Same layout as the FDE page. |
| All paths | `/paths` | Every path with its progress bar. Create, rename, archive and reorder paths. |
| Add | `/add` | Paste-a-link form, also the target for phone shares. URL, auto-filled title and type, minutes, path and section (default: Inbox), notes, optional PDF upload. |
| Inbox | `/inbox` | Unsorted saves, newest first, each with a quick “File to path and section” control. |
| Item | `/r/[id]` | Edit every field, open the link or file, write notes, delete. |

Design tokens taken from the FDE page:

- **Type:** Spectral 500 for headings, Inter 400, 500 and 600 for body text. Body 16px, headings 22 to 52px.
- **Colour:** light theme uses white `#ffffff`, ink `#14110f`, ultramarine accent `#1d2bd8`, tint `#f3f4f7`, rule `#e3e5ea`. Dark theme uses background `#0d0e18`, ink `#ecebf2`, accent `#8a93ff`. Both follow `prefers-color-scheme`.
- **Components:** stat row, a bar strip with one bar per section, rounded collapsible cards (`details`) with a 4px progress line, a chip row for filters, type tags (Assignment in ink, Project in accent, others in tint), and 22px tick boxes in the accent colour.
- **Mobile first:** tap targets of at least 44px, 16px inputs, and every screen usable at 360px wide, since most quick sessions will be on the phone.

## Capture: paste a link or share from the phone

Both ways of saving end on the same Add screen, with the fields already filled in. One tap on Save files the item into the Inbox, or into a path if one is chosen.

1. **The link arrives.** It is either pasted into `/add` or shared from another app. Android opens `/add?title=…&text=…&url=…`, and many apps put the link inside `text`, so take the first `https://` URL found in `url` or `text`.
2. **Detect the type** from the URL (rules below). Ask the user only when nothing matches.
3. **Fetch the title.** A server route `/api/meta?url=` calls YouTube oEmbed for YouTube links. For other pages it reads `og:title` or `<title>`, with a 5-second timeout. If that fails (LinkedIn often blocks it), it falls back to the shared `title`, then the domain name. It only runs for signed-in users and only fetches `http(s)` URLs.
4. **Save.** Path and section default to Inbox, and `source` is set to `paste` or `share`.

| URL looks like | Type |
| --- | --- |
| youtube.com, youtu.be | video |
| linkedin.com | linkedin |
| ends in .pdf, or an uploaded file | pdf |
| github.com | repo |
| open.spotify.com/episode, podcasts.apple.com | podcast |
| amazon.\*/dp, goodreads.com, books.google | book |
| anthropic.skilljar.com, coursera.org, deeplearning.ai | course |
| anything else | article |

The phone share needs a PWA: a web manifest with a `share_target`, a minimal service worker, and icons at 192px and 512px. This is the manifest entry:

```json
{
  "name": "Learning hub",
  "short_name": "Learn",
  "start_url": "/",
  "display": "standalone",
  "theme_color": "#1d2bd8",
  "background_color": "#ffffff",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ],
  "share_target": {
    "action": "/add",
    "method": "GET",
    "params": { "title": "title", "text": "text", "url": "url" }
  }
}
```

Web share targets work on Android with Chrome, once the app is installed from Chrome’s menu (Add to Home screen). iPhones don’t support them, so on iOS the workaround is an Apple Shortcut in the share sheet that opens `https://<app>/add?url=<shared URL>`.

## Tech stack and architecture

The whole app is one Next.js project on Vercel. Supabase handles login, the database and PDF storage. Both have free tiers that cover one user.

*Diagram: One Next.js app on Vercel talks to Supabase for login, data and files (v1 architecture · Next.js on Vercel, Supabase)*

Every request goes through middleware that checks the session. Writes go through server actions straight into Postgres, where row-level security limits each query to the signed-in user. Only `/api/meta` makes calls to outside sites.

| Layer | Choice | Why |
| --- | --- | --- |
| Framework | Next.js, latest version, App Router, TypeScript | One codebase for pages, server actions and API routes, and the default on Vercel |
| Styling | Plain CSS ported from the FDE page | The design already exists. No UI library to learn |
| Data access | `@supabase/ssr` with server actions | Session in cookies, no separate API layer to maintain |
| Database | Supabase Postgres with row-level security | Multi-user ready from day one |
| Auth | Supabase magic link plus an `ALLOWED_EMAILS` check | No passwords. Locked to one email in v1 |
| Files | Supabase Storage, private bucket, signed URLs | PDFs stay private |
| Installable app | Web manifest and a small service worker, no library | Enables the Android share target |
| Hosting | Vercel (app), Supabase (data), both on free plans | Push to GitHub to deploy |
| Tests | One Playwright smoke test: sign in, add, tick, share URL | Catches broken flows before each deploy |

## Starter content: three learning paths

The hub starts with three learning paths, each a seed file in the `learning-hub-path/v1` format. All three files are saved with this plan in the AI Engineering learning project. Copy them into the repo at `seed/`.

| Path | Organized by | Sections | Items | Seed file |
| --- | --- | --- | --- | --- |
| Forward Deployed AI Engineer | 12 weeks in 3 phases | 12 | 78 | `fde-path.seed.json` |
| Product skills | Skill area: discovery, strategy, metrics, execution, growth, AI product management, leadership | 7 | 29 | `product-skills.seed.json` |
| Business case studies | How to read a business, then Indian companies, global companies, and small and local businesses | 4 | 25 | `business-case-studies.seed.json` |

Product skills and Business case studies are libraries, not schedules: work through their sections in any order. Each path mixes videos, podcasts, PDFs, articles and books with assignments and at least one project. Links were checked on 19 December 2026. Books have no link.

The FDE path’s details are below. The other two files follow the same format.

Sources Claude Code can use:

- **Seed file (primary):** `fde-path.seed.json`, in the format below. The “Import starter paths” button reads it.
- **Live page (design and cross-check):** [Forward Deployed AI Engineer path](https://claude.ai/artifact/Jai5oZpyn5GE1EAgpigtcA). Its HTML holds the same data in a `const W=[...]` array, plus every CSS token and component to copy. Claude Code can read it with the claude-artifacts tools, or Tejas can paste the HTML into the repo.

Seed format (`learning-hub-path/v1`). One file holds one path; minutes are estimates:

```json
{
  "format": "learning-hub-path/v1",
  "path": { "title": "Forward Deployed AI Engineer", "description": "12 weeks at about 10 hours a week..." },
  "sections": [
    {
      "title": "Week 1: Claude API primitives and your dev setup",
      "goal": "Call Claude from code and understand tokens, context windows, cost and structured output.",
      "phase": "Phase 1 · Foundations",
      "items": [
        { "title": "Karpathy, \"Deep Dive into LLMs like ChatGPT\" (first 90 minutes...)", "url": "https://www.youtube.com/watch?v=7xTGNNLPyMI", "kind": "video", "minutes": 120 }
      ]
    }
  ]
}
```

Import rules:

- Create one path, then one section per entry, keeping their order in `position`. Store `phase` in front of the section’s goal (for example “Phase 1 · Foundations. Call Claude from...”), or add a `phase` column later.
- Create items with `source = 'import'` and `status = 'todo'`.
- Running the import twice must not create duplicates: skip it if a path with the same title already exists.
- Ticks made on the FDE artifact page are not carried over. That page keeps its own progress, so tick the finished items once after importing.

Any future path uses the same format. Write a seed file by hand, or build the path up by filing items from the inbox.

## Build plan for Claude Code

V1 is seven milestones, each small enough for one Claude Code session and each ending in something deployed. At about 10 hours a week it takes 2 to 3 weeks. Don’t start a milestone until the previous one works on the live Vercel URL.

1. **M0, Setup.** Create a Next.js app (App Router, TypeScript), a Supabase project and a Vercel project linked to GitHub. Set the env vars `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `ALLOWED_EMAILS`. Add a `CLAUDE.md` pointing to this doc.
   - Done when: a blank page is live on Vercel.
2. **M1, Auth and schema.** Run the schema SQL. Add magic-link sign-in with `@supabase/ssr`, middleware that sends signed-out users to `/login`, and a check against `ALLOWED_EMAILS`. Turn off open sign-ups in Supabase.
   - Done when: only Tejas’s email can sign in, and another email gets refused.
3. **M2, Paths and items.** Build the All paths and Path screens: create paths and sections, add and edit items, and tick them off with an instant (optimistic) update. Port the FDE page’s CSS.
   - Done when: a path with 2 sections and 5 items can be created, ticked and reloaded on a phone.
4. **M3, Import the starter paths.** Add the seed importer and the “Import starter paths” button.
   - Done when: the three paths show 12, 7 and 4 sections with 78, 29 and 25 items, and running the import again adds nothing.
5. **M4, Home: Up next.** Show the next 3 open items per active path, the free-time chips, and the inbox count.
   - Done when: after ticking an item on the Path screen, Home shows the next one.
6. **M5, Capture.** Build `/add` with `/api/meta`, type detection and the Inbox screen. Add the PWA manifest, service worker and icons for the share target.
   - Done when: sharing a YouTube video and a LinkedIn post from an Android phone puts both in the inbox with correct types.
7. **M6, Polish.** PDF upload to private storage, search and filters, JSON export, empty states, and a dark-theme check.
   - Done when: a week of real use goes by without falling back to another tool.

First prompt to give Claude Code in the new project:

```text
Read PLAN.md (exported from the Learning hub plan doc) and the three seed files in seed/.
Open the design reference https://claude.ai/artifact/Jai5oZpyn5GE1EAgpigtcA and copy its CSS tokens and components.
We are building v1 for a single user: Next.js App Router + TypeScript on Vercel, Supabase for auth, Postgres and storage.
Start with milestone M0, then stop and show me what to run and configure.
Rules: use RLS on every table, server actions for writes, no AI features in v1, mobile first.
```

To make PLAN.md, export this doc as Markdown from its menu.

## Later phases and open questions

After v1, the work splits into AI help for one user (v1.5), accounts for other people (v2) and public discovery (v3). The phases diagram above shows the order and the gate before each one.

What each later phase adds:

- **v1.5, AI help.** Auto-suggest the path, type and minutes when saving. A “What next?” picker for the time I have. Summaries of videos and PDFs, and a quiz after finishing an item. Uses the Claude API, with an eval set built from my own filing decisions.
- **v2, Accounts.** Open sign-up, onboarding with starter paths to choose from, profile and settings, plus import and export of `learning-hub-path/v1` files so paths can be shared as files. RLS is already in place, so this is mostly onboarding and limits.
- **v3, Discovery.** Public paths at `/u/<handle>/<slug>` using `is_public` and `slug`. Browse and search other people’s paths, fork a path into your own account (copying items, not progress), and see which resources appear in the most paths. This needs moderation and a report button before launch.

Open questions:

- [ ] Product name and domain. Could it live under Gotez?
- [ ] Which Product learning path comes second, and who writes its seed?
- [ ] Should notes stay per item, or also get a per-section journal like the FDE page’s week notes?
- [ ] How should progress on the FDE artifact page be moved over: ticked by hand once, or through a one-off import?
- [ ] Is a Telegram bot for capture worth adding in v1.5 for iPhone use, instead of an Apple Shortcut?
