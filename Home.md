DECLARE @columns AS NVARCHAR(MAX),
        @sql AS NVARCHAR(MAX);

-- Generowanie listy kolumn (unikalnych wartości z 'key')
SELECT @columns = STRING_AGG(QUOTENAME([key]), ', ')
FROM (SELECT DISTINCT [key] FROM YourTable) AS t;

-- Tworzenie zapytania dynamicznego PIVOT
SET @sql = 'SELECT ' + @columns + ' 
            FROM
            (
                SELECT [key], [value]
                FROM YourTable
            ) AS SourceTable
            PIVOT
            (
                MAX([value])
                FOR [key] IN (' + @columns + ')
            ) AS PivotTable';

-- Wykonanie zapytania
EXEC sp_executesql @sql;
