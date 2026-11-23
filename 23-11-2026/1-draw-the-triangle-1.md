# Draw The Triangle 1

Link: [Hackerrank](https://www.hackerrank.com/challenges/draw-the-triangle-1/problem?isFullScreen=true)

Difficulty: Easy

DB Engine: Ms SQL Server

## Intuition

## Solution

```sql
DECLARE @counter INT = 20;
DECLARE @current INT = 1;
DECLARE @output VARCHAR(2000) = '';

WHILE @counter >= 1
BEGIN
    WHILE @current <= @counter
    BEGIN
        SET @output += '* ';
        SET @current += 1;
    END
    PRINT @output;
    SET @output = '';
    SET @current = 1;

    SET @counter = @counter - 1;
END;
```