DECLARE @sql_create_table NVARCHAR(MAX);
DECLARE @sql_insert_data NVARCHAR(MAX);
DECLARE @columns NVARCHAR(MAX);
DECLARE @cases NVARCHAR(MAX);

-- Krok 1: Pobierz unikalne wartości z kolumny key
SELECT @columns = STRING_AGG(QUOTENAME([key]), ', ') 
FROM (SELECT DISTINCT [key] FROM X) AS distinct_keys;

-- Krok 2: Tworzenie dynamicznej tabeli Z1
SET @sql_create_table = N'CREATE TABLE Z1 (' + @columns + ' NVARCHAR(MAX))';

-- Wykonaj zapytanie do tworzenia tabeli
EXEC sp_executesql @sql_create_table;

-- Krok 3: Przygotowanie dynamicznego zapytania do generowania CASE
SET @cases = '';
SELECT @cases = @cases + 'MAX(CASE WHEN [key] = ''' + [key] + ''' THEN [value] END) AS ' + QUOTENAME([key]) + ', '
FROM (SELECT DISTINCT [key] FROM X) AS distinct_keys;

-- Usuń ostatni przecinek
SET @cases = LEFT(@cases, LEN(@cases) - 2);

-- Krok 4: Przygotowanie dynamicznego zapytania do wstawiania danych
SET @sql_insert_data = N'INSERT INTO Z1 (' + @columns + ') 
SELECT ' + @cases + ' FROM X GROUP BY [key]';

-- Wykonaj zapytanie do wstawienia danych
EXEC sp_executesql @sql_insert_data;
