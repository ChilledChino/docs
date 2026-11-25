# Snapshots & Anti-Nuke

Back up your server's roles and channels, compare changes, restore deleted structure, and enable opt-in protection against mass deletions or bans in **Dashboard → Snapshots** (`/dashboard/<id>/snapshots`).

> **Access:** **Snapshots** requires **`Manage Server`** (or `Administrator` / Server Owner) and can **never be delegated** through RBAC because restoring recreates roles and channels.

## Server Snapshots

- **Manual & Daily Automatic Backups:** Take a manual snapshot anytime, or enable **automatic daily snapshots** (off by default). Aserith keeps up to **7 snapshots** per kind.
- **What Is Saved:** Roles (name, color, hoist, mentionable, permissions, position) and channels (categories, text, voice, announcement, stage, forum, topics, positions, and permission overwrites). Message history and member lists are never stored.
- **Compare (Diff):** Compare any saved snapshot against your live server to inspect missing roles and channels, modified fields, and newly added items.
- **Selective Restore:** Pick deleted roles and channels (up to **50 items** per restore) to recreate in safe dependency order (roles by position, then categories, then child channels). Existing items, `@everyone`, and bot-managed roles are always skipped rather than overwritten, and permission bits above Aserith's own permissions are masked automatically.

## Anti-Nuke Protection (Opt-In)

Anti-Nuke starts **off by default** and monitors rapid destructive actions inside a **60-second** sliding window:

- **Configurable Thresholds (`1–50` per 60s):** Set separate trip thresholds for **channel deletions**, **role deletions**, and **member bans**.
- **Alert Channel:** Required when Anti-Nuke is enabled; Aserith posts an alert whenever a threshold is exceeded.
- **Response:** When an actor exceeds a threshold, Aserith strips dangerous roles/permissions from that actor (respecting Discord's role hierarchy—Aserith's role must sit above the roles to remove) and notifies your alert channel.
- **Auditing:** Every snapshot setting change is written to the dashboard audit log.
