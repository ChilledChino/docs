# Custom Canvas Cards

Design and render custom PNG cards (up to **2000x2000** pixels and **60 layers** per template) natively in **Dashboard → Canvas Templates** (`/dashboard/<id>/canvas`) and the **Canvas Studio** (`/dashboard/<id>/canvas/studio`).

![Custom Canvas Studio editor](/images/feature_custom_canvas.webm)

## Templates, Slots & Custom Fonts

- **Built-in Defaults:** Ready-to-use *Welcome*, *Farewell*, *Rank*, and *Profile* templates work out of the box (including frosted-glass Aserith space presets with bundled planet backdrops and the Aserith emblem) and can be previewed or cloned as a starting point.
- **4 Assignable Slots:** Bind any custom template to **Welcome**, **Farewell**, **Rank** ([`/rank`](/docs/reference/commands), controlled by the Leveling module), or **Profile** ([`/profile`](/docs/reference/commands), combining economy and leveling stats).
- **Canvas Size & Layer Limits:** Templates support custom dimensions up to **2000x2000** pixels and up to **60 layers** per card.
- **Template & Font Storage:** Save up to **50 custom templates** and upload up to **20 custom fonts** (up to **25 MB** total font storage) alongside the built-in fonts (`Alvina`, `Darling Coffee`).
- **Live Server-Side Preview:** Preview exact rendered PNG output with sample member data, frosted glass panels, XP progress, and avatar decorations directly inside the studio.

## Visual Studio Tools

- **Elements & 1-Click UI Blocks:** Open the **Elements** tab in the left pane to drop core layers, geometric shapes, frosted glass cards, dividers, or multi-layer 1-click UI Blocks including **Sidebar Panel**, **Stat Tile**, **Rank Pill**, **Level Pill**, **XP Widget**, **Header Bar**, **Avatar Halo**, and **Brand Pill**.
- **8-Handle Resize & Rotation:** Select any layer to resize from all 8 edges and corners (hold `Shift` to lock aspect ratio) or drag the top rotation knob (hold `Shift` to snap in 15-degree steps). Every layer also supports custom names (double-click in Layers), opacity (`0` to `100%`), and persistent visibility toggles (hidden layers are skipped on Discord PNG renders).
- **Multi-Select, Align & Distribute:** `Shift+click` layers or drag a marquee box on empty stage space to select a group. Move, nudge (`Arrow` / `Shift+Arrow`), duplicate (`Ctrl+D`), delete, align (left, center, right, top, middle, bottom), or evenly distribute 3 or more layers horizontally or vertically.
- **Bundled Aserith Art:** Pick from built-in Aserith space backdrops (`embedded:aserith_rank_bg.jpg`, `embedded:aserith_profile_bg.jpg`, constellation, armillary, eclipse, twin stars, shard comet, void gate) and the Aserith emblem (`embedded:aserith_mark.png`).

## Server Defaults & Personal Member Overrides

Members can design their own **Rank** and **Profile** cards in their personal workspace at `/me/canvas`. When `/rank` or `/profile` runs in a server, Aserith picks the card in this order:

1. **Member's personal override** (from `/me/canvas`), when the server allows personal overrides.
2. **Server default card** assigned to that slot in `/dashboard/<id>/canvas`.
3. **Built-in card** if neither a personal override nor a server default is assigned.

Server admins control whether personal member cards can override the server default using the **Allow personal member overrides** toggle in Canvas settings (enabled by default). Turning it off forces `/rank` and `/profile` in that server to use the server's assigned default (or the built-in card).

## Layer Types

| Layer | What it renders |
|---|---|
| **Background** | Solid color, gradient, or custom/embedded image (with optional blur and overlay tint) |
| **Shape & Frosted Glass** | Rectangle, pill, circle, ellipse, triangle, diamond, star, or hexagon with solid or gradient fills, optional `backdropBlur` frosted glass (up to 24px; up to 8 glass panels recommended), solid or dashed borders, and drop shadows |
| **Line / Divider** | Solid, dashed, or dotted divider lines with round or flat caps and solid or gradient strokes |
| **Avatar** | Circle, rounded, or square crop, border, halo glow shadow, and Discord avatar decorations |
| **Text** | Dynamic placeholders (with `{` autocomplete), alignment, `maxWidth` truncation, uppercase/lowercase transform, bold weight, letter spacing, drop shadow, solid or gradient fill, built-in or uploaded custom fonts |
| **Progress Bar / Ring** | Linear XP bar or circular progress ring with `current` / `max` interpolation, border, glow, and fill gradient |
| **Image** | Overlay badges, logos, the bundled Aserith emblem (`embedded:aserith_mark.png`), or decorative graphics |

## Dynamic Variables

Use variables inside text layers and progress bars: `{username}`, `{user.name}`, `{user.displayname}`, `{user.mention}`, `{server.name}`, `{guildName}`, `{membercount}`, `{rank}`, `{level}`, `{xp.current}`, `{xp.required}`, `{xp.total}`, `{progress}`, `{balance}`, `{currency}`, `{messages}`, `{voice.time}`, `{last_daily}`, and `{joined}`.
