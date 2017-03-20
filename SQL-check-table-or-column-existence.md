# Table Existence

```sql
IF OBJECT_ID('[AD_Customer].[dbo].[VERINT_POC_SAMPLE_GOLDEN]','U') IS NOT NULL 
DROP TABLE [AD_Customer].[dbo].[VERINT_POC_SAMPLE_GOLDEN];
```

# Column Existence

```sql
IF NOT EXISTS
(
select 1
from CustomerID.INFORMATION_SCHEMA.COLUMNS
Where TABLE_NAME = 'NPJXTCN_GOLDEN_NJ_AMIR'
AND COLUMN_NAME = 'Assoc_Ind_Rec'
)
	BEGIN
		print 'column not exists'
	END
ELSE
	BEGIN
		print 'column exists'
	END;
```