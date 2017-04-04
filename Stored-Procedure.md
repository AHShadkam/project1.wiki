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
