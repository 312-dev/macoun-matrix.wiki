## Relay

| Symptom | Check |
|---|---|
| `/health` times out | Is the Mac awake and on the private network? `launchctl print gui/$(id -u)/dev.macoun.relay`, then `<relay-dir>/logs/relay.log` |
| `/health` 503 with `framework_ok: false` | A macOS update changed `AAAbsintheContext`. Roll back, or wait for a relay fix |
| `/health` 503 with an anisette error | AOSKit failed. Is the user logged in to the GUI session and to iCloud? |
| The relay exits right after boot | The private address was not up yet. launchd retries every 30 seconds |
| Tailscale link dropped after months | The node key expired. Disable key expiry for the Mac and the bridge host |

## Bridge

| Symptom | Check |
|---|---|
| Log: `certificate fingerprint ... does not match` | The relay certificate was regenerated. Update `MACOUN_NAC_RELAY_CERT_FP` |
| Log: `NAC relay error` with 401 | Wrong or rotated token |
| Log: `no anisette source configured` | `MACOUN_NAC_RELAY_URL` is not set and the hardware key carries no relay |
| Start log lacks `Hardware key: validation data from NAC relay` | The relay settings were not picked up by the process environment |
| Notice `macoun-provider-unreachable` in the management room | The relay did not answer. Messaging continues; fix the relay and a recovery notice follows at the next call |
| Sends fail after a long relay outage | Registration retries at most every 30 minutes. Restarting the bridge retries at once |
| A send fails with a limiter notice | The outbound limiter refused it. See [[Configuration]] for the limits |
| Login asks for 2FA again after migrating | Expected once: Apple sees the Mac's anisette identity |
| First start after an upgrade is slow | The attachment index and recycle-bin copy are built once from CloudKit |
| A deleted room comes back | Use `delete-portal` inside the room; it records the deletion. A new message in the chat or `restore-chat` brings it back on purpose |
| `database is locked` | Something else is writing to the SQLite file, usually a second bridge process |
| Messages from a contact fail | Contact Key Verification must be off for the Apple ID |

Warn lines worth watching for in the bridge log start with `NAC relay:`, `anisette:`, `IDS register failed` and `PET refresh`.

More cases, including ones that come from the bridge core rather than the relay, are in [bridge-guide.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/bridge-guide.md#troubleshooting) and [setup.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/setup.md#9-troubleshooting).

## Reporting a bug

Use the bug report template. Read logs before you post them and remove phone numbers, email addresses and tokens. Never post the hardware key, `session.json`, `keystore.plist` or the relay token.
