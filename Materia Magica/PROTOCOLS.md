---
helpfile_number: 2024
title: "PROTOCOLS"
exported: 2025-11-09 08:20:49
---
[2024 ] PROTOCOLS

## NAME

protocols - information and configuration for telnet protocols

## SYNOPSIS

 protocols
 protocols gmcp
 protocols gmcp sendchar ['echo']
 protocols gmcp sendroom ['echo']
 protocols gmcp sendbase ['echo']
 protocols gmcp sendform ['echo']
 protocols gmcp sendmaxstats ['echo']
 protocols gmcp sendstats ['echo']
 protocols gmcp sendstatus ['echo']
 protocols gmcp sendclan ['echo']
 protocols gmcp sendvitals ['echo']
 protocols gmcp sendreagents ['echo']
 protocols gmcp sendworth ['echo']
 protocols gmcp restart ['echo']

## DESCRIPTION

 PROTOCOLS            - Displays all the current telnet protocols
   available for your connection, and if the protocol is activated or not
 PROTOCOLS GMCP       - Displays the GMCP packages available from the
    I-MOTION server, and if the package is loaded or not
 PROTOCOLS GMCP SENDCHAR - Sends all char information
 PROTOCOLS GMCP SENDROOM - Sends current room info
 PROTOCOLS GMCP SENDBASE - Sends char base information
 PROTOCOLS GMCP SENDMAXSTATS - Sends char maxstats information
 PROTOCOLS GMCP SENDSTATS - Sends char current stats information
 PROTOCOLS GMCP SENDCLAN - Sends char clan information
 PROTOCOLS GMCP SENDVITALS - Sends char vitals
 PROTOCOLS GMCP SENDWORTH - Sends char worth
 PROTOCOLS GMCP RESTART - Issues GMCP restart telopt command
 Materia Magica's GMCP support documentation can be found here:
 http://www.materiamagica.com/support/development/gmcp

## See Also

- [[2326 - mushclient plugins]]
- [[1905 - mccp]]
- [[1098 - ansi]]
- [[1906 - MXP (MUD EXTENSION PROTOCOL)]]
- [[1782 - sound]]
- [[1099 - in]]
- [[2219 - 256]]
