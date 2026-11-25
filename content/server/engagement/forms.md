# Forms & Staff Applications

Build custom application forms with an interactive **Apply** button in Discord and review submissions in Discord or on the web. Configure forms in **Dashboard → Forms** (`/dashboard/<id>/forms`).

## Creating a Form

- **Form Details:** Set a title (up to 45 characters), optional description, target staff review channel, and optional per-member cooldown (up to 30 days).
- **Questions (1 to 5):** Add up to **5 questions** per form. Each question supports `short` or `paragraph` input, required/optional toggle, and placeholder hint.
- **Publish Apply Panel:** Post an interactive **Apply** button message into any text channel so members can submit answers through a Discord modal.

## Reviewing Submissions

Submissions appear both in your chosen Discord review channel and in **Dashboard → Forms** (`/dashboard/<id>/forms`):

- **Accept or Deny:** Moderators click **Accept** or **Deny** directly on the review card in Discord or from the dashboard (long answers truncate in Discord with a link to read the full submission on the dashboard).
- **Applicant DMs:** Both decisions DM the applicant with the outcome; denials can include an optional reason.
- **Optional Role & Rewards on Accept:** Automatically grant a configured role or unified [reward](/docs/server/community/economy) (Aserith Coins, XP, shop item, or role) when an application is accepted.
- **Automation Hook:** Accepted submissions also fire the `form_accepted` trigger in [Server Automation](/docs/server/engagement/automation).

## Permissions

Managed via the delegable **Forms** [dashboard module](/docs/reference/permissions). Because accepting a form can assign a role, delegate write access carefully.
