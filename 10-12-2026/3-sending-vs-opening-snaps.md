# Sending vs Opening Snaps

Link: [Hackerrank](https://datalemur.com/questions/time-spent-snaps)

Difficulty: Medium

DB Engine: PostgreSQL 14

## Intuition
A query to obtain a breakdown of time spent sending vs. opening as a percentage of total time spent on these activities.
    - Time spent sending as a percentage of total time: `(tss / (tss + tso)) * 100.0`
    - Time spent opening as a percentage of total time `(tso / (tss + tso)) * 100.0`
Group results by age group.

Round the results to 2 dp in the output.

## Solution
```sql
SELECT
    ab.age_bucket,

    ROUND(
        SUM(CASE
            WHEN a.activity_type = 'send' THEN a.time_spent
            ELSE 0
        END) /
        SUM(a.time_spent) * 100.0,
        2
    ) AS send_perc,

    ROUND(
        SUM(CASE
            WHEN a.activity_type = 'open' THEN a.time_spent
            ELSE 0
        END) /
        SUM(a.time_spent) * 100.0,
        2
    ) AS open_perc

FROM activities a

JOIN age_breakdown ab
    ON a.user_id = ab.user_id

WHERE a.activity_type IN ('send', 'open')

GROUP BY ab.age_bucket;
```