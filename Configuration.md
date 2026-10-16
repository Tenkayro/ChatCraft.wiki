# Configuration

ChatCraft 1.2.0 and newer is configured through the local HTTPS dashboard. Mod Menu contains only the dashboard port and an **Open Web Panel** button.

## Open the web panel

Use any of these methods:

- Open **Mods → ChatCraft → Configure → Open Web Panel**.
- Enter a world and select the dashboard link in local Minecraft chat.
- Run `/chatcraft dashboard`.
- Open `https://localhost:38473` when using the default port.

## Web-panel settings

- **Twitch username:** Account that authorized the token. This is also the channel ChatCraft joins. Capitalization does not matter; a leading `@` or `#` is removed automatically.
- **Command prefix:** Optional prefix such as `!`.
- **Movement duration:** Duration of movement actions in game ticks. Twenty ticks are approximately one second.
- **Camera step:** Camera rotation per command in degrees.
- **Queue size:** Maximum number of pending actions.
- **Cooldown:** Minimum delay between accepted commands from the same viewer.
- **Whitelist:** Optional list of Twitch usernames that may submit commands.
- **Blacklist:** Twitch usernames that may not submit commands.
- **Enable Twitch controls:** Enables or disables commands received from Twitch.
- **Show slot overlay:** Shows or hides labels over inventory and container slots.
- **Auto-connect:** Connects during client startup.
- **Auto-reconnect:** Reconnects after an unexpected connection failure.
- **Keep running when unfocused:** Disables Minecraft's pause-on-focus-loss behavior so the world continues while another application is active.

Select **Save settings** after making changes. The dashboard sends settings only to the local ChatCraft server.

## Release-cursor key

Press `F8` by default to release the mouse without opening inventory, chat, or the pause menu. Press it again to capture the mouse. The key can be changed under **Options → Controls → Key Binds → ChatCraft**.

On a single-monitor setup, use Alt-Tab after releasing the cursor. Exclusive fullscreen may be minimized by the operating system; windowed or borderless-windowed mode is needed if Minecraft should remain visibly displayed.

## Dashboard port

The port remains in Mod Menu because changing it restarts the web server. The default is `38473`; valid custom ports are `1024` through `65535`.

Changing the port also changes both dashboard URLs:

```text
https://localhost:PORT
https://localhost:PORT/oauth/callback
```

Update the OAuth Redirect URL in the Twitch Developer Console after changing the port.

## Storage

Settings are stored locally in `config/chatcraft.json`. The OAuth token is never included in dashboard status responses or activity logs, and the config file is ignored by this repository.

An empty whitelist allows every viewer who is not blacklisted. Once the whitelist contains entries, only listed Twitch usernames are accepted.
