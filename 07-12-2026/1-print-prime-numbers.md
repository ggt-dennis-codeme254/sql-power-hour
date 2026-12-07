# Print Prime Numbers

Link: [Hackerrank](https://www.hackerrank.com/challenges/print-prime-numbers/problem?isFullScreen=true)

Difficulty: Medium

DB Engine: MySQL

## Intuition

## Solution
```sql
-- This solution is copy  pasted from chatgpt
DECLARE @num INT = 2;
DECLARE @result VARCHAR(MAX) = '';

WHILE @num <= 1000
BEGIN
    DECLARE @divisor INT = 2;
    DECLARE @isPrime BIT = 1;

    WHILE @divisor * @divisor <= @num
    BEGIN
        IF @num % @divisor = 0
        BEGIN
            SET @isPrime = 0;
            BREAK;
        END;

        SET @divisor += 1;
    END;

    IF @isPrime = 1
    BEGIN
        SET @result +=
            CASE WHEN LEN(@result) > 0 THEN '&' ELSE '' END
            + CAST(@num AS VARCHAR(10));
    END;

    SET @num += 1;
END;

PRINT @result;
```