The Radius PowerView is an external graphics card built on a TMS34010 that has SCSI-in, SCSI-out, and then VGA and DB-15 connectors for you to hook up a PC or Mac monitor to it.

They were all powered by the TMS34010 CPU, a 32bit CPU/GPU hybrid designed by TI in 1986. They ran it at 6.25mhz.

_The Aura Scuzzygraph, Radius PowerView, and Radius SuperView external SCSI graphics cards for Apple Macintosh computers are based on the TMS34010._
https://en.wikipedia.org/wiki/TMS34010

![](https://pbs.twimg.com/media/EarBuJqUcAAcZhW?format=jpg&name=900x900)
![](https://pbs.twimg.com/media/Eaq_N7GVAAAyyLE?format=jpg&name=large)
![](https://pbs.twimg.com/media/EarBDHgUcAAwiNa?format=jpg&name=large)
![](https://pbs.twimg.com/media/EarAjYbUEAA668V?format=png&name=small)

# Radius Powerview Details
## Command Set

## Inquiry Response
Output from [TattleTech 2.17](https://macintoshgarden.org/apps/tattletech):
```
¥ SCSI Device# = 3
   × Device Status = Device Connected
   × Name = NA
   × Driver# = -36
   × Type = 3   (Processor)
   × Manufacturer = RADIUS
   × Product = PowerView
   × Revision = V1.0
   × ROM Revision = 47D62000408001F7
   × Device Attributes :
      + ANSI Compliant = Yes  (SCSI 1)
      + ECMA-111 Compliant = No
      + ISO IS 9316 Compliant = No
      + Wide SCSI (32-bit Transfers) = No
      + Wide SCSI (16-bit Transfers) = No
      + Fast SCSI (Synchronous Transfers) = No
      + Linked Commands = No
      + Tagged Command Queuing = No
      + Soft Reset = No
      + Relative Addressing = No
      + Terminate I/O Process = No
      + Asynchronous Event Notification = No
      + Response Data Format = 1
```

***
References:

## General info
- https://www.reddit.com/r/VintageApple/comments/qvnz8w/radius_powerview_the_weird_powerbook_scsi/

## Graphics chip
- https://twitter.com/Foone/status/1273041667961040897
- https://en.wikipedia.org/wiki/TMS34010
- Masters Thesis: https://ttu-ir.tdl.org/bitstream/handle/2346/13183/31295005958391.pdf;sequence=1
- MAME TMS34010 Simulator: https://github.com/MisterTea/MAMEHub/blob/master/Sources/Emulator/src/emu/cpu/tms34010/tms34010.c
- TMS34010 Article: https://www.computer.org/publications/tech-news/chasing-pixels/Famous-Graphics-Chips-IBMs-professional-graphics-the-PGC-and-8514A/Famous-Graphics-Chips-TI-TMS34010-and-VRAM
- TMS34010 Graphics Library manual: https://www.ti.com/lit/ug/spvu027/spvu027.pdf
- TMS34010 Users Guide: https://fabiensanglard.net/nbajamte/t34010_user_guide.pdf
- TMS34010 Data Sheet: http://www.farnell.com/datasheets/84292.pdf
- 68kmla discussion: https://68kmla.org/forums/topic/52647-so-what-is-a-scuzzygraph-exactly/

## Other implementations
 - https://github.com/jcs/RASCSI/commit/6da9e9f3ffcd38eb89413cd445f7407739c54bca