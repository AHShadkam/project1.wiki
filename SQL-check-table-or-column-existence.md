# Table Existence

```sql
IF OBJECT_ID('[AD_Customer].[dbo].[VERINT_POC_SAMPLE_GOLDEN]','U') IS NOT NULL 
DROP TABLE [AD_Customer].[dbo].[VERINT_POC_SAMPLE_GOLDEN];
```

# Column Existence

```sql
IF COL_LENGTH('CustomerID.dbo.NPJXTCN_GOLDEN_NJ_AMIR','Assoc_HH_Rec') is not null
Begin
    print 'it is here'
End
```