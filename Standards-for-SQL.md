# Formatting

Don't do this. This statement example below is difficult to read and inconsistent.
```sql
select [CALL_T] as Call_type, COMPLAINT as Complaint, PATIENTS_AGE as Age, PATIENTS_SEX as sex, DistrictsCode, DistrictsName
from dbo.patients a inner join  dbo.Postcodes b on b.Postcode = a.POSTCODE where YEAR(call_date) = 2017
```

Do this. This the same query as above written in a clearer way.
```sql
SELECT		CallType	= PAT.CALL_T,
		CheifComlaint	= PAT.COMPLAINT,
		Age		= PAT.PATIENTS_AGE,
		Sex		= PAT.PATIENTS_SEX,
		DistrictCode	= PCD.DistrictsCode,
		DistrictName	= PCD.DistrictsName
FROM		dbo.patients	  PAT
INNER JOIN	dbo.Postcodes     PCD ON PCD.Postcode = PAT.P_CODE
WHERE		YEAR(PAT.CALL_DATE) = 2017
```