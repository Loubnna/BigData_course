# NYC Taxi Trip Time - Group 06
Big Data with PySpark · group project · Subject 2

## Team members

| Member | Name | Student ID | GitHub username | Tasks |
|---|---|---|---|---|
| A | aouchar cylia | 202233166308| aoucharcylia | 1-3 |
| B | Lazhari Loubna | 33023459 | Loubnna | 4-5 |
| C | Maache Kenza | 202233147917 | Kenza1108 | 6-7 |
| D | Zemmour Litissia | 202233172117 | litissia.zem | 8-9 |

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
| Why is the average tip of cash trips close to 0? | Card tips go through the taxi meter, so they are recorded. Cash tips are given directly to the driver and never entered in the system. The 0.0 does not mean cash passengers do not tip: it means their tips are not recorded. |

Credit cards account for 77% of trips. Thursday is the busiest day and has the
longest average duration; Monday has the fewest trips.

### Task 4 · Join tables
Here we combine data from different datasets using Spark SQL joins. The objective is to enrich taxi trip information by integrating related data and identifying relationships between datasets. The output shows the resulting joined dataset, allowing a more comprehensive analysis of taxi trips.

Per pickup borough:

| pu_borough | nb_trips | avg_duration | avg_distance |
|---|---|---|---|
| Manhattan | 8,359,677 | 13.53 | 2.36 |
| Queens | 798,456 | 34.28 | 12.77 |
| Brooklyn | 87,347 | 31.39 | 5.93 |
| Unknown | 28,991 | 15.47 | 3.44 |
| Bronx | 21,100 | 37.24 | 7.62 |
| N/A | 1,614 | 32.29 | 10.75 |
| Staten Island | 160 | 26.65 | 11.31 |
| EWR | 77 | 26.77 | 12.09 |

The 10 most frequent (pickup, dropoff) borough pairs:

| pu_borough | do_borough | nb_trips | avg_duration | avg_distance |
|---|---|---|---|---|
| Manhattan | Manhattan | 7,863,549 | 12.35 | 1.92 |
| Queens | Manhattan | 470,655 | 38.37 | 13.96 |
| Manhattan | Queens | 246,218 | 35.34 | 11.23 |
| Manhattan | Brooklyn | 173,022 | 28.96 | 6.46 |
| Queens | Queens | 163,500 | 19.44 | 7.02 |
| Queens | Brooklyn | 121,269 | 36.81 | 13.61 |
| Brooklyn | Brooklyn | 44,265 | 23.25 | 3.40 |
| Brooklyn | Manhattan | 29,947 | 37.48 | 7.24 |
| Manhattan | Bronx | 25,461 | 31.41 | 8.70 |
| Queens | N/A | 22,729 | 39.82 | 21.13 |

| Question | Answer |
|---|---|
| Zones with no trip started (left_anti) | 4 zones: 5 (Arden Heights, Staten Island), 103 and 104 (Governor's Island/Ellis Island/Liberty Island, Manhattan), 110 (Great Kills Park, Staten Island) |

Queens trips are much longer because Queens includes JFK and LaGuardia airports.


### Task 5 · Busiest routes (Spark SQL)
This task applies aggregation functions to summarize taxi trip data and extract meaningful insights. Using operations such as GROUP BY, COUNT, SUM, and AVG, we obtain statistical summaries that help identify patterns and trends in taxi activity.

```sql
SELECT pu.Zone AS pickup_zone, do.Zone AS dropoff_zone,
       COUNT(*) AS nb_trips,
       ROUND(AVG(t.duration_min), 2) AS avg_duration,
       ROUND(AVG(t.trip_distance), 2) AS avg_distance
FROM trips t
INNER JOIN zones pu ON t.PULocationID = pu.LocationID
INNER JOIN zones do ON t.DOLocationID = do.LocationID
GROUP BY pu.Zone, do.Zone
HAVING COUNT(*) >= 1000
ORDER BY nb_trips DESC
LIMIT 10
```

| pickup_zone | dropoff_zone | nb_trips | avg_duration | avg_distance |
|---|---|---|---|---|
| Upper East Side South | Upper East Side North | 64,070 | 7.16 | 1.06 |
| Upper East Side North | Upper East Side South | 56,712 | 7.97 | 1.04 |
| Upper East Side North | Upper East Side North | 44,842 | 4.83 | 0.65 |
| Upper East Side South | Upper East Side South | 41,825 | 5.72 | 0.66 |
| Midtown Center | Upper East Side South | 30,997 | 9.08 | 1.07 |
| Lincoln Square East | Upper West Side South | 26,869 | 6.18 | 1.00 |
| Upper East Side South | Midtown Center | 26,672 | 9.26 | 1.06 |
| Upper West Side South | Lincoln Square East | 26,599 | 6.03 | 0.89 |
| Midtown Center | Upper East Side North | 26,370 | 13.07 | 1.95 |
| Upper West Side South | Upper West Side North | 25,554 | 5.12 | 0.84 |

The busiest routes are short trips (under 14 min) inside or between neighbouring
Manhattan zones, mainly on the Upper East and Upper West Side.

### Task 6 · When is the city busy?

![Trips per pickup hour](output/task6_trips_per_hour.png)

![Average duration per pickup hour](output/task6_duration_per_hour.png)

Trips are lowest at 4 AM (53,763) and rise during the morning to a peak at 6 PM
(673,582), then decrease after 7 PM. The average duration is the shortest at 2 AM
(11.91 min) and the longest at 3 PM (17.96 min). Daytime trips are longer because
of traffic congestion, while night trips are faster on empty roads. The small rise
at 5-6 AM (about 16 min) may come from long airport trips.

### Task 7 · Window functions

Top 3 pickup zones per borough:

| Borough | Rank 1 | Rank 2 | Rank 3 |
|---|---|---|---|
| Manhattan | Midtown Center (446,499) | Upper East Side South (433,516) | Upper East Side North (409,783) |
| Queens | JFK Airport (415,297) | LaGuardia Airport (280,562) | East Elmhurst (36,873) |
| Brooklyn | Downtown Brooklyn/MetroTech (5,396) | Brooklyn Heights (4,823) | Williamsburg (North Side) (4,173) |
| Bronx | Mott Haven/Port Morris (1,785) | Co-Op City (1,197) | East Concourse/Concourse Village (1,133) |
| Staten Island | Arrochar/Fort Wadsworth (42) | Bloomfield/Emerson Hill (15) | South Beach/Dongan Hills (15) |
| EWR | Newark Airport (77) | - | - |

![Daily trips and 7-day moving average](output/task7_daily_trips.png)

The moving average grows from about 76,000 trips in early January to about
112,000 in March. For the first 6 days the average uses fewer than 7 days.

| Question | Answer |
|---|---|
| Which days are far below their 7-day average, and why? | 2024-02-13: 67,759 trips (-30.3%); 2024-02-19: 73,937 (-23.2%), Presidents' Day holiday; 2024-01-07: 65,698 (-22.4%), a Sunday after the holiday period. The reason for Feb 13 cannot be confirmed with taxi data alone (weather or an event are possible). |

## Phase B: execution and performance (Tasks 8-9)

### Task 8 · Performance experiment

Run time of Task 3 on the full data (Jan-Mar 2024). Each setting was run 3 times;
the timed action is collect().


| Setting | Run 1 (s) | Run 2 (s) | Run 3 (s) | Average (s) |
|---|---|---|---|---|
| local[1], Parquet | 14.79 | 10.45 | 9.44 | 11.56 |
| local[*], Parquet | 5.75 | 4.03 | 3.99 | 4.59 |
| local[*], CSV copy | 72.54 | 53.14 | 52.26 | 59.31 |

**local[1] vs local[*] (Parquet).** With one core, Spark processes the partitions
one after another, whereas local[*] uses all the cores in parallel, so the same
job is about 2.52 times faster.

**Parquet vs CSV (local[*]).** Parquet is a compressed columnar format that stores
the schema and reads only the columns needed (column pruning). CSV is text: Spark
must read and parse every column, and inferSchema adds an extra pass over the
files. The CSV run is about 12.92 times slower than Parquet.

### Task 9 · Busy hours of each zone

![Trips per hour for the 20 busiest pickup zones](output/task10_heatmap.png)

At night (0h-4h59), East Village is the busiest zone, followed by West Village and
Clinton East. In the morning (6h-9h59), Upper East Side North comes first, then
Penn Station and Upper East Side South, which matches commuting trips. JFK stays
very active from the afternoon until late evening, and LaGuardia is almost empty
between 3h and 6h59. The most frequent hours among the 20 zones are 6 PM, 5 PM and
7 PM; the least frequent are 4 AM, 5 AM and 3 AM.

**Busiest days and hours.**

![Busiest days and hours](output/task9_days_heatmap.png)

![Number of trips per day of the week](output/task9_trips_per_day.png)

Thursday is the busiest day (1,504,836 trips), followed by Saturday (1,450,287)
and Friday (1,399,597). Monday is the quietest day (1,102,483 trips).


## Member contributions

| Member | Name | Tasks | What I did |
|---|---|---|---|
| A | aouchar cylia | 1-3 | Data loading and cleaning, filtering and sorting, groupBy aggregations and analysis |
| B | Lazhari Loubna | 4-5 | Joins with the zone table (inner, left_anti), Spark SQL busiest routes |
| C | Maache Kenza | 6-7 | Hourly charts, top zones per borough with row_number, 7-day moving average |
| D | Zemmour Litissia | 8-9 | Parquet vs CSV experiment, busy hours heatmap and day/hour analysis |
