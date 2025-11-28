---
helpfile_number: 2194
title: "CHAT-MANAGEMENT"
exported: 2025-11-09 08:26:19
---
[2194 ] CHAT-MANAGEMENT

## NAME

chat-management - compact information about the basics of chat room management

## DESCRIPTION

 The following are CHAT commands that are restricted to operators only:
 CHAT INVITE <name>
 Invite works if your chat room is 'invite-only', an option
 for operators described below. This command will let you invite
 someone to join the chat room, if they are within the chat area.
 Invitations do not save during reboots of the game server, and they
 last only until the person who has been invited joins the chat room.
 Once the person joins the chat room, they are removed from the
 invite list. Inviting someone to a chat room also allows them to
 relay from it instead of joining.
 CHAT KICK <name>
 Kick will boot someone out of the chat room you are in.
 If you do not wish them to rejoin the room, ban them first
 (see following command) and then kick them out of the room.
 This command will also boot relaying chat room members. There
 must be an open exit in the chat room in order to kick a
 person out of it (e.g., if there is a door on the only exit, it
 must be open).
 CHAT BAN <name>
 Ban will allow you to ban someone from your chat room. They will
 not be able to enter the room again if they are banned.
 If they are currently in the room, it is usually wise to ban first
 and kick second so they cannot rejoin. Ban will not automatically
 kick someone from the room.

## See Also

- [[2186 - chat]]
- [[2187 - chat]]
- [[2188 - chat]]
- [[2189 - chat]]
- [[2190 - chat]]
- [[2191 - chat]]
- [[2192 - chat]]
- [[2193 - chat]]
- [[2195 - chat]]
- [[2196 - chat]]
