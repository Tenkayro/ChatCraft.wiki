# Local Dashboard

ChatCraft 1.2.0 and newer uses a small local HTTPS dashboard for all settings and live activity. Open it from Mod Menu, the clickable in-game chat message, or `/chatcraft dashboard`.

```text
https://localhost:38473
```

## Features

- Current Twitch connection state and detailed status
- Pending action queue size
- Configured Twitch username and controls state
- Twitch OAuth setup using a Client ID
- Access-token display, copy button, validation, and direct saving
- All gameplay, queue, cooldown, overlay, reconnect, whitelist, and blacklist settings
- Background-mode setting so Minecraft keeps running when another application has focus
- Connect and disconnect controls
- Live Twitch chat messages
- Accepted and rejected command decisions
- Executed or skipped Minecraft actions
- Filters for chat, commands, actions, and system events

The activity history is bounded to the latest 300 entries and exists only in memory. It is cleared when Minecraft closes.

## Local HTTPS certificate

ChatCraft generates a fresh self-signed certificate when it starts. Browsers cannot automatically trust a certificate created by a local mod, so a certificate warning is expected.

Open the dashboard and confirm the local certificate before starting Twitch authorization. The subsequent OAuth redirect uses the same HTTPS origin and loads normally for that session.

ChatCraft does not install certificates or change system security settings.

## Network and token safety

- The server binds only to the local loopback interface.
- It uses TCP port `38473` by default. The port can be changed in Mod Menu if it is occupied.
- State-changing API requests require a random dashboard-session value.
- OAuth requests use a random state value that expires after ten minutes.
- Twitch validates the token before ChatCraft saves it.
- Status responses and activity logs never contain the access token.
- The dashboard is stopped when the Minecraft client closes.
