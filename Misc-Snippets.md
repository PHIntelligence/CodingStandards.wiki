### Use Windows PowerShell to perform a row count on a text or csv file (slow)

```powershell
Get-Content filename.csv | Measure-Object
```

### Use GitBash to perform a row count on a large text or csv file (fast)

```git
wc -l filename.csv
```

