DECLARE @cols AS NVARCHAR(MAX),
        @query AS NVARCHAR(MAX);

-- Zbieramy unikalne wartości z kolumny Key, aby dynamicznie utworzyć nagłówki kolumn
SELECT @cols = STRING_AGG(QUOTENAME(Key), ',') 
FROM (SELECT DISTINCT Key FROM YourTable) AS tmp;

-- Tworzymy zapytanie dynamiczne z PIVOT
SET @query = '
WITH CTE AS (
    SELECT Key, Val
    FROM YourTable
)
SELECT ' + @cols + '
FROM CTE
PIVOT (
    MAX(Val)
    FOR Key IN (' + @cols + ')
) AS pvt;';

-- Wykonujemy zapytanie dynamiczne
EXEC sp_executesql @query;
