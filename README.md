# Weekly Action Plan & Plan-vs-Real Control Analytics — PT Modern Jaya Konstruksi

**Power BI weekly execution control for six industrial plant work packages: planned
work-days, cumulative progress, weekly velocity, stalled packages, and quality scope.**

![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20Project-F2C811)
![Data](https://img.shields.io/badge/Data-Weekly%20Action%20Plan-11648A)
![Palette](https://img.shields.io/badge/Palette-PT%20MJK%20Brand-EB008B)
![Approach](https://img.shields.io/badge/Approach-Data--Driven-00ADEE)

> A weekly action plan plus a cumulative progress report is a complete control system:
> what was planned each day, what each package earned each week, and which packages
> have stalled. This project turns those documents into decisions.

## Headline insight

| Package | Progress | Weekly gain | Status |
|---|---|---|---|
| Partition WS 4, 5, 6 | 65.8% | +2.9 pts | Leading |
| Red Soil Stage 1 | 60.5% | +15.5 pts | Fastest |
| Grass Works | 40.0% | 0 pts | Stalled |
| Temporary Parking | 38.1% | +5.1 pts | Moving |
| Canopy and RO Stage 1 | 0.2% | +0.2 pts | Just started |
| External Drainage and Road Stage 1 | 0.2% | 0 pts | Stalled |

Planned load for the next two weeks: 64 tasks and 181 planned work-days.

## Charts

![Package progress](01_package_progress.png)

![Planned days](02_planned_days.png)

![Velocity](03_velocity.png)

## Dashboard pages

| Page | Contents |
|---|---|
| Control Summary | KPI cards, progress by package |
| Plan vs Real | Planned work-days by package |
| Velocity & Quality | Weekly velocity table, partition checklist scope |

## DAX measures

Packages, Average Progress %, Weekly Gain Pts, Stalled Packages, Planned Days,
Planned Tasks, Scope Items.

## Decisions supported

- Keep the fastest package rhythm and report weekly gain as a standing KPI.
- Require a written cause and recovery date for stalled packages.
- Match planned work-days against available crews and supervisors.
- Sign off the partition checklist room by room before partial handover.

## Repository structure

README, report PDF, workbook, CSV datasets, chart images, slides, and the Power BI
project in `powerbi-dashboard.zip` on GitHub, or the `powerbi` folder locally.

## How to run

Unzip the dashboard, enable PBIP and PBIR preview features in Power BI Desktop,
and open the `.pbip` file. Data is embedded in the semantic model.

## Data honesty note

Source documents are PT MJK weekly action plans, cumulative weekly progress reports
to construction management, package status reports, and a partition scope checklist
for an industrial plant project. Client and construction-management names and
commercial values are anonymized for publication. Planned work-days, progress
percentages, and scope quantities are as reported. Palette sampled from the PT MJK
logo: blue #11648A, magenta #EB008B, sky #00ADEE.
