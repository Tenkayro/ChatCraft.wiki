# Configuration

Open **Mods → ChatCraft → Configure** in Minecraft.

## Settings

- **Twitch username:** Account that authorized the access token. This is also the channel ChatCraft joins. Capitalization does not matter, and a leading `@` or `#` is removed automatically.
- **OAuth/access token:** Token created during the OAuth setup.
- **Command prefix:** Optional prefix, such as `!`.
- **Enable controls:** Enables or disables commands from Twitch.
- **Movement duration:** Duration of movement actions in game ticks; 20 ticks are approximately one second.
- **Camera step:** Camera rotation per command in degrees.
- **Queue size:** Maximum number of pending actions.
- **Cooldown:** Minimum delay between accepted commands from the same viewer.
- **Slot overlay:** Shows or hides labels over inventory/container slots.
- **Auto-connect:** Connects during client startup.
- **Auto-reconnect:** Reconnects after an unexpected connection failure.

Select **Save & Done**, then use the **Connect** button or `/chatcraft connect`.

Settings are stored locally in `config/chatcraft.json`. The token is not logged and the config file is ignored by this repository.

The Twitch Client ID is entered in the [local dashboard](Dashboard), not on this screen. Saving a token through the dashboard also fills in the validated Twitch username automatically.

## Prefixes

When a prefix is configured, every Twitch command must include it. For example, a prefix of `!` changes `W` to `!W`.

## Whitelist and blacklist

With Minecraft closed, edit these arrays in `config/chatcraft.json`:

```json
{
  "whitelist": ["alloweduser"],
  "blacklist": ["blockeduser"]
}
```

An empty whitelist allows every viewer who is not blacklisted. Once the whitelist contains entries, only listed Twitch usernames are accepted.
