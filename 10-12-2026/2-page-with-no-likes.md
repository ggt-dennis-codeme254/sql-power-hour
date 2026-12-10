# Page With No Likes

Link: [Data Lemur](https://datalemur.com/questions/sql-page-with-no-likes)

Difficulty: Easy

DB Engine: PostgreSQL 14

## Intuition
Join both tables, use Left Join with the pages table being the left table and page_likes table being the right table, this is so that,
if a post has no like on the right table, left join will return null.

Filter the result of the join to only remain with records where user_id on the right table is NULL. That gives you pages with no likes.

## Solution
```sql
SELECT p.page_id
FROM pages p
LEFT JOIN page_likes pl ON pl.page_id = p.page_id
WHERE pl.user_ID IS NULL
ORDER BY p.page_id;
```