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

## Bulk Load from delimited text file
```sql
IF OBJECT_ID('dbo.data') IS NOT NULL DROP TABLE dbo.data
CREATE TABLE dbo.data(

)
GO
 BULK INSERT dbo.data
         FROM '\\ServerName\Folder\data.txt'
         WITH
         (
          FIRSTROW           = 1
         ,FIELDTERMINATOR    = '|'
         ,ROWTERMINATOR      = '0x0a'
         ,KEEPNULLS
         )
GO
```