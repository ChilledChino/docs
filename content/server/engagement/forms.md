# Forms & Staff Applications

Build multi-page surveys, RSVPs, anonymous member feedback, public links, and staff applications in **Dashboard → Forms** (`/dashboard/<id>/forms`), controlled by the **Forms** [module](/docs/reference/permissions).

## Modes & Audiences

| Setting | Options |
|---|---|
| **Workflow Mode** | **Collect responses** (saved immediately with optional log embed, role grant, and unified reward) · **Review & approve** (enters pending queue with Discord Accept/Deny buttons, optional role/reward, and applicant DM) |
| **Audience** | **Server members** (verifies membership and gates) · **Server members (anonymous)** (enforces membership, gates, cooldowns, and one-time rewards while omitting submitter Discord ID from saved responses/exports) · **Public link** (`/f/<id>`, protected by Cloudflare Turnstile and IP-hash rate limits; cannot grant roles or economy rewards) |

## Delivery: Discord Modal vs. Web Runner (`/f/<id>`)

- **Auto Delivery:** Single-page forms with 1-5 short/paragraph text fields (titles/labels up to 45 chars, no branching) open directly inside Discord as a native modal.
- **Web Delivery:** Multi-page forms, conditional logic (`showIf`), public forms, or richer field types automatically open at `/f/<id>` (via a 15-minute single-use link for Discord member panels).

## Pages, Fields, Decor & AI Helper

- **Scale & Gates:** Up to **50 forms** per server, **10 pages**, **30 questions**, and **25 published panels** per form. Gate entries by required/blocked roles, minimum account age, minimum server days, cooldowns (up to 30 days), per-user cap (up to 100), total cap (up to 100,000), and open/close dates.
- **Supported Field Types (20):** `short`, `paragraph`, `single_choice`, `multi_choice`, `scale`, `rating`, `number`, `yes_no`, `date`, `time`, `color`, `url`, `email`, `section`, plus Discord-member-only pickers (`user`, `users`, `channel`, `channels`, `role`, `roles`).
- **Conditional Branching (`showIf`):** Show questions or pages conditionally (`equals`, `not_equals`, `contains`, `gt`, `lt`).
- **Decor Studio:** Customize accent colors, glass/gradient/solid backgrounds, banner presets or HTTPS images, typography, radii, layout width, and Discord panel color.
- **AI Form Helper:** Prompt Chino or click **"Decor my form"** inside the builder (admins only, uses the server's Form AI allowance in [Pricing and Limits](/docs/reference/pricing)). Always previews drafts before saving.
- **Responses & Triggers:** Inspect answer summaries, export formula-safe CSV/JSON, and trigger `form_submitted`, `form_accepted`, and `form_denied` in [Server Automation](/docs/server/engagement/automation).
