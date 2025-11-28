---
helpfile_number: 2195
title: "CHAT-SET"
exported: 2025-11-09 08:26:21
---
[2195 ] CHAT-SET

## NAME

chat-set - compact information on the chat set command extension

## DESCRIPTION

 CHAT SET <option> [<arguments>]
 The set command allows you to do many things, described as follows:
 CHAT SET FLAG <flag name>
 This will toggle one of the following flags on or off:
        moderated - Only operators can speak in the room.
        global-restrict - You won't see conversation from
                          'shout'.
        hidden - The room will not show up in lists.
        emote-restrict - People cannot do emotes in the room.
        invite-only - People who have not been invited cannot join or enter.
        no-relay - People cannot relay from this chat room. If there are
                   people relaying at the time this flag is set, it will
                   cancel their relays.
 Flags that may be set, but players cannot set themselves:
        system-controlled - Whether or not the chat room is considered 
                            'permanent' or temporary. System controlled 
                            chat rooms will exist even if they are empty 
                            for long periods of time.
        topic-restrict - The topic of the chat room cannot be changed.
 CHAT SET TOPIC <new topic or 'none'>
         The topic command allows you to set a topic for the
         converation in the room. This is shown when someone
         'LOOKS' in the room or enters it. If the topic-restrict flag
         is set on the chat room, this command will not work.
 CHAT SET OPERATOR <name>
         Operator allows you to add or remove an operator
         from the chat room. If they are already an operator, it will
         remove them, and if they are not, it will make them one. You
         can also un-op yourself if the situation calls for it.
 CHAT SET LIMIT <new limit>
         Allows you to limit the number of people allowed in the
         chat room. If the limit is reached, no one will be able to
         join until people leave. By default this is 15.
 CHAT SET LEVEL <minimum level> <maximum level>
         Allows you to limit the levels of the people allowed to
         enter or relay from the chat room. The levels must be
         from 0 to 250, and the minimum level must be less than
         or equal to the maximum level.
 CHAT SET PASSWORD <new password or 'none'>
         Allows you to set a password for the chat room. People
         must join the room using the 'CHAT JOIN' command, and
         they must have the password to be able to enter.

## See Also

- [[2186 - chat]]
- [[2187 - chat]]
- [[2188 - chat]]
- [[2189 - chat]]
- [[2190 - chat]]
- [[2191 - chat]]
- [[2192 - chat]]
- [[2193 - chat]]
- [[2194 - chat]]
- [[2196 - chat]]
