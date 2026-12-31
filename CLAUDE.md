# Indent

A social network for IT people: long articles in the style of Substack plus short notes, in one feed. AI helps readers understand, find and check content. It does not write for authors.

**Status:** design phase. No application code exists yet, so the structure below is the agreed target, not what is on disk. Do not scaffold or write application code until the owner asks for it.

## Working agreement

- Reply to the owner in Vietnamese. Code, UI text, comments, commits and repo docs are in English.
- This repo is **public**. Never commit secrets, API keys, `.env` files or personal data. Put variable names only in `.env.example`.
- Commit and push only when asked.
- Aim for near-production quality: validation, error handling, tests and migrations are part of a feature, not a follow-up.
- Build in phase order (see Features). Do not create folders or tables for a later phase early.
- The full business requirements (Vietnamese) are in a private doc owned by the project owner. If this file and that doc disagree, ask.

## Stack

| Area | Choice |
| --- | --- |
| Monorepo | pnpm workspaces + Turborepo, TypeScript |
| Web | Next.js, Tailwind, shadcn/ui, TanStack Query |
| Editor | Tiptap, Shiki for code highlighting |
| API and worker | NestJS, BullMQ |
| Data | PostgreSQL + pgvector, Drizzle, Redis |
| Auth | Better Auth: GitHub, and email + password |
| Realtime | Server-Sent Events |
| AI | Claude API. Haiku 5.5 (`claude-haiku-5-5`) by default, Sonnet 5.6 (`claude-sonnet-5-6`) as fallback for Ask Indent |
| Hosting | VPS outside AWS running Docker, with Postgres on the VPS. Selected AWS services alongside |

Proposed, not confirmed: Caddy, S3 + CloudFront for images, S3 backups, SES for email, Terraform for the AWS part, GitHub Actions, Sentry.

Check current official docs before writing code against Claude, Better Auth, Next.js or Tiptap. Do not rely on memory for their APIs.

## Repository structure (target)

```
apps/
  web/                  Next.js
    src/app/            routes only: (main) (auth) (editor) settings
    src/features/       posts, feed, comments, profile...
    src/components/ui/  shadcn components
    src/lib/            API client, query setup, auth client
    e2e/                Playwright
  api/                  NestJS, one app with two entrypoints
    src/main.ts         HTTP API
    src/worker.ts       BullMQ worker, separate container from the same image
    src/modules/        auth users posts feed social media
                        phase 2: notifications trending
                        phase 3: moderation ai search
    src/common/         config, guards, rate limit, errors
    test/               integration tests against a real Postgres
packages/
  db/                   Drizzle schema, migrations, seed
  contracts/            Zod schemas and types for requests and responses
  editor/               Tiptap extensions, JSON to plain text
  config/               shared tsconfig and eslint
infra/                  docker, caddy, terraform, scripts (backup, restore)
docs/
```

### Boundaries

1. `web` never imports `db`. All data goes through the API.
2. `packages/*` never import from `apps/*`.
3. A module calls another module through its service, not its tables. Exception: `feed`, `trending` and `search` may read across tables for speed.
4. Request and response shapes live in `contracts`, and both sides import them.
5. Organise by feature. Controller, service, job and unit test for a feature sit together.

Next.js reserves folders starting with `@` for parallel routes. For author pages at `/@huy`, use a `[handle]` segment and check for the `@` in code.

## Features

IDs match the business requirements. Use them in specs and PR descriptions.

**Phase 1, Core**
- ACC-01 GitHub login · ACC-02 email + password, verification, reset · ACC-03 choose a handle on first login · ACC-04 profile, avatar, light/dark · ACC-05 delete account · ACC-06 invite-only sign-in
- PUB-01 Article · PUB-02 Note · PUB-03 autosaved drafts · PUB-04 edit and delete · PUB-05 hashtags · PUB-06 Restack and Quote
- DIS-01 Following feed · DIS-02 Explore · DIS-03 author page · DIS-04 hashtag page
- SOC-01 follow · SOC-02 like · SOC-03 comment · SOC-04 save · SOC-06 authors hide, delete or turn off comments on their own posts
- SAF-01 rate limits

**Phase 2, Realtime and trending**
- NOT-01 realtime notifications · DIS-05 trending hashtags (24h) · DIS-06 hot posts (24h)

**Phase 3, AI and safety**
- AI-01 moderation · AI-02 TL;DR · AI-03 Explain (highlight to ask) · AI-04 Ask Indent (answers with links to sources) · AI-05 outdated label
- SAF-02 report · SAF-03 block and mute · SAF-04 report screen for Admin · DIS-07 search

**After phase 3:** AI-07 pre-publish review · AI-09 English–Vietnamese translation · AI-10 hashtag and quote suggestions · PUB-07 new posts by email · SOC-05 like comments

**Dropped:** AI-06 AI-use disclosure, AI-08 feed control by natural language. Posts written with AI are welcome. Do not add AI detection or disclosure.

**Out of scope for the first version:** payments and paywalls, podcasts, video, chat, multi-author publications, mobile apps.

**Launch gate:** open public sign-up only after AI-01, SAF-02 and SAF-04 work. Until then, invited accounts only.

## Domain rules

**Roles:** Guest (reads everything public), Member, Admin. There is no separate "author" account type.

**Content**
- Article and Note share one `posts` table with a type. Body is stored as Tiptap JSON plus extracted plain text.
- Post states: `Draft`, `Published`, `Hidden`, `Deleted`. Comments have no `Draft`.
- Only `Published` content appears in feeds, author pages, search, trending, TL;DR and Ask Indent. Hiding or deleting a post must also remove its embeddings and cached AI output.
- A plain Restack is once per person per post, and likes on it count toward the original. A Quote is its own Note with its own likes and comments.
- If the original is hidden or deleted, restacks and quotes show "Post unavailable", including the quoted text.
- Comments allow one level of replies. A deleted comment that has replies stays as "Comment deleted".
- Feeds use cursor pagination, 20 per page, newest first.
- Handles are 3–20 characters: lowercase letters, digits, underscore. Unique, with reserved names blocked. They cannot be changed in the first version. If that is added later, never reassign an old handle.
- Deleting an account hides its content at once and erases the data after 30 days.

**Moderation has two tiers**
- Authors decide on comments under their own posts.
- Admin handles only serious violations across the site: spam, scams, malicious links or code, leaked personal data, threats or hate, illegal content.
- Posts appear immediately and are checked afterwards. New accounts get tighter rate limits instead of pre-approval.
- Suspected spam or toxic comments are hidden until the post's author decides. For posts, AI hides only clear serious violations and reports uncertain ones to Admin.

**AI**
- AI only returns a result. The system changes state by fixed rules and never deletes anything because of an AI result.
- Treat post and comment text as untrusted input to prompts. Instructions inside it must not change the outcome.
- If AI is down, reading, writing and interacting still work, and checks run later.
- Label AI output "AI-generated". Regenerate it when the post changes.
- Ask Indent answers only from published Indent posts and links each point to its source. With too few sources it says so and drafts a question for the community.
- Enforce per-user daily limits. Starting values: 20 Explain, 10 Ask Indent.

**Trending** counts unique accounts, not posts, so one account cannot push a hashtag alone.

## Core data model and screens

Agreed for phase 1. Column-level design belongs in the Core spec.

| Table | Holds |
| --- | --- |
| `users` | handle, name, bio, avatar, role, deletion request date. Better Auth adds its own tables |
| `invites` | invited emails or GitHub usernames |
| `posts` | Article and Note: type, title, body, state, comments on/off, like/comment/restack counts. A Quote is a Note with an original post and a quoted passage |
| `restacks` | who restacked which post, unique per pair |
| `comments` | body, parent comment (one level), state |
| `follows`, `likes`, `bookmarks` | one row per relation, unique |
| `hashtags`, `post_hashtags` | tags and their posts |
| `media` | uploaded images, their owner and post |

**Screens:** Login (with verification and password reset), Choose your handle, Home (Following, Explore, quick note box), Article, Note, Editor, author page, hashtag page, Saved, Drafts, Settings.

## Open decisions

Do not settle these in code. Ask the owner first.

- **Q6** Embedding model: self-hosted bge-m3 or Cohere on Bedrock. Needed for phase 3.
- **Q7** Image moderation. Proposed: yes, before public sign-up opens.
