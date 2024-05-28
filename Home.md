DECLARE @TableName NVARCHAR(256) = 'xyz';
DECLARE @SQL NVARCHAR(MAX) = '';

-- Create a temporary table to store results
IF OBJECT_ID('tempdb..#Results') IS NOT NULL DROP TABLE #Results;
CREATE TABLE #Results (
    DatabaseName NVARCHAR(256),
    SchemaName NVARCHAR(256),
    TableName NVARCHAR(256)
);

-- Loop through all databases
DECLARE db_cursor CURSOR FOR
SELECT name
FROM sys.databases
WHERE state_desc = 'ONLINE' AND name NOT IN ('master', 'tempdb', 'model', 'msdb');

OPEN db_cursor;
DECLARE @DBName NVARCHAR(256);

FETCH NEXT FROM db_cursor INTO @DBName;

WHILE @@FETCH_STATUS = 0
BEGIN
    SET @SQL = '
    INSERT INTO #Results (DatabaseName, SchemaName, TableName)
    SELECT ''' + @DBName + ''', s.name, t.name
    FROM [' + @DBName + '].sys.tables t
    INNER JOIN [' + @DBName + '].sys.schemas s ON t.schema_id = s.schema_id
    WHERE t.name = @TableName';

    EXEC sp_executesql @SQL, N'@TableName NVARCHAR(256)', @TableName;

    FETCH NEXT FROM db_cursor INTO @DBName;
END;

CLOSE db_cursor;
DEALLOCATE db_cursor;

-- Select results
SELECT * FROM #Results;