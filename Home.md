DECLARE @SearchValue NVARCHAR(100) = 'w22222222d';
DECLARE @DatabaseName NVARCHAR(100) = 'NazwaTwojejBazyDanych';
DECLARE @SQL NVARCHAR(MAX);

SET @SQL = (
    SELECT STRING_AGG(
        CONCAT(
            'SELECT TOP 1 ''', t.name, ''' AS TableName, ''', c.name, ''' AS ColumnName FROM [', t.name, '] WHERE [', c.name, '] LIKE ''%', @SearchValue, '%'';'
        ), 
        CHAR(13) + CHAR(10)
    )
    FROM sys.tables t
    INNER JOIN sys.columns c ON t.object_id = c.object_id
    WHERE EXISTS (
        SELECT 1 
        FROM sys.databases 
        WHERE name = @DatabaseName
    )
);

EXEC sp_executesql @SQL;