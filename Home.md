DECLARE @TableName NVARCHAR(255);
DECLARE @SQL NVARCHAR(MAX);

-- Tymczasowa tabela do przechowywania wyników
CREATE TABLE #EmptyTables (
    TableName NVARCHAR(255)
);

-- Kursor do iterowania po tabelach zawierających 'curr_abc' w nazwie
DECLARE TableCursor CURSOR FOR
SELECT 
    t.name AS TableName
FROM 
    sys.tables t
WHERE 
    t.name LIKE '%curr_abc%';  -- Filtruj tabele zawierające 'curr_abc' w nazwie

OPEN TableCursor;

FETCH NEXT FROM TableCursor INTO @TableName;

WHILE @@FETCH_STATUS = 0
BEGIN
    -- Sprawdź, czy tabela jest pusta
    SET @SQL = 'IF NOT EXISTS (SELECT 1 FROM ' + QUOTENAME(@TableName) + ') INSERT INTO #EmptyTables (TableName) VALUES (''' + @TableName + ''')';
    EXEC sp_executesql @SQL;

    FETCH NEXT FROM TableCursor INTO @TableName;
END;

CLOSE TableCursor;
DEALLOCATE TableCursor;

-- Wyświetl wyniki
SELECT * FROM #EmptyTables;

-- Usuń tymczasową tabelę
DROP TABLE #EmptyTables;