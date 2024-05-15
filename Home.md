DECLARE @DatabaseName NVARCHAR(100) = 'TwojaBazaDanych'
DECLARE @SearchValue NVARCHAR(100) = 'abcdef'
DECLARE @TableName NVARCHAR(100)
DECLARE @ColumnName NVARCHAR(100)
DECLARE @SchemaName NVARCHAR(100)
DECLARE @SQL NVARCHAR(MAX)

DECLARE TableCursor CURSOR FOR
    SELECT 
        '[' + s.name + '].[' + t.name + ']' AS TableName,
        '[' + c.name + ']' AS ColumnName,
        '[' + s.name + ']' AS SchemaName
    FROM 
        sys.tables t
    INNER JOIN 
        sys.columns c ON t.object_id = c.object_id
    INNER JOIN 
        sys.schemas s ON t.schema_id = s.schema_id
    WHERE 
        c.system_type_id IN (167, 175, 231, 239) -- String types
        AND s.name <> 'sys' -- Exclude system schemas

OPEN TableCursor

FETCH NEXT FROM TableCursor INTO @TableName, @ColumnName, @SchemaName

WHILE @@FETCH_STATUS = 0
BEGIN
    SET @SQL = 'SELECT TOP 1 @ColumnValue = ' + @ColumnName + ' FROM ' + @SchemaName + '.' + @TableName + ' WHERE ' + @ColumnName + ' = ''' + @SearchValue + ''''
    DECLARE @ColumnValue NVARCHAR(MAX)
    EXEC sp_executesql @SQL, N'@ColumnValue NVARCHAR(MAX) OUTPUT', @ColumnValue OUTPUT

    IF @ColumnValue IS NOT NULL
    BEGIN
        PRINT 'Wartość ''abcdef'' została znaleziona w tabeli ' + @SchemaName + '.' + @TableName + ', kolumnie ' + @ColumnName
    END

    FETCH NEXT FROM TableCursor INTO @TableName, @ColumnName, @SchemaName
END

CLOSE TableCursor
DEALLOCATE TableCursor
