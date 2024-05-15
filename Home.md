DECLARE @SearchValue NVARCHAR(100) = 'w22222222d';
DECLARE @DatabaseName NVARCHAR(100) = 'NazwaTwojejBazyDanych';
DECLARE @SQL NVARCHAR(MAX) = '';

SELECT @SQL += 
    CONCAT(
        'SELECT ''', t.name, ''' AS TableName, ''', c.name, ''' AS ColumnName, * FROM [', t.name, '] WHERE [', c.name, '] LIKE ''%', @SearchValue, '%'';'
    )
FROM sys.tables t
INNER JOIN sys.columns c ON t.object_id = c.object_id
WHERE EXISTS (
    SELECT 1 
    FROM sys.databases 
    WHERE name = @DatabaseName
);

WHILE LEN(@SQL) > 0
BEGIN
    DECLARE @Statement NVARCHAR(MAX);
    SET @Statement = LEFT(@SQL, 4000);
    SET @SQL = STUFF(@SQL, 1, 4000, '');

    PRINT 'Executing: ' + @Statement;
    EXEC sp_executesql @Statement;
END;
