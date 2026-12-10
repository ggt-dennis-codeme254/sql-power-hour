# Data Science Skills

Link: [Data Lemur](https://datalemur.com/questions/matching-skills)

Difficulty: Easy

DB Engine: PostgreSQL 14

## Intuition

### Finding Entities That Possess ALL Required Items

When a question asks you to find candidates (or any entity) that possess **ALL items in a given list**, think of `WHERE + GROUP BY + HAVING`.

1. **WHERE:** Filter rows to include only the items we're interested in.
2. **GROUP BY:** Group the remaining rows by the entity (e.g., candidate ID).
3. **HAVING:** Count the items per group and ensure the count matches the number of required items.

Key intuition: If a candidate must have 3 specific skills, they must have exactly 3 matching skills after filtering.

## Solution
```sql
SELECT candidate_id
FROM candidates
WHERE skill in ('Python', 'Tableau', 'PostgreSQL')
GROUP BY candidate_id
HAVING COUNT(*) >=3;
```