---
helpfile_number: 1782
title: "SOUND"
exported: 2025-11-09 08:13:00
---
[1782 ] SOUND

## NAME

sound - information on in-game sound effects, supported by your telnet client

## DESCRIPTION

 To disable having sound commands sent to you, use the SET SOUND OFF
 command. To enable again, use the SET SOUND ON command. Sound is
 enabled by default, but you do need to have the sound packs in
 order to actually hear the sounds.
 Materia Magica supports MSP and MXP in order to play sound effects.  
 If you are using the custom MUSHclient package made for Materia Magica,
 then sounds are set up already and you should not need to do anything
 else. Otherwise, to hear sound you will need an MSP or MXP-compatible
 client, such as Portal or ZMUD, as well as the sounds referenced by the
 game, which may be downloaded here:
 http://www.materiamagica.com/support/downloads.html
 Once you have downloaded the files, unzip them into the appropriate
 directory for the client you are using. This information should be
 in the documentation that came with your client.
 NOTE:
 If your MM MUSHclient package is erroring when sounds play, try typing
 the command 'msp reset path' (without the quotes) and see if that
 fixes the problem. If you are still having problems getting the sounds
 in the above referenced sound packs to work, it may be because MP3
 support is not fully enabled on your machine. Try downloading the WAV
 versions of the sound packs and installing those into the appropriate
 directory.
 The WAV versions of the sound files are around 16MB each, whereas
 the MP3 versions are much smaller, so the MP3 versions are preferred
 if you can use them.
 For additional information on MSP, see:
 http://www.zuggsoft.com/zmud/msp.htm

## See Also

- [[1905 - mccp]]
- [[1906 - MXP (MUD EXTENSION PROTOCOL)]]
- [[2024 - protocols]]
- [[1024 - set]]
- [[2376 - display settings]]
