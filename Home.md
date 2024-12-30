DECLARE @columns AS NVARCHAR(MAX),
        @sql AS NVARCHAR(MAX);

-- Generowanie listy kolumn (unikalnych wartości z 'key')
SELECT @columns = STRING_AGG(QUOTENAME([key]), ', ')
FROM (SELECT DISTINCT [key] FROM YourTable) AS t;

-- Tworzenie zapytania dynamicznego PIVOT
SET @sql = 'WITH RankedData AS (
                SELECT 
                    ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS RowNum, 
                    [key], 
                    [value]
                FROM YourTable
            )
            SELECT RowNum, ' + @columns + ' 
            FROM RankedData
            PIVOT
            (
                MAX([value])
                FOR [key] IN (' + @columns + ')
            ) AS PivotTable
            ORDER BY RowNum';

-- Wykonanie zapytania
EXEC sp_executesql @sql;
