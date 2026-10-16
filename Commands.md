# Commands

Twitch commands are case-insensitive.

| Command | Action |
| --- | --- |
| `W` or `FORWARD` | Move forward |
| `S`, `BACK`, or `BACKWARD` | Move backward |
| `A` or `STRAFELEFT` | Strafe left |
| `D` or `STRAFERIGHT` | Strafe right |
| `JUMP` or `SPACE` | Jump |
| `SNEAK` or `CROUCH` | Sneak |
| `SPRINT` | Sprint |
| `E`, `INVENTORY`, or `INV` | Open the inventory |
| `Q` or `DROP` | Drop the selected item |
| `1` through `9` | Select a hotbar slot |
| `ATTACK` or `HIT` | Attack or break a block |
| `USE` or `INTERACT` | Use or interact |
| `LEFT` or `CAMLEFT` | Turn the camera left |
| `RIGHT` or `CAMRIGHT` | Turn the camera right |
| `UP` or `CAMUP` | Turn the camera up |
| `DOWN` or `CAMDOWN` | Turn the camera down |
| `RESPAWN` | Respawn after death |

If a prefix is configured, include it before the command, for example `!W`.

## Client test commands

| Command | Function |
| --- | --- |
| `/chatcraft connect` | Connect to Twitch |
| `/chatcraft disconnect` | Disconnect and release simulated keys |
| `/chatcraft status` | Show connection status and queue size |
| `/chatcraft dashboard` | Show the clickable local HTTPS dashboard link |
| `/chatcraft test <command>` | Test through the same parser and action queue used by Twitch |
| `/chatcraft clearqueue` | Clear the queue and release simulated keys |

Examples:

```text
/chatcraft test W
/chatcraft test ATTACK
/chatcraft test A1
/chatcraft test RA1
```

When a prefix is enabled, include it in test commands as well, for example `/chatcraft test !W`.

