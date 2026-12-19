# Work Time Surcharge Types

Under **Settings > Human Resources > Work Time Surcharge Types** you define which working hours earn a surcharge: night work, Sunday work, holiday work and work on specific days such as Christmas Eve or May 1st. nuxbe then calculates the surcharges for every recorded work time on its own.

## Overview

The table lists every surcharge type with name, wage type code, surcharge type, percentage, time from and to, tax free and active.

## Create a surcharge type

1. Click **New**.
2. Fill in the fields:
   - **Name**: label shown in the evaluation, for example "Night surcharge 25 %".
   - **Surcharge Type**: Night, Sunday, Holiday or Date.
   - **Percentage**: the rate, for example 25 for 25 %.
   - **Month** and **Day**: only for the type Date, for example 12 and 24 for Christmas Eve.
   - **From** and **Until**: the time window the surcharge applies to. Required for Night, optional for the other types. Fill in both fields or neither. Leave both empty for the whole day. A window like 20:00 until 06:00 runs over midnight.
   - **Wage Type Code**: optional, the wage type of your payroll software. It is shown next to the hours in the evaluation.
   - **Tax Free (Sunday, Holiday, Night)**: marks the surcharge as tax free.
   - **Is Active**: only active surcharge types are calculated.
3. Click **Save**.

## How nuxbe calculates

- Finished daily work times of an employee are calculated. Pauses inside the work time and a pause duration entered on the work time earn no surcharge. A break the work time model deducts automatically does not reduce the surcharges.
- A work time over midnight counts with all its surcharges for the day it started on, like its hours on the employee day. The time of day still decides which minutes earn a surcharge: from Sunday 23:00 to Monday 01:00 one hour gets the Sunday surcharge.
- Holidays come from [Holidays](32-holidays.md). Full day holidays for all locations or for the location of the employee count.
- Night surcharges come on top of the day based ones. Working on a Sunday at 10 pm earns the Sunday and the night surcharge.
- Within the night surcharges only the highest rate applies to a minute, the same holds within the day based ones (Sunday, Holiday, Date). A holiday at 125 % therefore replaces the Sunday surcharge at 50 %, and December 25th at 150 % replaces the holiday surcharge.
- When a work time changes, nuxbe calculates its surcharges again. Surcharges already calculated keep the percentage and the tax free flag that applied when they were calculated.

## Example

| Name | Surcharge Type | Percentage | From | Until | Month/Day |
|---|---|---|---|---|---|
| Night surcharge | Night | 25 | 20:00 | 06:00 | |
| Night surcharge midnight to 4 am | Night | 40 | 00:00 | 04:00 | |
| Sunday surcharge | Sunday | 50 | | | |
| Holiday surcharge | Holiday | 125 | | | |
| Christmas Eve from 2 pm | Date | 150 | 14:00 | 00:00 | 12/24 |
| New Year's Eve from 2 pm | Date | 125 | 14:00 | 00:00 | 12/31 |
| Christmas Day | Date | 150 | | | 12/25 |
| Boxing Day | Date | 150 | | | 12/26 |
| May 1st | Date | 150 | | | 5/1 |

> **Note:** Which rates are tax free is set by tax law. Agree on percentages and wage types with your payroll.

## Related topics

- [Work Time Surcharges](../7-human-resources/10-work-time-surcharges.md): monthly evaluation of the surcharges
- [Holidays](32-holidays.md): maintain holidays and locations
- [Work Time Types](36-work-time-types.md): manage work time types
