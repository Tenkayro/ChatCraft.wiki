# Twitch OAuth Setup

ChatCraft 1.2.0 and newer includes a local HTTPS dashboard that creates the Twitch authorization link, receives the redirect, validates the token, and can save it directly to the mod configuration.

## Register a Twitch application

1. Sign in to the [Twitch Developer Console](https://dev.twitch.tv/console/apps).
2. Select **Register Your Application**.
3. Enter a unique name, such as `ChatCraft Local`.
4. Add the exact OAuth Redirect URL shown in the dashboard. With the default port it is:

   ```text
   https://localhost:38473/oauth/callback
   ```

5. Select **Chat Bot** as the category.
6. Select **Public** as the client type.
7. Create the application and copy its **Client ID**.

You do not need a client secret. Never create or enter a client secret for ChatCraft.

## Authorize through the dashboard

1. Start Minecraft with ChatCraft installed.
2. Open the dashboard through **Mods → ChatCraft → Configure → Open Web Panel**. You can also use the in-game chat link or `/chatcraft dashboard`.
3. Open `https://localhost:38473`.
4. Your browser will warn that the locally generated HTTPS certificate is not trusted. Confirm the local certificate once before continuing. This is expected because ChatCraft creates the certificate locally and does not install a system-wide certificate authority.
5. Enter the Twitch **Client ID** in the dashboard.
6. Select **Authorize with Twitch** and approve the `chat:read` permission.
7. Twitch redirects back to the dashboard. The access token is displayed there.
8. Either copy the token or select **Save to ChatCraft**.

When saved through the dashboard, ChatCraft validates the token with Twitch, checks the Client ID and `chat:read` scope, obtains the Twitch username, and stores both the username and token locally. The token never appears in ChatCraft logs or the dashboard status API.

## Important redirect rule

The dashboard uses port `38473` by default. Twitch requires the redirect URL to match the registered URL exactly, so do not change the protocol, hostname, port, or path independently.

If the port is occupied, choose another port in Mod Menu, save it, and register the newly displayed redirect URL in the Twitch Developer Console.

## Security

- The server binds only to the local loopback interface and is not available to other computers.
- Treat the OAuth token like a password.
- Never share it in chat, screenshots, logs, or commits.
- Never commit `config/chatcraft.json`.
- Revoke and replace a token immediately if it is exposed.
