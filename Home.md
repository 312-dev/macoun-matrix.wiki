macoun-matrix is a Matrix to iMessage puppeting bridge for Linux, built on mautrix-go bridgev2 and rustpush. A Mac you own runs a small relay that gives the bridge the registration (NAC) validation data and anisette headers Apple only accepts from a real Mac. Messages themselves go straight between the bridge and Apple.

It is a fork of corten-matrix, built from that project's MPL-2.0 source archive of 2026-11-01. It is unofficial and not affiliated with Apple Inc. or the Corten-Matrix Project.

## Pages

| Page | What it covers |
|---|---|
| [[Setup]] | The whole install, from the Mac to the first login |
| [[Mac relay]] | What the relay does, what the Mac needs, keeping it healthy |
| [[Configuration]] | Environment variables and the config options that matter |
| [[Migrating from corten-matrix 1.3.x]] | Moving an existing login and database across, and rolling back |
| [[Groups]] | Creating and managing iMessage groups from Matrix |
| [[Troubleshooting]] | Symptoms and what to check |
| [[FAQ]] | Short answers to common questions |

## What you need

- A Linux amd64 host with Docker, and a Matrix homeserver you control.
- A Mac that stays on (macOS 13 to 15; not macOS 27), signed in to iCloud with the Apple ID you will bridge.
- A private network between them, such as Tailscale or WireGuard.

## Reference documents in the repository

- [overview.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/overview.md): architecture, when the Mac must be reachable, what happens at startup
- [requirements.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/requirements.md)
- [setup.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/setup.md)
- [provider-contract.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/provider-contract.md): the HTTP contract, if you want to write your own provider
- [bridge-guide.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/bridge-guide.md): commands, FaceTime notices, media conversion, privacy, config options
- [NOTICE.md](https://github.com/312-dev/macoun-matrix/blob/main/NOTICE.md): licences and provenance

## Getting help

Questions go to [Discussions](https://github.com/312-dev/macoun-matrix/discussions), bugs to [Issues](https://github.com/312-dev/macoun-matrix/issues), security problems to the [Security tab](https://github.com/312-dev/macoun-matrix/security/advisories/new). Please do not ask about this fork in the corten-matrix or mautrix rooms.
