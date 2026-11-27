# Snapshots & Anti-Nuke

Back up your server's roles and channels, diff changes against the live server, restore deleted structure, and enable opt-in protection against mass deletions or bans in **Dashboard → Snapshots** (`/dashboard/<id>/snapshots`).

> **Access:** **Snapshots** requires **`Manage Server`** (or `Administrator` / Server Owner) and can **never be delegated** through RBAC because restoring recreates roles and channels.

## Server Snapshots

- **Manual & Daily Automatic Backups:** Take a manual snapshot anytime, or enable **automatic daily snapshots** (off by default). Aserith retains up to **7 snapshots** per kind.
- **What Is Saved:** Roles (name, color, hoist, mentionable, permissions, position) and channels (categories, text, voice, announcement, stage, forum, topics, positions, and permission overwrites). Message history and member lists are never stored.
- **Compare (Diff):** Compare any saved snapshot against your live server to see missing roles and channels, modified settings, and newly added items.
- **Selective Safe Restore:** Pick deleted roles and channels (up to **50 items** per restore) to recreate in dependency order (roles by position, then categories, then child channels). Existing items, `@everyone`, and bot-managed roles are always skipped rather than overwritten, and any permission bits above Aserith's own permissions are masked automatically.

## Anti-Nuke Protection (Opt-In)

Anti-Nuke starts **off by default** and watches rapid destructive actions inside a **60-second** sliding window:

- **Configurable Thresholds (`1-50` per 60s):** Set independent trip thresholds for **channel deletions**, **role deletions**, and **member bans**.
- **Alert Channel:** Required whenever Anti-Nuke is enabled; Aserith posts an alert as soon as any threshold trips.
- **Response:** When an actor exceeds a threshold, Aserith strips dangerous roles and permissions from that actor (respecting Discord's role hierarchy, so Aserith's highest role must sit above the roles to remove) and alerts your staff channel.
- **Auditing:** Every snapshot and Anti-Nuke configuration change is written to the dashboard audit log.
