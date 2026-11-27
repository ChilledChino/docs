# Settings Backup & Revisions

Back up, transfer, and roll back server configurations from **Dashboard → Plan & Backup** (`/dashboard/<id>/insights`).

## Export & Import (Share Settings)

- **Export:** Downloads your server's settings as `chino-settings-<id>.json`. Only modules you have at least `Read` access to are included, and every export is written to the audit log.
- **Import:** Paste exported JSON to run a **dry-run verification** first (no changes are written during dry run), inspect what will change, then apply valid sections. Every module section is checked against your `Write` RBAC grants before applying.

## Revision History, Drafts & Rollback

Supported [modules](/docs/reference/permissions) keep a revision history:

- **Drafts:** Save work-in-progress changes without affecting your live server, or discard drafts anytime.
- **Publish:** Promote a draft live with an optional audit note.
- **Diff & Rollback:** Compare diffs between any two past revisions (up to **50** recent entries) and roll back to an earlier revision in one click.
