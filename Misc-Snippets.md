### Use Windows PowerShell to perform a row count on a text or csv file (slow)

```powershell
Get-Content filename.csv | Measure-Object -line
```

### Use GitBash to perform a row count on a large text or csv file (fast)

```git
wc -l filename.csv
```

### The same thing using R
```r
read.table(pipe("C:\\Install Folder\\Rtools\\bin\\wc -l filename.csv"))[[1]]
```