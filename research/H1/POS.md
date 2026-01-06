# Label: H1, Preamble: "POS"

## Description

Observed on Alaska Airlines (AS) flights.

## Examples

Variant 1

### Example from flight AS0731, registration N841VA, ICAO AB856C (Alaska Airlines)
Recorded Wednesday, September 21, 2022 21:58:01 UTC

```
POSN43312W123174,EASON,215754,370,EBINY,220601,ELENN,M48,02216,185/TS215754,0921227A40
```

Flight was from Seattle, WA (SEA) to San Francisco, CA (SFO).

Variant 2

### Example from flight AS1138, registration N319AS, ICAO A36851 (Alaska Airlines)
Recorded Wednesday, September 21, 2022 22:03:10 UTC

```
POSN45209W122550,PEGTY,220309,134,MINNE,220424,HISKU,M6,060013,269,366,355K,292K,730A5B
```

In this variant, the 366 is the ground speed in knots.

Flight was from Portland, OR (PDX) to San Jose, CA (SJC).

Variant 3

### Example from flight AS0217, registration N639VA, ICAO A86107 (Alaska Airlines)
Recorded Wednesday, September 21, 2022 22:05:22 UTC

```
POSN43030W122406,IBALL,220516,380,AARON,220816,MOXEE,M47,0047,86/TS220516,092122BF64
```

Flight was from San Jose, CA (SJC) to Portland, OR (PDX).

Variant 4

### Example from flight UA2232, registration N36272, ICAO A41722 (United Airlines)
Recorded Wednesday, September 21, 2022 23:30:36 UTC

```
POSN33225W079428,SCOOB,232933,340,ENEME,235712,FETAL,M42,003051,15857F6
```

Flight was from Washington, DC (IAD) to Fort Lauderdale, FL (FLL).

## Acronyms / Codes

- N - Latitude North
- POS - Position
- TS - Time Stamp
- W - Longitude West
- P - Plus Celcius
- M - Minus Celcius

## Analysis

Comma separated list:
\<Position\>,\<Future WayPoint\>,\<Unknown\>,\<Altitude in hundreds\>,\<Future WayPoint\>,\<Unknown\>,\<Future WayPoint\>,\<Outside Air Temperature\>,\<Unknown\>,\<Unknown/TimeStamp\>,\<Groundspeed or Date\>,\<Unknown\>,\<Unknown\>,\<Unknown\>

\<Position\> is POS\<Latitude Direction\>\<Latitude\*1000\>\<Longitude Direction\>\<Longitude\*1000\>

In variant 1 and 3, the next to last section includes the \<TimeStamp\>, \<Unknown\>/TS\<Hour\>\<Minute\>\<Second\>

In variant 1 and 3, the last section includes the \<Date\>, \<two digit month\>\<two digit day\>\<two digit year\>\<Unknown\>.

Outside air temperature is prefixed with an M when it is minus celcius, and P when it is positive celcius.

### Variant 5: Combined Position + Route

Some H1 POS messages include full route information appended with `/RI:` (Route Inactive):

```
POSN47186W121039,PEAKK,072757,226,MWH,073706,KU06M,M32,293046,318,441,395K,286K,73/RI:DA:KSEA:AA:KATL..MWH..KU06M..KU87S..KD75Y..KK60E..FAM..BNA..NEWBB..IHAVE..MTHEW:A:CHPPR1.MTHEW:F:MRCHH/PR1473,262,310,31
```

Breaking down the position section:

Field | Value | Meaning
----- | ----- | -------
`POSN47186W121039` | Position | Lat N47.186°, Lon W121.039° (millidegrees)
`PEAKK` | Current waypoint | Last/current waypoint passed
`072757` | Time | 07:27:57 UTC
`226` | Altitude | FL226 (22,600 ft) in hundreds
`MWH` | Next waypoint | Next waypoint
`073706` | ETA | ETA to next waypoint (07:37:06 UTC)
`KU06M` | Waypoint after | Second next waypoint
`M32` | Temperature | -32°C
`293046` | Unknown | Possibly fuel or distance
`318` | Heading | Aircraft heading in degrees
`441` | Ground speed | 441 knots
`395K` | True airspeed | 395 knots
`286K` | Unknown | Possibly wind-corrected speed

The `/RI:` section follows FPN format (see FPN.md):
- `DA:KSEA` = Departure Airport
- `AA:KATL` = Arrival Airport
- `..` = Direct to
- `:A:CHPPR1.MTHEW` = Arrival procedure
- `:F:MRCHH` = First waypoint

### Variant 6: Simple Position

Short variant with minimal data:

```
POSN47218W122089,AUBRN,072900,120,,,,M10,27845,182EA87
```

```
POSN03124E101393,,072826,151,SA607,073116,SA608,P1,0228,130,61CC
```

Note: Empty fields indicate data not available. Position still uses millidegree format.
