## Use Windows PowerShell to perform a row count on a text or csv file

```powershell
Get-Content filename.csv | Measure-Object
```