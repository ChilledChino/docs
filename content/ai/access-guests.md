# Access Levels & Guest Chat

Server AI starts **off** until an admin turns it on in **Dashboard → AI Settings** (`/dashboard/<id>/ai`). While server AI is off, mentioning Chino returns at most one short notice per 30 minutes, and [`/ask`](/docs/reference/commands) behaves as a private personal chat that reads nothing from the server.

Once enabled, admins control who can use each AI feature in **Dashboard → Permissions & Links** (`/dashboard/<id>/ai-access`).

## Per-Feature Access Levels

| Feature | Default (new servers) | Allowed levels |
|---|---|---|
| **Chat** | Members | *Admins only* (+ allow-list), *Members* |
| **Catch Up** | Members | *Admins only* (+ allow-list), *Members* |
| **Server Knowledge** | Members | *Admins only* (+ allow-list), *Members*, *Public* ([details](/docs/ai/knowledge)) |
| **Support AI** | Members | *Admins only* (+ allow-list), *Members* ([details](/docs/server/support/triage)) |
| **Automation** | Admins only | *Admins only* (locked) |
| **Server Setup** | Admins only | *Admins only* (locked) |

- **Admins:** Refers to the server owner, `Administrator`, `Manage Server`, or anyone granted the **AI** [dashboard module](/docs/reference/permissions). Access to other modules (e.g. Counters or Music) does not grant AI admin status.
- **Allow-List:** If a feature is set to *Admins only*, you can still allow up to **50** specific roles or members.
- **Public:** Only **[Server Knowledge](/docs/ai/knowledge)** can be opened to the public. Opening it requires `Manage Server` and is recorded in the audit log.

## Public Share Links & Guests

- **Share Link (`/chat/<slug>`):** Opening [Server Knowledge](/docs/ai/knowledge) to *Public* creates a random 12-character slug that does not expose your server ID in the URL. Admins can rotate or revoke it anytime (the old link stops working immediately). Unknown and closed links display the same neutral error.
- **Plain Guest Chat (`/chat`):** Visitors not signed in can chat with Chino outside any server, with no server tools or server data.
- **Verification & Scoped Sessions:** Guests pass a **Cloudflare Turnstile** check to receive a signed session bound to their address and purpose (**24 hours** for plain or server knowledge chat; **2 hours** for `/docs` help). A session for one server or purpose cannot be reused for another.
- **Guest Restrictions:**
  - Shorter message length cap than signed-in users (see [Messages and pictures](/docs/reference/pricing#messages-and-pictures)).
  - Only one active AI request at a time per guest session.
  - No images, no personal tools, no public research tools, no server channel tools, and no saved chat history.
