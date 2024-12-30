DECLARE @sql NVARCHAR(MAX)
DECLARE @columns NVARCHAR(MAX)

-- Najpierw tworzysz zapytanie, które pobiera wszystkie klucze JSON z `Value`
SELECT @columns = STRING_AGG(QUOTENAME([Key]), ', ') 
FROM (
    SELECT DISTINCT [Key] 
    FROM openjson(
        (select top 1 z.[Value] 
         from abc as t 
         cross apply openjson(t.TR) as j 
         outer apply openjson(j.[Value]) as z 
         where z.[Key] = 'tbl')
    )
) AS keys;

-- Teraz tworzysz zapytanie SELECT z dynamicznie stworzonymi kolumnami
SET @sql = 'SELECT ' + @columns + ' FROM openjson(
        (select top 1 z.[Value] 
         from abc as t 
         cross apply openjson(t.TR) as j 
         outer apply openjson(j.[Value]) as z 
         where z.[Key] = ''tbl'')
    ) WITH (';

-- Dynamicznie dodajemy mapowanie kolumn
SELECT @sql = @sql + QUOTENAME([Key]) + ' VARCHAR(100) ''$.' + [Key] + ''', '
FROM (
    SELECT DISTINCT [Key] 
    FROM openjson(
        (select top 1 z.[Value] 
         from abc as t 
         cross apply openjson(t.TR) as j 
         outer apply openjson(j.[Value]) as z 
         where z.[Key] = 'tbl')
    )
) AS keys;

-- Usuwamy ostatni przecinek
SET @sql = LEFT(@sql, LEN(@sql) - 1) + ')';

-- Wykonaj dynamiczne zapytanie
EXEC sp_executesql @sql;
