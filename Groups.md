iMessage groups can be created and managed from Matrix. Carrier groups (SMS, MMS, RCS) cannot: their rooms refuse these changes.

## Creating a group

In the management room (your chat with the bridge bot):

```
new-group +15551234567 someone@icloud.com name Weekend trip
```

Give two or more people, each written without spaces. The name is optional. Clients with a "new group" screen can use the provisioning API's create-group endpoint (group type `group`) instead.

Everyone has to be reachable over iMessage. If someone is not, nothing is created and the reply says who.

iMessage has no separate "create group" step. The other people see the group when you send the first message in the new room.

## Changing a group

| Change | How | Notes |
|---|---|---|
| Rename | Change the room name | A group name cannot be cleared from Matrix |
| Photo | Change or remove the room avatar | The picture is cropped to a square |
| Add someone | Invite their iMessage ghost (`@imessage_...`), or `!im group-add <phone or email>` in the room | They must be reachable over iMessage |
| Remove someone | Remove their ghost, or `!im group-remove <phone or email>` | iMessage only allows this while at least three people remain |
| Leave | `!im group-leave` | Same three-person rule. Leaving the Matrix room itself only reaches Apple with `bridge.bridge_matrix_leave` enabled |

If a change cannot be made, the bridge puts the room back the way the group is (withdraws the invite, or brings the removed ghost back) and says why.

## Unnamed groups

A group nobody has named gets a room name built from its members, such as "Sam Rivera, Alex Chen", and it follows later roster and contact changes. That name exists only on your homeserver; the other people never see it. Once a participant names the group, or you rename the room, that name is used instead and the built one is not brought back.

## Power levels

Only iMessage contacts can be in a bridged group. In these rooms you have power level 1, one step above the ghosts, which lets you invite and remove them and nothing else. Matrix cannot limit an invite to ghosts, so if anyone else is invited the bridge withdraws the invite at once and posts a notice.

In direct chats, carrier groups and older groups whose internal id is a list of participants, invite and remove stay locked. Those older groups can still be renamed and given a photo.

## Who is in the room

Room members follow Apple's roster. Every live message in an iMessage group carries the sender's list of members, and the bridge joins any listed member who is missing from the room, so a member who never writes still shows up. Members leave the room only when Apple reports a participant change.

A group started on another network (an RCS or MMS group from Google Messages, say) is a different conversation from the iMessage group with the same people. An iPhone may answer in the iMessage one, so the same people can appear in two rooms, one per network. Neither bridge can merge them.

## Failed name or photo changes

If a rename or photo change is refused (for example in a carrier group), the room keeps the new name or avatar until the next sync. Set `bridge.revert_failed_state_changes: true` in `config.yaml` to have the bridge put the old one back at once.

## Status

Group management from Matrix is the newest part of the bridge and has had the least use. If a group ends up in a state that does not match the other participants' phones, please open an issue with the bridge log around the change.
