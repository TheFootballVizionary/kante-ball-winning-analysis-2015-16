# N'Golo Kanté — Quantifying His Ball-Winning Contribution

## Project Overview

This study examines the spatial distribution and frequency
of N'Golo Kanté's successful tackles and interceptions during
Leicester City's 2015/16 Premier League title-winning campaign.

The objective is to quantify Kanté's proportional contribution
relative to Leicester City's collective ball-winning activity
and assess how this contribution varied across different
regions of the pitch.

## Methodology

Using StatsBomb event data and Python, the analysis identifies
successful in-play tackles and interceptions through
event-specific outcome filtering.

### Tackle Classification

- Won
- Success In Play

### Interception Classification

- Won
- Success In Play
- Success
- Completed interception-type passes

Unsuccessful actions, out-of-play outcomes and duplicate
event records were excluded.

The actions were spatially classified into three pitch regions
using StatsBomb's 120 x 80 coordinate system:

| Pitch Region | X-Coordinate |
|---|---|
| Defensive Third | 0 <= x < 40 |
| Middle Third | 40 <= x < 80 |
| Final Third | 80 <= x <= 120 |

Kanté's contribution was subsequently calculated as his
qualifying actions divided by Leicester City's total qualifying
actions within each respective region.

## Visualisation

- X: Successful tackle
- Triangle: Successful interception
- Blue: N'Golo Kanté
- Grey: Other Leicester City players

The main vertical pitch illustrates Leicester City's collective
ball-winning activity, accompanied by three individual pitch
maps quantifying Kanté's contribution across each third.

![Visualisation](Kante_Leicester_Successful_Tackles_Interceptions_2015_16.png)

## Methodological Considerations

This study measures successful in-play ball-winning events,
rather than conventional defensive event totals or unique
team possession transitions.

Actions are classified using StatsBomb's recorded outcomes
without imposing an additional possession-matching window.

Removing duplicate event IDs does not necessarily eliminate
distinct events associated with the same possession sequence.

## Tools and Libraries

- Python
- statsbombpy
- pandas
- NumPy
- Matplotlib
- mplsoccer

## Data Source

[StatsBomb Open Data](https://github.com/statsbomb/open-data)

## Author

Hasan Ali Ahmad

Analysis & Visualisation — The Football Vizionary
