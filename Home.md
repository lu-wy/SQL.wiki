DECLARE @SQL NVARCHAR(MAX);
DECLARE @Columns NVARCHAR(MAX);

-- 1. Pobranie unikalnych kluczy z JSON
SELECT @Columns = STRING_AGG(QUOTENAME(key), ', ')
FROM OPENJSON((SELECT YourJsonColumn FROM YourTable))
WITH (key NVARCHAR(100) '$.key') -- Generowanie nazw dynamicznych z kluczy JSON

-- 2. Tworzenie zapytania dynamicznego
SET @SQL = 'SELECT ' + @Columns + ' FROM YourTable CROSS APPLY OPENJSON(YourJsonColumn) WITH (' + @Columns + ') AS JSONData';

-- 3. Wykonanie zapytania
EXEC sp_executesql @SQL;
