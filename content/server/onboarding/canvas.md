# Custom Canvas Cards

Design and render custom PNG cards (up to **2000x2000** pixels and **60 layers** per template) natively in **Dashboard → Canvas Templates** (`/dashboard/<id>/canvas`) and **Canvas Studio** (`/dashboard/<id>/canvas/studio`). Access follows the **Greetings** (`welcome`, `farewell`) and **Leveling** (`rank`, `profile`) [modules](/docs/reference/permissions).

![Custom Canvas Studio editor](/images/feature_custom_canvas.webm)

## Templates, Slots & Custom Fonts

- **Built-in Defaults:** Ready-to-use *Welcome*, *Farewell*, *Rank*, and *Profile* templates work out of the box and can be previewed or cloned.
- **4 Assignable Slots:** Bind templates to **Welcome**, **Farewell**, **Rank** ([`/rank`](/docs/reference/commands)), or **Profile** ([`/profile`](/docs/reference/commands), combining economy and leveling stats).
- **Storage Limits:** Save up to **50 custom templates** and upload up to **20 custom fonts** (**25 MB** total) alongside the **4 built-in fonts** (`Cormorant Garamond`, `Inter`, `Alvina`, `Darling Coffee`).
- **Live Server-Side Preview:** Render exact PNG previews with sample data, frosted glass, XP progress, and avatar decorations inside the studio.

## Visual Studio Tools

- **Elements & 1-Click UI Blocks:** Drop core layers, shapes, frosted glass cards, dividers, or multi-layer presets (**Sidebar Panel**, **Stat Tile**, **Rank Pill**, **Level Pill**, **XP Widget**, **Header Bar**, **Avatar Halo**, **Brand Pill**).
- **8-Handle Resize, Rotation & Alignment:** Resize from 8 handles (`Shift` locks aspect), rotate (`Shift` snaps 15 degrees), `Shift+click` or marquee multi-select, nudge, duplicate, align, and distribute layers.
- **Bundled Aserith Art:** Built-in space backdrops and the Aserith emblem (`embedded:aserith_mark.png`).

## Server Defaults & Personal Overrides (`/me/canvas`)

Any user can design personal **Rank** and **Profile** cards at `/me/canvas`. When [`/rank`](/docs/reference/commands) or [`/profile`](/docs/reference/commands) runs, Aserith resolves the card in this order:

1. **Member's personal override** (from `/me/canvas`) if the server allows personal overrides.
2. **Server default card** assigned in `/dashboard/<id>/canvas`.
3. **Built-in default card** if neither is set.

Admins can toggle **Allow personal member overrides** (on by default) in `/dashboard/<id>/canvas`.

## Layer Types & Dynamic Variables

| Layer | What it renders |
|---|---|
| **Background** | Solid color, gradient, or custom/embedded image (with optional blur and overlay tint) |
| **Shape & Frosted Glass** | Rectangle, pill, circle, ellipse, triangle, diamond, star, or hexagon with solid/gradient fills, `backdropBlur` frosted glass (up to 24px, max 8 glass panels), dashed/solid borders, and drop shadows |
| **Line / Divider** | Solid, dashed, or dotted lines with round or flat caps and solid or gradient strokes |
| **Avatar** | Circle, rounded, or square crop, border, halo shadow, and Discord avatar decorations |
| **Text** | `{` variable autocomplete, alignment, `maxWidth` truncation, case transforms, bold weight, letter spacing, shadows, gradients, built-in or custom fonts |
| **Progress Bar / Ring** | Linear bar or circular ring with `current` / `max` interpolation, border, glow, and fill gradient |
| **Image** | Overlay badges, logos, or decorative graphics (up to 5 MB / 4096px) |

**Variables:** `{username}`, `{user.name}`, `{user.displayname}`, `{user.mention}`, `{server.name}`, `{guildName}`, `{membercount}`, `{rank}`, `{level}`, `{xp.current}`, `{xp.required}`, `{xp.total}`, `{progress}`, `{balance}`, `{currency}`, `{messages}`, `{voice.time}`, `{last_daily}`, and `{joined}`.
