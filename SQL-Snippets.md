## Find Duplicates
```sql
SELECT   Col1
        ,Col2
        ,Col3
        ,COUNT(*)
FROM     dbo.TableName
GROUP BY Col1
        ,Col2
        ,Col3
HAVING   COUNT(*) > 1
```