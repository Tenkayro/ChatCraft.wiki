# Troubleshooting

## Twitch commands do not work

1. Run `/chatcraft status`.
2. Check the configured Twitch username. It is also used as the channel name.
3. Confirm that the token belongs to that exact username.
4. Validate the token with Twitch's `/validate` endpoint.
5. Make sure **Enable controls** is active.
6. Check the command prefix and cooldown.

## Twitch does not connect

- Confirm that the username is correct. Capitalization and a leading `@` or `#` are normalized automatically.
- Generate a new access token if the current one has expired or was revoked.
- Make sure the token includes the `chat:read` scope.
- Enable auto-reconnect if the connection should recover automatically.

## Dashboard does not open

- Run `/chatcraft status` and check the dashboard status.
- If another program uses the selected port, choose a different dashboard port in Mod Menu.
- Use the exact URL shown in Mod Menu or `/chatcraft dashboard`.
- The browser certificate warning is expected for the locally generated certificate. Open the dashboard and confirm it before beginning Twitch authorization.
- Keep Minecraft running while using the dashboard.

## A movement key remains active

Run:

```text
/chatcraft clearqueue
```

ChatCraft also releases simulated keys automatically when Twitch disconnects, the world unloads, the client stops, or an action fails.

## Slot labels are missing

- Make sure **Slot overlay** is enabled.
- Open a Minecraft screen backed by a `ScreenHandler`.
- Some unusual modded screens may not expose standard slots.

## Build problems

Run a clean build from the project directory:

```powershell
.\gradlew.bat clean build
```

The project targets Minecraft 1.21.1, Java 21, Fabric, and Yarn mappings.

