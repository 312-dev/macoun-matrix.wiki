## Do I really need a Mac?

Yes. Apple's registration needs validation data that only a real Mac produces, and Apple ID requests need anisette headers that have to match that Mac. The relay provides both. The Mac does not carry your messages.

## Which Macs and macOS versions work?

macOS 13 to 15. An Intel Mac mini on macOS 15 is the tested setup. Apple Silicon is expected to work but is not verified. macOS 26 is untested, and macOS 27 is known not to work for anisette.

## Why is there no bridge download or Docker image?

Licensing. The bridge is MPL-2.0, the relay client is AGPL-3.0 and rustpush is under the Server Side Public License. A bridge binary links all three, and the SSPL's conditions for distribution cannot be met by that combination. Building it yourself for your own account is fine. See [NOTICE.md](https://github.com/312-dev/macoun-matrix/blob/main/NOTICE.md).

The two Mac tools, `nac-relay` and `extract-key`, contain no rustpush code, so each [release](https://github.com/312-dev/macoun-matrix/releases) has universal macOS binaries of them (`macoun-mac-tools-<tag>.tar.gz`). Only the Linux bridge has to be built.

## Is there a permissively licensed alternative to rustpush?

Not one that can send messages yet. pypush, which rustpush descends from, is also SSPL. [open-madrid](https://github.com/fenleon/open-madrid) is a clean-room Apache-2.0 implementation in Kotlin; as of late 2026 it registers with Apple but does not yet send or receive messages.

## Why not let the Mac do the messaging, like BlueBubbles?

Then the Mac carries every message: when it sleeps or reboots, nothing is sent or received, and full features (tapbacks, edits, unsend) need SIP disabled for a private API. Here the Mac only supplies registration data and anisette a few times a day, and the always-on Linux host does the messaging, so a Mac reboot does not interrupt chats.

## The build fails

The common causes, by what the build prints:

| You see | Cause | Fix |
|---|---|---|
| `error: /rustpush is at ..., pin is ...` | rustpush is on the wrong commit | `git -C rustpush checkout "$(cat macoun-matrix/third_party/rustpush-upstream.sha)"` |
| `Permission denied (publickey)` during `submodule update` | A submodule URL uses SSH | Run the submodule step with `-c url.https://github.com/.insteadOf=git@github.com:` as in [[Setup]] |
| `error: patch '...' did not apply` | Local changes in the rustpush checkout | `git -C rustpush status`; reset it to the pinned commit |
| The build stops with `Killed` or exit code 137 | Out of memory in the Rust compile | Give Docker at least 6 GB (`--memory 6g`) and the host 10 GB of free disk |
| `olm/olm.h: No such file or directory` or `libheif/heif.h` | Building outside the build image | Use the Docker image, or install `libolm-dev` and `libheif-dev` |

A first build takes a while, mostly the Rust library: about 12 minutes on GitHub's standard Linux runners.

## Can I run it for friends or as a service?

No, for the same reason, and because each login needs its own Mac identity.

## Does it work with Beeper?

It is developed and tested against a self-hosted Synapse. The Beeper setup paths in the code are inherited from corten-matrix and are not tested here.

## How is this related to corten-matrix?

macoun-matrix is a fork of the last open-source snapshot of corten-matrix, its MPL-2.0 source archive of 2026-11-01. Nearly all of the bridge is that project's work, which in turn builds on mautrix-imessage and rustpush. macoun-matrix adds the relay-based providers and a number of fixes and features listed in the README. It is a separate project: please do not ask the corten-matrix maintainers for help with it.

## Why do the state directory and Go module still say corten-matrix?

So that an existing database and data directory keep working, and so that the diff against the snapshot stays readable. The binary identifies itself as macoun-matrix.

## Can Apple block my account for using this?

It is possible. The bridge uses Apple's services in ways Apple does not support. The outbound limiter exists to keep traffic looking like a person typing, but there is no guarantee. Use your own Apple ID, at your own risk.

## What happens when the Mac is off?

Messages keep flowing. Token refreshes and re-registration wait and retry, and the bridge posts a notice if you have status notices on. If the Mac stays away for about a day, iCloud features degrade; if it stays away past a registration expiry, sending stops until it is back. See [[Mac relay]].

## Does SMS work?

Yes, through Text Message Forwarding from an iPhone on the same Apple ID, like on a real Mac. Carrier groups can be used but not managed from Matrix.

## Are message effects bridged?

Yes, bubble effects (Slam, Loud, Gentle, Invisible Ink) and screen effects, both ways, through the `com.beeper.imessage.effect` content key on a text message or an attachment (not on SMS). Ids and limits: [docs/effects.md](https://github.com/312-dev/macoun-matrix/blob/main/docs/effects.md).

## Is end-to-bridge encryption supported?

Yes, it is the standard bridgev2 option (`encryption.allow`).

## Is there a Matrix room?

Not yet. Use [Discussions](https://github.com/312-dev/macoun-matrix/discussions).
