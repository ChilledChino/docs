---
title: Forms
description: Build multi-page surveys, RSVPs, anonymous feedback, and reviewable applications with custom decor and Discord panels.
---

Forms let you collect responses from server members, run anonymous member surveys, host public Turnstile-protected links, or review role/staff applications with Accept and Deny buttons.

## Workflow Modes

- **Collect responses:** Surveys, feedback, polls, and event RSVPs. Responses are saved immediately with an optional log embed in a Discord channel and support instant one-time rewards and role grants on submit.
- **Review & approve:** Applications enter a pending queue and post a review card in your chosen Discord channel where staff can **Accept** (with optional role + reward + DM) or **Deny** (with an optional reason DM).

## Audiences & Privacy

- **Server members:** Verifies server membership, required/blocked roles, account age, and server tenure gates. Staff can see who submitted each entry.
- **Server members (anonymous):** Enforces all server membership, role gates, cooldowns, and one-time rewards just like normal member forms, while omitting the submitter's Discord ID from stored submissions and exports so staff cannot tell who submitted an answer.
- **Public link:** Anyone with the `/f/<id>` URL can submit without joining your server, protected by Cloudflare Turnstile and per-IP rate limits. Public forms cannot grant Discord roles or economy rewards.

## Smart Discord Modal vs Web Delivery

- When delivery is set to **Auto**, simple single-page forms with 1 to 5 short/paragraph text fields (titles and labels up to 45 characters, no conditional logic) open directly inside Discord as a native modal.
- Multi-page forms, conditional logic (`showIf`), public forms, or advanced field types (multiple choice, checkboxes, linear scales, star/heart ratings, numbers, yes/no toggles, dates, times, colors, URLs, emails, or section headers) automatically generate a 15-minute single-use link for members when they click the Discord panel button, or open directly via `/f/<id>`.

## Conditional Logic, Decor, AI Helper & Analytics

- **Pages & Branching:** Split forms into up to 10 pages and 30 questions (up to 50 forms per server). Add `showIf` rules on questions or subsequent pages based on answers to earlier questions.
- **Decor:** Customize accent colors, glass/gradient/solid surfaces, header banners or HTTPS images, typography, card corners, layout width, and Discord panel accent color with a live preview.
- **AI Form Helper:** Use interactive prompts or **"Decor my form"** inside the form builder (when server AI is enabled) to draft fields, pages, branching, or matching themes using the server's AI allowance. Drafts always appear as previews and are never saved automatically.
- **Summary & Exports:** View answer distributions, rating averages, and export responses as formula-safe CSV or JSON files from the **Responses** tab.
- **Automation Triggers:** React to `form_submitted` (non-anonymous collect forms), `form_accepted`, and `form_denied` in Automation rules.
