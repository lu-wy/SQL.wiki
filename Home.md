DECLARE @SQL NVARCHAR(MAX);
DECLARE @Columns NVARCHAR(MAX);

-- 1. Pobranie unikalnych kluczy
SELECT @Columns = STRING_AGG(QUOTENAME([Key]), ', ')
FROM (
    SELECT DISTINCT [Key]
    FROM abc AS t
    CROSS APPLY OPENJSON(t.testResult) AS j
    CROSS APPLY OPENJSON(j.Value) AS z
    WHERE CId = 'fdfdfdfd2313213sdaa'
      AND z.[Key] = 'Tbl'
) AS Keys;

-- 2. Tworzenie zapytania dynamicznego
SET @SQL = '
SELECT ' + @Columns + ' 
FROM abc AS t
CROSS APPLY OPENJSON(t.testResult) AS j
OUTER APPLY OPENJSON(j.Value) AS z
WHERE CId = ''fdfdfdfd2313213sdaa''
  AND z.[Key] = ''Tbl''
';

-- 3. Wykonanie zapytania
EXEC sp_executesql @SQL;
