### Find duplicate records in a datasource
```sql
SELECT meter_address, __time, COUNT(*) as record_count
FROM "datasource"
GROUP BY 1, 2
HAVING record_count > 1
```