# Twitch OAuth Setup

ChatCraft needs a Twitch user access token with the `chat:read` scope. Treat this token like a password.

## Register a Twitch application

1. Sign in to the [Twitch Developer Console](https://dev.twitch.tv/console/apps).
2. Select **Register Your Application**.
3. Enter a unique application name, such as `ChatCraft Local`.
4. Add `https://localhost:3000` as the OAuth Redirect URL.
5. Select **Chat Bot** as the category.
6. Select **Public** as the client type.
7. Create the application and copy its **Client ID**.

You do not need a client secret. Never enter a client secret into ChatCraft.

## Generate an access token

Open PowerShell and replace the placeholder with your Client ID:

```powershell
$clientId = "YOUR_CLIENT_ID"
$state = [guid]::NewGuid().ToString("N")
$url = "https://id.twitch.tv/oauth2/authorize?response_type=token&client_id=$clientId&redirect_uri=https%3A%2F%2Flocalhost%3A3000&scope=chat%3Aread&state=$state"
Start-Process $url
```

Sign in to Twitch and authorize the application. The browser will then try to open `https://localhost:3000`. A connection or certificate error is expected because no local web server is running.

The address bar contains a URL similar to:

```text
https://localhost:3000/#access_token=YOUR_TOKEN&scope=chat%3Aread&state=...&token_type=bearer
```

Copy only the value between `access_token=` and the next `&`.

Optionally validate it:

```powershell
curl.exe -H "Authorization: OAuth YOUR_TOKEN" https://id.twitch.tv/oauth2/validate
```

The response should show the Twitch login, `chat:read` scope, and an `expires_in` value.

## Security

- Never share the token in chat, screenshots, logs, or commits.
- Never commit `config/chatcraft.json`.
- ChatCraft does not log the token.
- Revoke and replace a token immediately if it is exposed.

