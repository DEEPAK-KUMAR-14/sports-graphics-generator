# Required team logos

The current match JSON files in `input/` reference these team logos. Save each
asset in this folder using the listed filename. SVG, PNG, JPG, and JPEG files
are supported; the filename stem must match the value in the second column.

| Team | Filename stem | Status |
| --- | --- | --- |
| Arsenal | `arsenal` | Present |
| Aston Villa | `aston-villa` | Missing |
| Bournemouth | `bournemouth` | Missing |
| Brentford | `brentford` | Missing |
| Brighton and Hove Albion | `brighton` | Missing |
| Chelsea | `chelsea` | Present |
| Coventry City | `coventry` | Missing |
| Crystal Palace | `crystal-palace` | Missing |
| Everton | `everton` | Missing |
| Fulham | `fulham` | Missing |
| Hull City | `hull-city` | Missing |
| Ipswich Town | `ipswich` | Missing |
| Leeds United | `leeds` | Missing |
| Liverpool | `liverpool` | Missing |
| Manchester City | `man-city` | Missing |
| Manchester United | `man-utd` | Missing |
| Newcastle United | `newcastle` | Missing |
| Nottingham Forest | `nottingham-forest` | Missing |
| Sunderland | `sunderland` | Missing |
| Tottenham Hotspur | `spurs` | Missing |

`barca.svg` and `real.svg` are also present in this folder, but are not
referenced by the current input files. The resolver accepts `Barcelona` /
`FC Barcelona` as `barca` and `Real Madrid` as `real` when those teams are
added later.
