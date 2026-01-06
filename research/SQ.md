# Label: SQ

## Description

ARINC squitter messages containing ground station position and frequency information.

## Examples

```
02XASYDYSSY03341S14959EV136975
```

```
02XAMELYMML03783S14495EV131550
```

## Acronyms / Codes

Code | Meaning
---- | -------
02X | Message type prefix
A/S | Unknown - message subtype indicator
V | VHF frequency band indicator
B | Unknown - possibly alternate frequency band

## Analysis

### ARINC Squitter Format

```
02X{type}{iata}{icao}{lat}{lat_dir}{lon}{lon_dir}{freq_band}{freq}
```

### Field Breakdown

Field | Position | Length | Description
----- | -------- | ------ | -----------
Prefix | 1-3 | 3 | `02X` - message type marker
Type | 4 | 1 | `A` or `S` - unknown subtype
IATA | 5-7 | 3 | Airport IATA code
ICAO | 8-11 | 4 | Airport ICAO code
Latitude | 12-16 | 5 | Latitude in encoded format (see below)
Lat Dir | 17 | 1 | `N` or `S`
Longitude | 18-22 | 5 | Longitude in encoded format (see below)
Lon Dir | 23 | 1 | `E` or `W`
Freq Band | 24 | 1 | `V` (VHF) or `B` (unknown)
Frequency | 25-30 | 6 | Frequency in encoded format

### Position Decoding

The latitude and longitude values use a 5-digit encoded format:
- First digit appears to be a check digit or type indicator
- Remaining 4 digits encode DDMM (degrees and minutes)

Example: `03341S14959E`
- Latitude: `03341` + `S` = approximately 33°41'S
- Longitude: `14959` + `E` = approximately 149°59'E

### Frequency Decoding

The 6-digit frequency field encodes the frequency in kHz:
- Divide by 1000 to get MHz
- Example: `136975` = 136.975 MHz

### Example Decode

Message: `02XASYDYSSY03341S14959EV136975`

Field | Value | Decoded
----- | ----- | -------
Type | `A` | Unknown
IATA | `SYD` | Sydney
ICAO | `YSSY` | Sydney Kingsford Smith
Latitude | `03341S` | ~33.68°S
Longitude | `14959E` | ~149.98°E
Freq Band | `V` | VHF
Frequency | `136975` | 136.975 MHz