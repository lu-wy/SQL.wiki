DECLARE @sql NVARCHAR(MAX)

-- Budowanie dynamicznego zapytania
SET @sql = N'SELECT * FROM ('

-- Dodanie części zapytania OPENJSON i WITH na podstawie unikalnych kluczy
SELECT @sql = @sql + '
    CROSS APPLY OPENJSON(JsonData)
    WITH (' + [key] + ' NVARCHAR(50) ''$.' + [key] + ''')'
FROM (
    SELECT DISTINCT [key]
    FROM MyTable
    CROSS APPLY OPENJSON(JsonData)
) AS Keys

-- Dodanie końca zapytania
SET @sql = @sql + ') AS JSONData'

-- Wykonanie zapytania dynamicznego
EXEC sp_executesql @sql
