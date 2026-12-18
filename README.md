# Greenhouse Gas Emissions Analytics

**Jashwanth Maloth** · University of North Texas · Large Data Visualization · Spring 2025

This Tableau dashboard explores which facilities report the highest emissions, how average emissions change from year to year, and how equipment capacity varies across U.S. states.

**9,060 records** · **333 facility IDs** · **2011–2023**

[Open the Tableau workbook file](Greenhouse-Gas-Emissions.twbx) · [View the full-size dashboard](dashboard.webp)

![Tableau dashboard showing the ten highest-ranked facilities by CO₂ emissions, annual average CO₂ emissions, and average rated heat input capacity by state](dashboard.webp)

## Reading the dashboard

| View | What to look for |
| --- | --- |
| Facility ranking | Select an emission type and adjust the Top N control to compare the leading facilities. |
| Annual trend | Set the start and end years to track the average selected emissions value over time. |
| State map | Compare average maximum rated heat input capacity across states. This measure describes equipment capacity, not emissions. |

The state and unit type filters help narrow the comparison to similar facilities or equipment.

## What stands out

In the CO₂ view shown above, the average non-biogenic CO₂ emissions per record fell from 52,909 in 2019 to 33,838 in 2020, a **36% decrease**. The dataset contains 587 records for 2019 and 525 for 2020. Changes in which units reported could affect the average. A comparison of the same units in both years would help isolate changes in emissions.

## Data and access

Source — [U.S. EPA Greenhouse Gas Reporting Program datasets](https://www.epa.gov/ghgreporting/data-sets)

To explore the dashboard, open [Greenhouse-Gas-Emissions.twbx](Greenhouse-Gas-Emissions.twbx), download the raw file, and open it in Tableau Reader or Tableau Desktop. The Excel dataset is included in the workbook. GitHub displays a static preview above.

## How the dashboard works

- A Tableau CASE calculation switches between unit CO₂, unit methane, fuel methane and fuel nitrous oxide. The fuel measures use metric tons of CO₂ equivalent.
- RANK_UNIQUE ranks facilities by the sum of the selected measure. The Top N parameter controls how many facilities appear.
- The yearly trend averages the selected measure across records. The state map averages maximum rated heat input capacity in MMBtu per hour.
