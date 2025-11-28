---
helpfile_number: 1905
title: "MCCP (MUD CLIENT COMPRESSION PROTOCOL)"
exported: 2025-11-09 08:16:58
---
[1905 ] MCCP (MUD CLIENT COMPRESSION PROTOCOL)

## NAME

mccp - mud client compression protocol

## DESCRIPTION

 Many MUD clients support a method of data compression from the game
 server to the client, known as Mud Client Compression Protocol (or
 MCCP for short). Materia Magica supports MCCP version 2, which is
 the version of the protocol in wide use.
 If your client supports this, turn it on, as it will usually speed
 up your connection (since the server is sending less data to you).
 If it is turned on in your client, you will get a message from the
 server that says MCCP 2 ENABLED. If you do not see this message,
 you may need to disconnect from the server and reconnect again.
 For more information on the protocol, see the Wikipedia entry:
 http://en.wikipedia.org/wiki/MCCP

## See Also

- [[2326 - mushclient plugins]]
- [[1782 - sound]]
- [[2024 - protocols]]
- [[1906 - MXP (MUD EXTENSION PROTOCOL)]]
