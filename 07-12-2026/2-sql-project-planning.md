# SQL Project Planning

Link: [Hackerrank](https://www.hackerrank.com/challenges/sql-projects/problem?isFullScreen=true)

Difficulty: Medium

DB Engine: MySQL

## Intuition

HackerRank provides a `Projects` table containing `Start_Date` and `End_Date` for individual tasks.

The objective is to identify which tasks belong to the same project.

Note one thing: If one task's `End_Date` matches another task's `Start_Date`, they belong to the same project.

Consider this example:

| Task_ID | Start_Date | End_Date |
|---|---|---|
| 1 | Jan 01 | Jan 02 |
| 2 | Jan 02 | Jan 03 |
| 3 | Jan 03 | Jan 04 |
| 4 | Jan 10 | Jan 11 |
| 5 | Jan 11 | Jan 12 |
| 6 | Jan 20 | Jan 21 |

Tasks 1, 2 and 3 belong to the same project because their dates connect.

Similarly, Tasks 4 and 5 form another project. Task 6 is its own project.

Our expected projects are:

| Project Start | Project End |
|---|---|
| Jan 01 | Jan 04 |
| Jan 10 | Jan 12 |
| Jan 20 | Jan 21 |

### The Gaps and Islands Concept

This problem belongs to a family of SQL problems called **Gaps and Islands**.

- Islands are groups of consecutive records.
- Gaps are breaks between consecutive records.

For example:

```text
1, 2, 3, 4, 8, 9, 10, 15, 16
```

We have three islands:

- Island 1: 1, 2, 3, 4
- Island 2: 8, 9, 10
- Island 3: 15, 16

The same principle applies to our project dates. Connected tasks form an island (project), while disconnected tasks start new projects.

### Identifying Project Beginnings

A project starts when its `Start_Date` doesn't match the `End_Date` of another task.

Looking at our example, the ending dates are:

```text
Jan 02, Jan 03, Jan 04, Jan 11, Jan 12, Jan 21
```

The starting dates are:

```text
Jan 01, Jan 02, Jan 03, Jan 10, Jan 11, Jan 20
```

The dates that appear only in the starting dates are:

```text
Jan 01, Jan 10, Jan 20
```

These are our project beginnings.

We can use `NOT IN` with a subquery:

```sql
SELECT Start_Date
FROM Projects
WHERE Start_Date NOT IN (
    SELECT End_Date
    FROM Projects
);
```

The subquery retrieves all ending dates, while the outer query finds starting dates that don't appear among them.

### Identifying Project Endings

We apply the opposite logic.

A project ends when its `End_Date` doesn't match the `Start_Date` of another task.

```sql
SELECT End_Date
FROM Projects
WHERE End_Date NOT IN (
    SELECT Start_Date
    FROM Projects
);
```

This gives us:

```text
Jan 04, Jan 12, Jan 21
```

We now have two independent result sets:

**Project beginnings:**

| Start_Date |
|---|
| Jan 01 |
| Jan 10 |
| Jan 20 |

**Project endings:**

| End_Date |
|---|
| Jan 04 |
| Jan 12 |
| Jan 21 |

### Matching Beginnings and Endings Using ROW_NUMBER()

We need to associate each project beginning with its corresponding ending.

We can use `ROW_NUMBER()` to assign sequential numbers to both result sets.

For example:

```sql
SELECT
    Start_Date,
    ROW_NUMBER() OVER (ORDER BY Start_Date) AS RowNum
FROM Projects
WHERE Start_Date NOT IN (
    SELECT End_Date FROM Projects
);
```

This produces:

| Start_Date | RowNum |
|---|---|
| Jan 01 | 1 |
| Jan 10 | 2 |
| Jan 20 | 3 |

We do the same for ending dates.

Both result sets now have matching row numbers, allowing us to join them.

```sql
ON ProjectStarts.RowNum = ProjectEnds.RowNum
```

### Organizing the Query Using CTEs

We can use two Common Table Expressions (CTEs) to organize our intermediate results.

- `ProjectStarts`: Contains project beginnings.
- `ProjectEnds`: Contains project endings.

```sql
WITH ProjectStarts AS (
    SELECT
        Start_Date,
        ROW_NUMBER() OVER (ORDER BY Start_Date) AS RowNum
    FROM Projects
    WHERE Start_Date NOT IN (
        SELECT End_Date FROM Projects
    )
),
ProjectEnds AS (
    SELECT
        End_Date,
        ROW_NUMBER() OVER (ORDER BY End_Date) AS RowNum
    FROM Projects
    WHERE End_Date NOT IN (
        SELECT Start_Date FROM Projects
    )
)
SELECT
    ps.Start_Date,
    pe.End_Date
FROM ProjectStarts ps
INNER JOIN ProjectEnds pe
    ON ps.RowNum = pe.RowNum;
```

We now have all our projects reconstructed!

### Calculating Duration and Ordering Results

The final requirement is to order projects by duration (shortest first).

SQL Server provides `DATEDIFF()` to calculate the difference between two dates.

```sql
DATEDIFF(DAY, startdate, enddate)
```

For example:

```sql
SELECT DATEDIFF(DAY, '2024-01-01', '2024-01-04');
```

Returns `3`.

We can use this in our `ORDER BY`:

```sql
ORDER BY
    DATEDIFF(DAY, ps.Start_Date, pe.End_Date),
    ps.Start_Date;
```

The first condition sorts by project duration. The second breaks ties by starting date.

### Complete Solution

```sql
WITH ProjectStarts AS (
    SELECT
        Start_Date,
        ROW_NUMBER() OVER (ORDER BY Start_Date) AS RowNum
    FROM Projects
    WHERE Start_Date NOT IN (
        SELECT End_Date FROM Projects
    )
),
ProjectEnds AS (
    SELECT
        End_Date,
        ROW_NUMBER() OVER (ORDER BY End_Date) AS RowNum
    FROM Projects
    WHERE End_Date NOT IN (
        SELECT Start_Date FROM Projects
    )
)
SELECT
    ps.Start_Date,
    pe.End_Date
FROM ProjectStarts ps
INNER JOIN ProjectEnds pe
    ON ps.RowNum = pe.RowNum
ORDER BY
    DATEDIFF(DAY, ps.Start_Date, pe.End_Date),
    ps.Start_Date;
```

## Solution
```sql
WITH ProjectStarts AS (
    SELECT
        Start_Date,
        ROW_NUMBER() OVER (ORDER BY Start_Date) AS RowNum
    FROM Projects
    WHERE Start_Date NOT IN (
        SELECT End_Date
        FROM Projects
    )
),

ProjectEnds AS (
    SELECT
        End_Date,
        ROW_NUMBER() OVER (ORDER BY End_Date) AS RowNum
    FROM Projects
    WHERE End_Date NOT IN (
        SELECT Start_Date
        FROM Projects
    )
)

SELECT
    ps.Start_Date,
    pe.End_Date
FROM ProjectStarts ps
INNER JOIN ProjectEnds pe
    ON ps.RowNum = pe.RowNum
ORDER BY
    DATEDIFF(DAY, ps.Start_Date, pe.End_Date),
    ps.Start_Date;
```