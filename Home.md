DECLARE @SearchTerm NVARCHAR(100) = 'abcdef';
DECLARE @DatabaseName NVARCHAR(128) = 'NazwaTwojejBazy'; -- Tutaj wpisz nazwę swojej bazy danych
DECLARE @TableName NVARCHAR(128), @ColumnName NVARCHAR(128), @SchemaName NVARCHAR(128), @SQL NVARCHAR(MAX);

DECLARE table_cursor CURSOR FOR
SELECT 
    QUOTENAME(SCHEMA_NAME(schema_id)) AS SchemaName,
    QUOTENAME(name) AS TableName
FROM 
    sys.tables
WHERE
    OBJECT_ID = (SELECT db_id(@DatabaseName));

OPEN table_cursor;
FETCH NEXT FROM table_cursor INTO @SchemaName, @TableName;

WHILE @@FETCH_STATUS = 0
BEGIN
    DECLARE column_cursor CURSOR FOR
    SELECT 
        QUOTENAME(name) AS ColumnName
    FROM 
        sys.columns
    WHERE 
        object_id = OBJECT_ID(@SchemaName + '.' + @TableName)
        AND system_type_id IN (35, 99, 167, 175, 231, 239); -- Typy danych tekstowych

    OPEN column_cursor;
    FETCH NEXT FROM column_cursor INTO @ColumnName;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        SET @SQL = 'IF EXISTS (SELECT * FROM ' + @SchemaName + '.' + @TableName + ' WHERE ' + @ColumnName + ' LIKE @SearchTerm)
                    BEGIN
                        PRINT ''Found in ' + @SchemaName + '.' + @TableName + '.' + @ColumnName + ''';
                    END';

        EXEC sp_executesql @SQL, N'@SearchTerm NVARCHAR(100)', @SearchTerm;

        FETCH NEXT FROM column_cursor INTO @ColumnName;
    END

    CLOSE column_cursor;
    DEALLOCATE column_cursor;

    FETCH NEXT FROM table_cursor INTO @SchemaName, @TableName;
END

CLOSE table_cursor;
DEALLOCATE table_cursor;
