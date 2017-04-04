# Error Handling
```sql
BEGIN TRY
    BEGIN TRANSACTION [Transaction_name]
    -- content
    COMMIT TRANSACTION [Transaction_name] 
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION [Transaction_name]
END CATCH
```

# Temp Table
you can find the created temp table in **System Databases --> tempdb --> Temporary Tables**

```sql
  IF OBJECT_ID('tempdb.dbo.#Customer_info') IS NOT NULL
                              DROP TABLE #Customer_info

CREATE TABLE #Customer_info
(   
      Cust_no int NOT NULL
)

INSERT INTO #Customer_Info
(
      Cust_no
)
SELECT [cn_cust_key]       
from dbo.SOURCE_NPJXTCN_NJ

select * into [CustomerID].[dbo].[ARIHANT_NEW_GOLDEN_NJ] from #Customer_info
```