# NYC Taxi Trip Time - Group 02

## Team members

| Name | Student ID | Tasks |
|---|---|---|
| aouchar cylia | 01 | 1-3 |
| Lazhari Loubna | 02 | 4-5 |
| Maache Kenza | 03 | 6-7 |
| Zemmour  Litissia | 04 | 8-9|

## Executive summary



## Phase A: main findings

### Tasks 1-3 (aouchar cylia)

**Task 1: loading and cleaning.** We read the three monthly Parquet files
(January to March 2024).There are 9,554,778 trips before cleaning and
9,297,422 after(about 2.7% removed).We removed trips dated outside the
period,trips of 1 minute or less or more than 180 minutes,and trips with a distance of 0 or more than 100 miles.We added the columns `duration_min`,`hour` and `day_of_week`.

**Task 2: select, filter and sort.**
- The 10 longest trips are between 97 and 100 miles and all end in zone 265.
  They are close to the 100-mile limit of the cleaning step.
- 161,896 trips have more than 4 passengers, 1,290,761 were paid in cash
  (about 14%) and 52,077 have a tip above 20 dollars.

**Task 3: aggregation.**
- Credit cards account for 77% of trips (7,180,743) with an average tip of
  4.19 dollars. Cash trips have an average tip of 0.0 because cash tips are
  not recorded by the meter.
- Thursday is the busiest day (1,504,836 trips) with the longest average
  duration (16.52 min). Monday has the fewest trips (1,102,483). Sunday and
  Saturday have the shortest trips (about 14.5 min).

### Tasks 4-5 (Lazhari Loubna)

(to be completed)

### Tasks 6-7 (Maache Kenza)

(to be completed)

### Task 9 (Zemmour  Litissia)

(to be completed)

## Phase B: performance experiment (Task 8)

(to be completed by Zemmour  Litissia)

## Member contributions

| Member | Tasks | Main contribution |
|---|---|---|
| aouchar cylia | 1-3 | Data loading and cleaning, filtering, groupBy,analysis in the notebook |
| Lazhari Loubna | 4-5 | (to be completed) |
| Maache Kenza | 6-7 | (to be completed) |
| Zemmour Litissia | 8-9 | (to be completed) |
