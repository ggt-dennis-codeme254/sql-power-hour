# Contest Leaderboard

Link: [Hackerrank](https://www.hackerrank.com/challenges/contest-leaderboard/problem?isFullScreen=true)

Difficulty: Medium

DB Engine: MS SQL Server

## Intuition
Total score of a hacker is the sum of their maximum scores for all the challenges.

We want a query to print the `hacker_id`, `name` and `total score` ordered by the descending score and ascending `hacker_id`.

We might need 2 CTEs:
- One CTE that retrieves the highest submission score for every hacker challenge and combination.
- A second one that joins the results form the first CTE to the `hackers` table to retrieve each hacker's name while summing their highest scores across challenges.
- Query the second cte ordering by descending score and ascending hacker id while excluding all hackers who scored zero or less.

## Solution

```sql
WITH submissions_cte AS (
    SELECT hacker_id, challenge_id, MAX(score) AS score
    FROM submissions
    GROUP BY challenge_id, hacker_id
), processed_cte AS (
    SELECT sc.hacker_id, h.name, SUM(sc.score) AS score
    FROM submissions_cte sc
    JOIN hackers h ON sc.hacker_id = h.hacker_id
    GROUP BY sc.hacker_id, h.name
)

SELECT * FROM processed_cte
WHERE score > 0
ORDER BY score DESC, hacker_id;
```