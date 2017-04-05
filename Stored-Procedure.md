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

CREATE TABLE #Customer_info ( Cust_no int NOT NULL )

INSERT INTO #Customer_Info ( Cust_no )
SELECT [cn_cust_key]       
from dbo.SOURCE_NPJXTCN_NJ

select * into [CustomerID].[dbo].[ARIHANT_NEW_GOLDEN_NJ] from #Customer_info
```

# ADD Column to a Table
We may want to add a column to a table and populate it inside a stored proc.
The problem is that we need ``GO`` command after the add column to actually create it.  
But the problem is that ``GO`` is not allowed inside a SP.  
Solution: Wrap the Column creation in a 
```sql
BEGIN TRANSACTION [Transaction_name]
    -- content
COMMIT TRANSACTION [Transaction_name]
```