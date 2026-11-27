# Managed Voice Channels

Let members spawn temporary voice rooms automatically by joining a "Join to Create" voice channel.

## Setup (Admins)

Configure in [`/configure`](/docs/reference/commands) (`voice`) or **Dashboard → Voice & Music → Voice Channels** (`/dashboard/<id>/voice-channels`):

- Select one or more **Join-to-Create** voice channels and their parent category.
- Configure default bitrate, user limit, permissions, and channel caps (see [Pricing and Limits](/docs/reference/pricing)).
- Empty temporary channels are deleted automatically as soon as the last member leaves.

## Room Owner Controls ([`/voice`](/docs/reference/commands))

Temporary room owners manage their room directly in Discord with [`/voice`](/docs/reference/commands):

| Section | Actions |
|---|---|
| **My Voice** (`myvoice`) | Rename room, set user limit, lock/unlock, hide/unhide, adjust bitrate, and kick members |
| **Blacklist** (`voice-blacklist`) | Block specific users from joining your room |
| **Sessions** (`voice-sessions`) | View and manage active temporary voice sessions |
