# NYC Taxi Trip Time - Group 02
Big Data with PySpark · group project · Subject 2

## Team members

| Member | Name | Student ID | GitHub username | Tasks |
|---|---|---|---|---|
| A | aouchar cylia | 01 | ... | 1-3 |
| B | Lazhari Loubna | 02 | ... | 4-5 |
| C | Maache Kenza | 03 | ... | 6-7 |
| D | Zemmour Litissia | 04 | ... | 8-9 |

## Executive summary

Taxi demand in New York is strongly concentrated in space and time. Manhattan
accounts for about 90% of pickups (8,359,677 of 9,297,422 trips) and about 85% of
all trips start and end inside Manhattan. Demand peaks at 6 PM (673,582 trips) and
is lowest at 4 AM, while trips are slowest in the afternoon (about 18 min at 3 PM)
and fastest at night (about 12 min at 2 AM), which points to traffic congestion
during busy hours. Thursday is the busiest and slowest day, and the airports
(JFK and LaGuardia) follow a different rhythm from the residential areas.

## Phase A: main findings (Tasks 1-7)

### Task 1 · Load and clean

| Question | Answer |
|---|---|
| Rows before cleaning | 9,554,778 |
| Rows after cleaning | 9,297,422 (2.7% removed) |

We removed trips dated outside January-March 2024, trips of 1 minute or less or
more than 180 minutes, and trips with a distance of 0 or more than 100 miles.

### Task 2 · Select, filter and sort

The 10 longest trips by distance:

| pickup time | PULocationID | DOLocationID | distance (mi) | duration (min) | total ($) |
|---|---|---|---|---|---|
| 2024-03-12 06:41:35 | 48 | 265 | 99.77 | 110.82 | 291.38 |
| 2024-03-06 11:22:01 | 132 | 265 | 99.58 | 117.17 | 369.69 |
| 2024-02-10 20:31:44 | 132 | 265 | 99.04 | 114.83 | 483.01 |
| 2024-01-27 15:42:54 | 132 | 265 | 99.00 | 105.47 | 623.71 |
| 2024-01-17 17:14:51 | 132 | 265 | 97.91 | 144.17 | 606.03 |
| 2024-03-26 00:09:42 | 148 | 265 | 97.78 | 104.33 | 544.38 |
| 2024-03-16 06:15:00 | 170 | 265 | 97.53 | 97.00 | 262.68 |
| 2024-01-18 11:45:51 | 264 | 265 | 97.50 | 121.82 | 450.20 |
| 2024-02-05 11:53:41 | 216 | 265 | 97.30 | 97.98 | 498.26 |
| 2024-01-17 00:54:07 | 132 | 265 | 97.22 | 99.22 | 610.67 |

All of them end in zone 265 (outside NYC) and are close to the 100-mile limit.

| Question | Answer |
|---|---|
| Trips with more than 4 passengers | 161,896 |
| Trips paid in cash (payment_type = 2) | 1,290,761 (about 14%) |
| Trips with a tip of more than 20 dollars | 52,077 |

### Task 3 · Aggregate with groupBy

Per payment type:

| payment_type | nb_trips | avg_fare | avg_tip |
|---|---|---|---|
| 0 | 649,382 | 18.95 | 1.04 |
| 1 (credit card) | 7,180,743 | 18.58 | 4.19 |
| 2 (cash) | 1,290,761 | 17.91 | 0.00 |
| 3 | 43,895 | 7.35 | 0.01 |
| 4 | 132,641 | 1.33 | 0.05 |

Per day of the week (1 = Sunday ... 7 = Saturday):

| day_of_week | nb_trips | avg_duration (min) |
|---|---|---|
| 1 | 1,180,007 | 14.43 |
| 2 | 1,102,483 | 15.47 |
| 3 | 1,266,555 | 15.70 |
| 4 | 1,393,657 | 16.11 |
| 5 | 1,504,836 | 16.52 |
| 6 | 1,399,597 | 15.83 |
| 7 | 1,450,287 | 14.52 |

| Question | Answer |
|---|---|
| Why is the average tip of cash trips close to 0? | Card tips go through the taxi meter, so they are recorded. Cash tips are given directly to the driver and never entered in the system. The 0.0
