# Radius Powerview: SCSI Command Set

# SCOPE
This document applies to the following hardware devices:
- Radius Powerview (Model 825-0496-03 A)


and to the following firmware revisions:
- TBD

All numbers are expressed in hexadecimal, unless otherwise noted.

# COMMAND SET SUMMARY
The following is a list of the observed SCSI commands:

- 12    Inquiry
- C8    **UNKNOWN**
- C9    **UNKNOWN**
- CA    **UNKNOWN**
- CB    **UNKNOWN**
- CC    **UNKNOWN**


## Inquiry (12)
Command:  `12 00 00 00 LL 00` (LL is data length)

Function: Perform a standard SCSI Inquiry command: reference the SCSI spec for further information

Type:     Input; reference the SCSI spec for the data returned

Sequence: Command->

Examples:

Command:  `12 00 00 00 01 00`
*Direct to status phase*


Command:  `12 00 00 00 05 00`
Data in:  `03 00 01 01 05 00

Command:  `12 00 00 00 4B 00`
Data in:  
```
00: 03000101 46000000 52414449 55532020
10: 506F7765 72566965 77202020 20202020
20: 56312E30 00000000 10002000 01000000
30: 00020000 00000300 00000004 00000000
40: 05000000 000643F9 0000FF
```

Command:  `12 00 00 00 24 00`
Data in:
```
00: 03000101 46000000 52414449 55532020
10: 506F7765 72566965 77202020 20202020
20: 56312E30
```

## **UNKNOWN** (C8)
Command:  C8 00 00 31 00 00 03 00

Function: ***Unknown at this time***

Type:     XXXXInput (Transitions to DATAOUT)

Host then sends: `XXXX00 09 00 07 FF FF FF 00` (The last 00 might not actually be there?)

Sequence: Command->Status->Data In->Status->Msg In

Examples:

Command: `C8 00 00 31 83 00 01 00`
Data in: `00`

Command: `C8 00 00 31 00 00 03 00`
Data in: `01 09 08`


## **UNKNOWN** (C9)
Command:  C9 00 00 31 00 00 03 00

Function: ***Unknown at this time***

Type:     Input (Transitions to DATAOUT)

Sequence: Command->Data Out->Status->Msg In
Examples:

Command: `C9 00 00 31 00 00 03 00`
Data out: `00 00 00`

## **UNKNOWN** (CA)
Command:  XX XX XX 0d 00 00 00 06 00

Function: ***Unknown at this time***

Type:     XXXXInput (Transitions to DATAOUT)

Host then sends: `XXXX00 09 00 07 FF FF FF 00` (The last 00 might not actually be there?)

Examples:

## **UNKNOWN** (CB)
Command:  XX XX XX 0d 00 00 00 06 00

Function: ***Unknown at this time***

Type:     XXXXInput (Transitions to DATAOUT)

Host then sends: `XXXX00 09 00 07 FF FF FF 00` (The last 00 might not actually be there?)

Examples:




## **UNKNOWN** (CC)
Command:  XX XX XX 0d 00 00 00 06 00

Function: ***Unknown at this time***

Type:     XXXXInput (Transitions to DATAOUT)

Host then sends: `XXXX00 09 00 07 FF FF FF 00` (The last 00 might not actually be there?)

Examples:


