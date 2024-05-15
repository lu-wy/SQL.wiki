DECLARE @SearchValue NVARCHAR(100) = 'w22222222d';
DECLARE @Sql NVARCHAR(MAX) = '';

SELECT @Sql += 'SELECT ''' + TABLE_NAME + ''' AS TableName, ''' + COLUMN_NAME + ''' AS ColumnName FROM ' + TABLE_SCHEMA + '.' + TABLE_NAME + ' WHERE ' + COLUMN_NAME + ' = ''' + @SearchValue + ''' UNION '
FROM INFORMATION_SCHEMA.COLUMNS
WHERE DATA_TYPE IN ('CHAR', 'NCHAR', 'VARCHAR', 'NVARCHAR', 'TEXT', 'NTEXT');

SET @Sql = LEFT(@Sql, LEN(@Sql) - 6); -- Usuwa ostatni 'UNION' 

EXEC(@Sql);