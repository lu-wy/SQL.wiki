DECLARE @sql AS NVARCHAR(MAX)

-- Zaczynamy od utworzenia zapytania wstępnego
SET @sql = N'SELECT ';

-- Wybieramy wszystkie unikalne wartości z kolumny Key, aby stworzyć kolumny
SELECT @sql = @sql + QUOTENAME(Key) + ' = MAX(CASE WHEN [Key] = ''' + Key + ''' THEN [Val] END), '
FROM my_table
GROUP BY Key;

-- Usuwamy ostatni przecinek
SET @sql = LEFT(@sql, LEN(@sql) - 1);

-- Dodajemy z tabeli FROM
SET @sql = @sql + ' FROM my_table GROUP BY some_grouping_column';  -- Jeśli musisz pogrupować

-- Wykonaj zapytanie dynamiczne
EXEC sp_executesql @sql;
